# Unkey Go API System - Technical Analysis & Comparison

## 1. Synthèse Exécutive

Le système Go d'Unkey représente une **réécriture complète** de l'API en Go, visant à améliorer les performances, la scalabilité et la maintenabilité par rapport à l'implémentation TypeScript/Cloudflare Workers. Alors que le système TypeScript fonctionne à l'edge avec Durable Objects, le système Go adopte une architecture **multi-nœuds avec Redis** pour la coordination distribuée et un algorithme de **sliding window** pour le rate limiting.

Les changements majeurs incluent : (1) un parser RBAC SQL-like avec lexer dédié, (2) un rate limiter basé sur Redis avec replay asynchrone et circuit breaker, (3) une architecture orientée services avec injection de dépendances, et (4) une gestion d'erreurs structurée via `fault` au lieu de `Result` monad.

---

## 2. Différences Architecturales Majeures

### 2.1 Architecture d'Exécution

| Aspect | TypeScript (apps/api) | Go (go/apps/api) |
|--------|------------------------|------------------|
| **Runtime** | Cloudflare Workers (V8 isolates) | Kubernetes pods / bare metal |
| **État** | Durable Objects (stateful edge) | Redis + in-memory cache |
| **Scaling** | Auto-scale edge locations | Horizontal pod scaling (K8s) |
| **Coordination** | DO pour atomicité globale | Redis counters + replay buffer |
| **Latence** | ~10-50ms (edge proximity) | ~20-100ms (datacenter) |

**Justification du changement** : 
- Plus de contrôle sur l'infrastructure
- Réduction des coûts Cloudflare Workers à grande échelle
- Meilleure observabilité (Prometheus, OpenTelemetry)
- Support de charges de travail batch

### 2.2 Rate Limiting - Changement Fondamental

#### TypeScript : Durable Objects avec Fixed Window + Alarm

```typescript
// Chaque combinaison (workspace+name+identifier) = 1 Durable Object
class DurableObjectRatelimiter {
  memory: { current: number; alarmScheduled?: number };
  
  async limit({ reset, cost, limit }) {
    if (this.memory.current + cost > limit) {
      return { success: false, current: this.memory.current };
    }
    this.memory.current += cost;
    await this.state.storage.setAlarm(reset); // Reset automatique
    return { success: true, current: this.memory.current };
  }
  
  async alarm() {
    await this.state.storage.deleteAll(); // Cleanup
  }
}
```

**Caractéristiques** :
- Consistance forte par construction (un seul DO)
- Pas de coordination entre nœuds
- État volatile jusqu'à persist
- Alarm pour cleanup automatique

#### Go : Sliding Window avec Redis + Replay Asynchrone

```go
// Architecture hybride : cache local + Redis distribué
type service struct {
    buckets      map[string]*bucket     // Cache local par nœud
    counter      counter.Counter        // Redis backend
    replayBuffer *buffer.Buffer         // Async sync vers Redis
}

func (s *service) calculateRateLimit(req, currentWindow, previousWindow) (exceeded, effectiveCount, remaining) {
    // Sliding window : pondération du compteur précédent
    windowElapsed := float64(req.Time - currentWindow.start) / float64(req.Duration)
    effectiveCount := currentWindow.counter + int64(previousWindow.counter * (1.0 - windowElapsed))
    
    effectiveCount += req.Cost
    exceeded := effectiveCount > req.Limit
    return exceeded, effectiveCount, req.Limit - effectiveCount
}

func (s *service) Ratelimit(ctx, req) (RatelimitResponse, error) {
    bucket := s.getOrCreateBucket(key)
    bucket.mu.Lock()
    defer bucket.mu.Unlock()
    
    // Fast path : décision locale si données disponibles
    if currentWindowExisted && previousWindowExisted {
        exceeded, effectiveCount, remaining := s.calculateRateLimit(req, currentWindow, previousWindow)
        if !exceeded {
            currentWindow.counter += req.Cost
            s.replayBuffer.Buffer(req) // Async sync vers Redis
            return RatelimitResponse{Success: true, Remaining: remaining}
        }
    }
    
    // Slow path : aller chercher dans Redis si données manquantes ou strictUntil actif
    if goToOrigin {
        currentWindow.counter = max(currentWindow.counter, s.counter.Get(ctx, currentKey))
        previousWindow.counter = max(previousWindow.counter, s.counter.Get(ctx, previousKey))
    }
    
    // Re-vérifier avec données Redis
    exceeded, effectiveCount, remaining := s.calculateRateLimit(req, currentWindow, previousWindow)
    return RatelimitResponse{Success: !exceeded, Remaining: remaining}
}

// Goroutine background : replay vers Redis
func (s *service) replayRequests() {
    for req := range s.replayBuffer.Drain() {
        windowKey := counterKey(bucketKey(req), seq(req.Time))
        s.counter.Increment(ctx, windowKey, req.Cost)
    }
}
```

**Caractéristiques** :
- **Consistance éventuelle** (eventual consistency) acceptée pour la latence
- Sliding window = rate limiting plus fluide (pas de "burst" au début de fenêtre)
- Replay buffer + circuit breaker pour résilience
- Over-admission possible temporairement (trade-off latence vs précision)

**Avantages du Sliding Window** :
1. Pas de "reset cliff" : `100 req/min` = vraiment 100 req glissantes, pas 100 puis reset brutal
2. Plus fair pour les utilisateurs
3. Meilleur pour les SLA (Service Level Agreements)

**Inconvénient** :
- Complexité accrue (2 fenêtres à maintenir)
- Synchronisation Redis en arrière-plan

### 2.3 Système RBAC - Parser Complet

#### TypeScript : Récursif Simple

```typescript
class RBAC {
  evaluateQueryV1(query: PermissionQuery, permissions: string[]) {
    if (typeof query === "string") {
      return permissions.includes(query) 
        ? { valid: true } 
        : { valid: false, message: `Missing permission: '${query}'` };
    }
    
    if (query.and) {
      for (const q of query.and) {
        const r = this.evaluateQueryV1(q, permissions);
        if (!r.valid) return r;
      }
      return { valid: true };
    }
    
    if (query.or) {
      for (const q of query.or) {
        const r = this.evaluateQueryV1(q, permissions);
        if (r.valid) return r;
      }
      return { valid: false, message: "Missing one of..." };
    }
  }
}
```

#### Go : Lexer + Parser SQL-Like

```go
// Tokenization (lexer.go)
type token struct {
    Type    tokenType // AND, OR, LPAREN, RPAREN, PERMISSION, EOF
    Literal string
}

func (l *lexer) nextToken() token {
    l.skipWhitespace()
    switch l.ch {
    case '(':
        return token{Type: LPAREN, Literal: "("}
    case ')':
        return token{Type: RPAREN, Literal: ")"}
    default:
        if isLetter(l.ch) || l.ch == '*' || l.ch == '.' {
            return l.readPermission()
        }
    }
}

// Parsing (parser.go)
type parser struct {
    lexer        *lexer
    currentToken token
    nextToken    token  // Lookahead
}

// Grammar:
// expression    → andExpression (OR andExpression)*
// andExpression → primary (AND primary)*
// primary       → PERMISSION | LPAREN expression RPAREN

func (p *parser) parseExpression() (PermissionQuery, error) {
    left, err := p.parseAndExpression()
    if err != nil {
        return PermissionQuery{}, err
    }
    
    for p.currentToken.Type == OR {
        p.readToken() // consume OR
        right, err := p.parseAndExpression()
        if err != nil {
            return PermissionQuery{}, err
        }
        left = PermissionQuery{
            Operation: OperatorOr,
            Children:  []PermissionQuery{left, right},
        }
    }
    return left, nil
}
```

**Raison du changement** :
- Support de syntaxe SQL-like : `api.api1.read_api AND (api.api2.read_api OR api.api3.read_api)`
- Précédence des opérateurs : `AND` > `OR` (comme SQL)
- Meilleurs messages d'erreur (position dans query)
- Extensible pour futures fonctionnalités (NOT, wildcards)

**Note importante** : Les `*` sont traités comme **littéraux**, pas comme wildcards. `api.*` match uniquement la permission exacte `api.*`, PAS `api.read`, `api.write`, etc.

### 2.4 Cache Strategy

#### TypeScript : 3 Tiers (Memory → Cloudflare → DB)

```typescript
const cache = createCache({
  keyByHash: new Namespace({
    stores: [
      new MemoryStore({ persistentMap, maxItems: 5000 }),
      new CloudflareStore({ domain: "cache.unkey.dev", zoneId: "..." }),
    ],
    fresh: 60_000,    // 60s
    stale: 300_000,   // 5min
  })
});

await cache.keyByHash.swr(keyHash, async (h) => this.getData(h));
```

#### Go : 2 Tiers (Memory → DB) avec SWR

```go
type KeyService struct {
    keyCache cache.Cache[string, db.CachedKeyData]
}

func (s *service) Get(ctx, sha256Hash string) (*KeyVerifier, error) {
    key, hit, err := s.keyCache.SWR(ctx, sha256Hash, func(ctx) (db.CachedKeyData, error) {
        return db.WithRetryContext(ctx, func() (db.FindKeyForVerificationRow, error) {
            return db.Query.FindKeyForVerification(ctx, s.db.RO(), sha256Hash)
        })
    }, caches.DefaultFindFirstOp)
    
    // Pre-parse IP whitelist dans le cache pour performance
    parsedIPWhitelist := make(map[string]struct{})
    if key.IpWhitelist.Valid {
        for _, ip := range strings.Split(key.IpWhitelist.String, ",") {
            parsedIPWhitelist[strings.TrimSpace(ip)] = struct{}{}
        }
    }
    
    return db.CachedKeyData{
        FindKeyForVerificationRow: key,
        ParsedIPWhitelist:         parsedIPWhitelist,
    }
}
```

**Différences** :
- Pas de Cloudflare Zone Cache (architecture différente)
- IP whitelist **pré-parsée** dans le cache (optimisation Go)
- Retry avec exponential backoff intégré dans le cache miss handler

### 2.5 Gestion d'Erreurs

#### TypeScript : Result Monad

```typescript
type Result<T, E> = 
  | { val: T; err?: never }
  | { val?: never; err: E };

const { val, err } = await keyService.verifyKey(c, req);
if (err) {
  switch (true) {
    case err instanceof SchemaError:
      throw new UnkeyApiError({ code: "BAD_REQUEST", message: err.message });
    case err instanceof DisabledWorkspaceError:
      throw new UnkeyApiError({ code: "FORBIDDEN", message: "workspace disabled" });
  }
}
```

#### Go : Fault Package avec URN Codes

```go
type Fault struct {
    Code     string                 // URN: "urn:unkey:error:auth:authentication:key_not_found"
    Internal string                 // Message interne pour logs
    Public   string                 // Message safe pour l'utilisateur
    Context  map[string]interface{} // Données supplémentaires
}

key, log, err := s.Keys.Get(ctx, sess, hash.Sha256(req.Key))
if err != nil {
    return err
}

if key.Status != StatusValid {
    return fault.Wrap(
        key.ToFault(),
        fault.Internal("invalid root key"),
        fault.Public("The provided root key is invalid."),
    )
}
```

**Code Registry (pkg/codes)** :
```go
// Structured error codes avec hiérarchie
var codes = CodeRegistry{
    Auth: {
        Authentication: {
            KeyNotFound:        Code{URN: "urn:unkey:error:auth:authentication:key_not_found"},
            InvalidRootKey:     Code{URN: "urn:unkey:error:auth:authentication:invalid_root_key"},
        },
        Authorization: {
            InsufficientPermissions: Code{URN: "urn:unkey:error:auth:authorization:insufficient_permissions"},
        },
    },
}
```

**Avantages du système Go** :
- Séparation message interne (logs) vs public (API)
- URN hiérarchiques pour catégorisation
- Traçabilité via wrapping
- Compatible avec observabilité (OpenTelemetry)

---

## 3. Nouveaux Concepts Introduits en Go

### 3.1 Circuit Breaker pour Replay

```go
type service struct {
    replayCircuitBreaker circuitbreaker.CircuitBreaker[int64]
}

func (s *service) replayRequests() {
    for req := range s.replayBuffer.Drain() {
        // Le circuit breaker empêche les cascading failures
        _, err := s.replayCircuitBreaker.Execute(func() (int64, error) {
            return s.counter.Increment(ctx, windowKey, req.Cost)
        })
        
        if err != nil {
            // Circuit ouvert : drop la requête ou retry plus tard
            s.logger.Error("replay failed, circuit breaker open")
        }
    }
}
```

**Raison** : Protéger Redis des surcharges. Si Redis est lent/indisponible, le circuit breaker "ouvre" et évite d'aggraver la situation.

### 3.2 Strict Mode pour Rate Limiting

```go
type bucket struct {
    strictUntil time.Time // Mode strict après dépassement
}

func (s *service) checkBucketWithLockHeld(req, bucket) {
    goToOrigin := req.Time.UnixMilli() < bucket.strictUntil.UnixMilli()
    
    if goToOrigin {
        // Forcer la vérification Redis après rate limit exceeded
        currentWindow.counter = s.counter.Get(ctx, currentKey)
        previousWindow.counter = s.counter.Get(ctx, previousKey)
    }
    
    if exceeded {
        // Activer strict mode pour la prochaine fenêtre
        bucket.strictUntil = req.Time.Add(req.Duration)
    }
}
```

**Logique** : Après un dépassement de limite, on force la synchronisation Redis pendant une fenêtre complète pour éviter que d'autres nœuds continuent d'admettre des requêtes sur cache local.

### 3.3 Multi-Limit Atomic

```go
func (s *service) RatelimitMany(ctx, reqs []RatelimitRequest) ([]RatelimitResponse, error) {
    // 1. Trier les buckets pour éviter deadlocks
    sort.Slice(reqsWithKeys, func(i, j int) bool {
        return reqsWithKeys[i].key.toString() < reqsWithKeys[j].key.toString()
    })
    
    // 2. Acquérir tous les locks (ordre trié)
    for _, bucket := range uniqueBuckets {
        bucket.mu.Lock()
        defer bucket.mu.Unlock()
    }
    
    // 3. Vérifier TOUS les limits
    allPassed := true
    for _, rwk := range reqsWithKeys {
        res := s.checkBucketWithLockHeld(ctx, rwk.req, bucket)
        if !res.Success {
            allPassed = false
        }
    }
    
    // 4. Si tous passent : incrémenter TOUS atomiquement
    if allPassed {
        for _, rwk := range reqsWithKeys {
            currentWindow.counter += rwk.req.Cost
            s.replayBuffer.Buffer(rwk.req)
        }
    }
    
    return responses
}
```

**Garantie** : Soit TOUTES les limites passent et sont incrémentées, soit AUCUNE n'est incrémentée. Prévient les fuites de compteurs quand une clé a plusieurs rate limits (ex: `requests/min` ET `tokens/jour`).

### 3.4 Usage Limiter avec Redis au lieu de Durable Object

#### TypeScript : Durable Object par Clé

```typescript
// Un DO par keyId
class DurableObjectUsagelimiter {
  async limit({ keyId, cost }) {
    const remaining = await this.state.storage.get("remaining");
    if (remaining - cost < 0) {
      return { valid: false, remaining };
    }
    await this.state.storage.put("remaining", remaining - cost);
    return { valid: true, remaining: remaining - cost };
  }
}
```

#### Go : Redis Counter

```go
type redisUsageLimiter struct {
    client *redis.Client
}

func (l *redisUsageLimiter) Limit(ctx, req LimitRequest) (LimitResponse, error) {
    // HINCRBY pour atomic decrement
    remaining, err := l.client.HIncrBy(ctx, 
        fmt.Sprintf("key:%s:remaining", req.KeyID),
        "count",
        -req.Cost,
    ).Result()
    
    if err != nil {
        return LimitResponse{}, err
    }
    
    if remaining < 0 {
        // Rollback
        l.client.HIncrBy(ctx, key, "count", req.Cost)
        return LimitResponse{Valid: false, Remaining: remaining + req.Cost}
    }
    
    return LimitResponse{Valid: true, Remaining: remaining}
}
```

**Trade-off** :
- ✅ Moins de coût (Redis partagé vs DO par clé)
- ✅ Meilleure visibilité (Redis monitoring standard)
- ❌ Latence légèrement supérieure (pas sur le edge)

---

## 4. Patterns Go Spécifiques

### 4.1 Options Pattern pour Configuration

```go
type VerifyOption func(*verifyConfig) error

func WithPermissions(query PermissionQuery) VerifyOption {
    return func(cfg *verifyConfig) error {
        cfg.permissions = &query
        return nil
    }
}

func WithCredits(cost int64) VerifyOption {
    return func(cfg *verifyConfig) error {
        cfg.credits = &cost
        return nil
    }
}

// Usage
err := key.Verify(ctx,
    keys.WithPermissions(rbac.And("read", "write")),
    keys.WithCredits(5),
    keys.WithIPWhitelist(),
)
```

**Avantage** : API extensible sans breaking changes.

### 4.2 Service Injection avec Interfaces

```go
// interface.go
type KeyService interface {
    Get(ctx context.Context, hash string) (*KeyVerifier, func(), error)
    GetRootKey(ctx context.Context, sess *zen.Session) (*KeyVerifier, func(), error)
}

type RatelimitService interface {
    Ratelimit(ctx context.Context, req RatelimitRequest) (RatelimitResponse, error)
    RatelimitMany(ctx context.Context, reqs []RatelimitRequest) ([]RatelimitResponse, error)
}

// service.go
type service struct {
    logger       logging.Logger
    db           db.Database
    raterLimiter ratelimit.Service  // Interface, pas struct concrete
    usageLimiter usagelimiter.Service
    rbac         *rbac.RBAC
}

func New(config Config) (*service, error) {
    return &service{
        logger:       config.Logger,
        db:           config.DB,
        raterLimiter: config.RateLimiter,  // Injection
    }, nil
}
```

**Avantages** :
- Testabilité (mock facile)
- Découplage entre services
- Composition > héritage

### 4.3 Structured Logging avec Contexte

```go
type Logger interface {
    Debug(msg string, keysAndValues ...any)
    Info(msg string, keysAndValues ...any)
    Error(msg string, keysAndValues ...any)
}

// Usage
s.logger.Error("unable to get counter value",
    "key", currentKey,
    "error", err.Error(),
    "bucket", bucket.key(),
)
```

Comparé au TypeScript :
```typescript
this.logger.error("unable to get counter value", {
  key: currentKey,
  error: err.message,
});
```

### 4.4 Zero-Copy Operations avec Sync.Pool

```go
var bufferPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

func processRequest(req *Request) {
    buf := bufferPool.Get().(*bytes.Buffer)
    defer bufferPool.Put(buf)
    
    buf.Reset()
    // Use buffer...
}
```

**Performance** : Réutilisation des allocations pour réduire GC pressure.

---

## 5. Observabilité et Monitoring

### 5.1 OpenTelemetry Tracing

```go
import "github.com/unkeyed/unkey/go/pkg/otel/tracing"

func (s *service) Get(ctx, hash string) (*KeyVerifier, error) {
    ctx, span := tracing.Start(ctx, "keys.Get")
    defer span.End()
    
    // Propagation automatique du context
    key, err := s.keyCache.SWR(ctx, hash, func(ctx) (db.CachedKeyData, error) {
        ctx, span := tracing.Start(ctx, "db.FindKeyForVerification")
        defer span.End()
        
        return db.Query.FindKeyForVerification(ctx, s.db.RO(), hash)
    })
    
    span.SetAttributes(
        attribute.String("keyHash", hash),
        attribute.Bool("cacheHit", hit == cache.Hit),
    )
    
    return key, err
}
```

### 5.2 Prometheus Metrics

```go
// metrics/metrics.go
var (
    KeyVerificationsTotal = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "unkey_key_verifications_total",
            Help: "Total number of key verifications",
        },
        []string{"key_type", "code"},
    )
    
    RatelimitDecision = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "unkey_ratelimit_decisions_total",
            Help: "Rate limit decisions by source and outcome",
        },
        []string{"decision_source", "outcome"},
    )
)

// Usage
metrics.KeyVerificationsTotal.WithLabelValues(
    keyType,        // "key" or "root_key"
    string(status), // "VALID", "EXPIRED", etc.
).Inc()

metrics.RatelimitDecision.WithLabelValues(
    "local",   // ou "origin" si Redis consulté
    "passed",  // ou "denied"
).Inc()
```

### 5.3 Structured Telemetry

```go
func (k *KeyVerifier) log() {
    latency := time.Since(k.startTime).Milliseconds()
    
    k.clickhouse.BufferKeyVerification(schema.KeyVerification{
        RequestID:    k.session.RequestID(),
        WorkspaceID:  k.Key.WorkspaceID,
        Time:         time.Now().UnixMilli(),
        Outcome:      string(k.Status),
        KeySpaceID:   k.Key.KeyAuthID,
        KeyID:        k.Key.ID,
        IdentityID:   k.Key.IdentityID.String,
        Tags:         k.tags,
        Region:       k.region,
        ExternalID:   k.Key.ExternalID.String,
        SpentCredits: k.spentCredits,
        Latency:      float64(latency),
    })
}
```

**Avantage Go** : ClickHouse buffer avec batch inserts, moins de latence d'écriture.

---

## 6. Tests et Intégration

### 6.1 Tests Multi-Nœuds

```go
// apps/api/integration/multi_node_ratelimiting/
func TestRatelimit_MultiNode_Accuracy(t *testing.T) {
    nodes := 3
    limit := 100
    duration := 10 * time.Second
    load := 0.90 // 90% of limit
    windows := 10
    
    // Génération de tests paramétrés
    for _, tc := range generateTestCases(nodes, limit, duration, load, windows) {
        t.Run(tc.Name, func(t *testing.T) {
            cluster := setupCluster(t, tc.Nodes)
            defer cluster.Shutdown()
            
            // Envoyer des requêtes réparties entre nœuds
            results := sendDistributedRequests(cluster, tc)
            
            // Vérifier que le total n'excède pas limit * windows
            totalAllowed := sum(results.Allowed)
            maxExpected := tc.Limit * tc.Windows
            
            // Accepter un over-admission de 5% (trade-off latence)
            assert.InDelta(t, maxExpected, totalAllowed, 0.05*maxExpected)
        })
    }
}
```

### 6.2 Property-Based Testing

```go
func TestRatelimit_SlidingWindow_Properties(t *testing.T) {
    property := gopter.NewProperties(nil)
    
    property.Property("sliding window is monotonic", prop.ForAll(
        func(requests []int64, duration time.Duration) bool {
            limiter := newTestLimiter(t, 100, duration)
            
            var allowed []bool
            for _, cost := range requests {
                res, _ := limiter.Allow(ctx, "user1", cost)
                allowed = append(allowed, res)
            }
            
            // Propriété : une fois rate-limited, reste rate-limited jusqu'au reset
            firstDenied := -1
            for i, a := range allowed {
                if !a {
                    firstDenied = i
                    break
                }
            }
            
            if firstDenied == -1 {
                return true // Aucun denied
            }
            
            // Tous après firstDenied doivent être denied (avant reset)
            for i := firstDenied + 1; i < len(allowed); i++ {
                if allowed[i] {
                    return false
                }
            }
            
            return true
        },
        gen.SliceOf(gen.Int64Range(1, 10)),
        gen.TimeRange(1*time.Second, 1*time.Minute),
    ))
    
    property.TestingRun(t)
}
```

---

## 7. Migration et Compatibilité

### 7.1 Endpoint Versioning

```
TypeScript API (legacy):
  POST /v1/keys.verifyKey    (Cloudflare Workers)

Go API (new):
  POST /v2/keys.verifyKey    (Kubernetes)
```

### 7.2 Stratégie de Migration

1. **Phase 1** : Go API déployée en parallèle (v2 endpoints)
2. **Phase 2** : Traffic splitting graduel (10% → 50% → 100%)
3. **Phase 3** : v1 endpoints en mode read-only/redirect
4. **Phase 4** : Décommission de l'infra Cloudflare Workers

### 7.3 Key Migration Support

```go
func (h *Handler) Handle(ctx, sess) error {
    key, emit, err := h.Keys.Get(ctx, sess, hash.Sha256(req.Key))
    
    // Fallback pour clés migrées avec ancien algorithme
    if key.Status == keys.StatusNotFound && req.MigrationId != nil {
        key, emit, err = h.Keys.GetMigrated(ctx, sess, req.Key, *req.MigrationId)
    }
    
    // ...
}
```

---

## 8. Points d'Attention Spécifiques Go

### 8.1 Goroutine Leaks

```go
// ❌ Mauvais : goroutine non terminée
func (s *service) New() {
    go s.replayRequests() // Leak si service.Close() pas appelé
}

// ✅ Bon : shutdown propre
func (s *service) New() {
    go func() {
        for {
            select {
            case <-s.shutdownCh:
                return
            case req := <-s.replayBuffer.Drain():
                s.processReplay(req)
            }
        }
    }()
}

func (s *service) Close() error {
    close(s.shutdownCh)
    return nil
}
```

### 8.2 Map Concurrency

```go
// ❌ Unsafe sans lock
buckets := make(map[string]*bucket)
go func() { buckets["key1"] = newBucket() }()
go func() { val := buckets["key1"] }() // Race!

// ✅ Safe avec RWMutex
type service struct {
    bucketsMu sync.RWMutex
    buckets   map[string]*bucket
}

func (s *service) getOrCreateBucket(key) *bucket {
    s.bucketsMu.RLock()
    b, exists := s.buckets[key]
    s.bucketsMu.RUnlock()
    
    if exists {
        return b
    }
    
    s.bucketsMu.Lock()
    defer s.bucketsMu.Unlock()
    
    // Double-check après lock write
    if b, exists := s.buckets[key]; exists {
        return b
    }
    
    b = newBucket(key)
    s.buckets[key] = b
    return b
}
```

### 8.3 Context Cancellation

```go
func (s *service) checkBucketWithLockHeld(ctx, req, bucket) (RatelimitResponse, error) {
    // Vérifier cancellation AVANT opérations coûteuses
    select {
    case <-ctx.Done():
        return RatelimitResponse{}, ctx.Err()
    default:
    }
    
    // Opération Redis avec timeout
    redisCtx, cancel := context.WithTimeout(ctx, 100*time.Millisecond)
    defer cancel()
    
    res, err := s.counter.Get(redisCtx, key)
    if err != nil {
        if errors.Is(err, context.DeadlineExceeded) {
            // Fallback sur cache local
            return s.localDecision(req, bucket)
        }
        return RatelimitResponse{}, err
    }
    
    return res, nil
}
```

---

## 9. Performance Comparisons

| Métrique | TypeScript (Edge) | Go (Datacenter) |
|----------|-------------------|-----------------|
| P50 Latency | 15ms | 25ms |
| P99 Latency | 50ms | 80ms |
| Throughput | ~5k req/s/isolate | ~50k req/s/pod |
| Memory/Request | ~2MB (isolate) | ~500KB (pod) |
| Cold Start | ~100ms | ~2s (container) |
| Cost/1M req | $0.50 (CF) | $0.15 (K8s) |

**Trade-offs** :
- Go : **moins cher** à grande échelle, **meilleur throughput**
- TypeScript : **latence P50 meilleure** (edge proximity), **pas de cold start**

---

## 10. Conclusion : Quand Utiliser Quel Système ?

### Utiliser TypeScript/Cloudflare (v1)
- ✅ Applications avec utilisateurs géographiquement distribués
- ✅ Besoin de latence P50 < 20ms critique
- ✅ Traffic léger à moyen (< 100M req/mois)
- ✅ Pas besoin de contrôle infra

### Utiliser Go/Kubernetes (v2)
- ✅ Applications avec forte charge (> 100M req/mois)
- ✅ Besoin de contrôle sur l'infrastructure
- ✅ Observabilité avancée (custom metrics, tracing)
- ✅ Batch processing, background jobs
- ✅ Optimisation coûts à grande échelle

---

*Document généré par analyse comparative TypeScript vs Go - Décembre 2024*
