# Unkey API Authentication System - Technical Analysis

## 1. Synthèse Exécutive

Unkey est une plateforme de gestion d'API keys en tant que service (KaaS) qui fournit un système complet d'authentification, d'autorisation RBAC (Role-Based Access Control), de rate limiting et de gestion du cycle de vie des clés. Le système est conçu pour fonctionner à l'edge (Cloudflare Workers) avec une architecture hautement optimisée pour la latence et la scalabilité, utilisant un pattern de cache SWR (Stale-While-Revalidate) et des Durable Objects pour la coordination distribuée.

Le cœur du système repose sur trois composants majeurs : (1) la génération et vérification cryptographique des clés, (2) un moteur RBAC flexible supportant des requêtes de permissions composables (AND/OR), et (3) un système de rate limiting distribué multi-niveau.

---

## 2. Extraction du Savoir-Faire Métier

### 2.1 Règles Métier Fondamentales

#### Règle A : Hiérarchie des Clés (Root Keys vs User Keys)

Le système distingue deux types de clés :

- **Root Keys** : Clés d'administration qui appartiennent à Unkey (workspace interne) mais sont associées à un workspace client via `forWorkspaceId`. Ces clés sont utilisées pour gérer l'API Unkey elle-même.
- **User Keys** : Clés standard créées par les clients pour leurs propres applications.

```typescript
// Détermination du workspace autorisé
authorizedWorkspaceId: data.key.forWorkspaceId ?? data.key.workspaceId
```

Cette distinction permet à Unkey de facturer et tracer les opérations tout en offrant aux clients un contrôle total sur leurs clés.

#### Règle B : Isolation par Workspace

Chaque ressource (clé, permission, rôle, identité) est strictement isolée par `workspaceId`. Aucune opération ne peut traverser les frontières d'un workspace. Cette règle est appliquée systématiquement dans toutes les requêtes :

```typescript
// Pattern d'isolation systématique
where: (table, { eq, and }) => and(
  eq(table.workspaceId, auth.authorizedWorkspaceId),
  eq(table.id, resourceId)
)
```

#### Règle C : Validité Multi-Critères des Clés

Une clé est considérée valide uniquement si TOUTES les conditions suivantes sont remplies :

1. **Existence** : La clé existe et n'est pas supprimée (`deletedAtM IS NULL`)
2. **Activation** : `enabled === true`
3. **Expiration** : `expires` est null ou dans le futur
4. **API Matching** : Si `apiId` est spécifié, la clé doit appartenir à cette API
5. **Workspace Actif** : Le workspace propriétaire doit être `enabled`
6. **Rate Limits** : Tous les rate limits configurés doivent passer
7. **Usage Limits** : Le compteur `remaining` doit être > 0 (si configuré)
8. **Permissions** : Si une `permissionQuery` est fournie, elle doit être satisfaite
9. **IP Whitelist** : Si l'API a une whitelist IP, l'IP client doit y figurer

#### Règle D : Précédence des Rate Limits

Les rate limits sont fusionnés avec une logique de précédence :
1. Les limites définies sur la **clé** ont priorité
2. Les limites définies sur l'**identité** sont utilisées en fallback
3. Les limites peuvent être overridées dynamiquement via la requête de vérification

```typescript
// Fusion avec précédence
for (const rl of dbRes.identity?.ratelimits ?? []) {
  ratelimits[rl.name] = rl;
}
for (const rl of dbRes.ratelimits ?? []) {
  ratelimits[rl.name] = rl; // Écrase les limites de l'identité
}
```

### 2.2 Workflow de Vérification de Clé

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         WORKFLOW DE VÉRIFICATION                                 │
└─────────────────────────────────────────────────────────────────────────────────┘

  Client Request                                                          
       │                                                                   
       ▼                                                                   
┌──────────────┐    ┌─────────────────┐    ┌──────────────────────────────┐
│ Parse Key    │───▶│ Hash (SHA-256)  │───▶│ Cache Lookup (SWR Pattern)  │
└──────────────┘    └─────────────────┘    └──────────────────────────────┘
                                                       │                   
                          ┌────────────────────────────┼────────────────────┐
                          ▼                            ▼                    │
                   ┌─────────────┐             ┌─────────────┐              │
                   │ Cache HIT   │             │ Cache MISS  │              │
                   │ (Memory/CF) │             │ (DB Query)  │              │
                   └─────────────┘             └─────────────┘              │
                          │                            │                    │
                          └────────────┬───────────────┘                    │
                                       ▼                                    │
                          ┌─────────────────────────┐                       │
                          │ Validate Key Data       │                       │
                          │ • Workspace enabled?    │                       │
                          │ • Key enabled?          │                       │
                          │ • Not expired?          │                       │
                          │ • API match?            │                       │
                          │ • IP whitelist?         │                       │
                          └─────────────────────────┘                       │
                                       │                                    │
                                       ▼                                    │
                          ┌─────────────────────────┐                       │
                          │ RBAC Permission Check   │                       │
                          │ (if permissionQuery)    │◄──────────────────────┘
                          └─────────────────────────┘                        
                                       │                                    
                                       ▼                                    
                          ┌─────────────────────────┐                       
                          │ Rate Limit Check        │                       
                          │ (Durable Objects)       │                       
                          └─────────────────────────┘                       
                                       │                                    
                                       ▼                                    
                          ┌─────────────────────────┐                       
                          │ Usage Limit Check       │                       
                          │ (remaining counter)     │                       
                          └─────────────────────────┘                       
                                       │                                    
                                       ▼                                    
                          ┌─────────────────────────┐                       
                          │ Return Result + Emit    │                       
                          │ Analytics Event         │                       
                          └─────────────────────────┘                       
```

### 2.3 Système de Permissions RBAC

#### Structure du Modèle de Données

```
┌─────────────┐         ┌──────────────────┐         ┌─────────────────┐
│   keys      │◄────────│  keys_roles      │────────►│     roles       │
│             │         │  (junction)      │         │                 │
│  • id       │         │  • keyId         │         │  • id           │
│  • hash     │         │  • roleId        │         │  • name         │
│  • workspaceId│       │  • workspaceId   │         │  • workspaceId  │
└─────────────┘         └──────────────────┘         └─────────────────┘
       │                                                      │
       │                                                      │
       ▼                                                      ▼
┌──────────────────┐                            ┌──────────────────────┐
│ keys_permissions │                            │  roles_permissions   │
│  (junction)      │                            │  (junction)          │
│  • keyId         │                            │  • roleId            │
│  • permissionId  │                            │  • permissionId      │
└──────────────────┘                            └──────────────────────┘
       │                                                      │
       └──────────────────────────┬───────────────────────────┘
                                  ▼
                         ┌─────────────────┐
                         │  permissions    │
                         │                 │
                         │  • id           │
                         │  • slug         │
                         │  • workspaceId  │
                         └─────────────────┘
```

#### Logique d'Évaluation des Permissions

Le système supporte des requêtes de permissions composables avec opérateurs `AND` et `OR` :

```typescript
type PermissionQuery<R extends string = string> =
  | R                                           // Permission simple
  | { and: Array<PermissionQuery<R>>; }         // Toutes requises
  | { or: Array<PermissionQuery<R>>; }          // Au moins une requise

// Exemple de requête complexe
buildQuery(({ and, or }) => 
  and("resource.read", or("admin", and("resource.write", "resource.delete")))
)
```

**Algorithme d'évaluation (récursif)** :
1. Si `query` est une string → vérifier si présente dans `permissions[]`
2. Si `query.and` → évaluer récursivement TOUTES les sous-requêtes, retourner false dès qu'une échoue
3. Si `query.or` → évaluer récursivement, retourner true dès qu'une réussit

### 2.4 Format des Permissions Unkey (Root Keys)

Les permissions pour les root keys suivent un format structuré :

```
{resource}.{id}.{action}
```

**Resources et Actions disponibles** :

| Resource | Actions |
|----------|---------|
| `api` | `read_api`, `create_api`, `delete_api`, `update_api`, `create_key`, `update_key`, `delete_key`, `encrypt_key`, `decrypt_key`, `read_key`, `verify_key`, `read_analytics` |
| `ratelimit` | `limit`, `create_namespace`, `read_namespace`, `update_namespace`, `delete_namespace`, `set_override`, `read_override`, `delete_override` |
| `rbac` | `create_permission`, `update_permission`, `delete_permission`, `read_permission`, `create_role`, `update_role`, `delete_role`, `read_role`, `add_permission_to_key`, `remove_permission_from_key`, `add_role_to_key`, `remove_role_from_key`, `add_permission_to_role`, `remove_permission_from_role` |
| `identity` | `create_identity`, `read_identity`, `update_identity`, `delete_identity` |

**Wildcards** : 
- `*` = accès total (legacy, éviter)
- `api.*.create_key` = créer des clés sur toutes les APIs

---

## 3. Analyse Technique Approfondie

### 3.1 Génération de Clés (KeyV1)

#### Structure Binaire

```
┌─────────────┬─────────────┬─────────────────────────────────┐
│ VERSION (1B)│  LENGTH (1B)│     RANDOM DATA (8-255 bytes)   │
└─────────────┴─────────────┴─────────────────────────────────┘
      │              │                      │
      ▼              ▼                      ▼
    [0x01]        [0x10]         [crypto.getRandomValues()]
                 (16 bytes)
```

#### Algorithme de Génération

```typescript
class KeyV1 {
  constructor(opts: { byteLength: number; prefix?: string }) {
    // 1. Valider la taille (8-255 bytes)
    if (opts.byteLength < 8 || opts.byteLength > 255) {
      throw new Error("v1 keys must be between 8 and 255 bytes long");
    }
    
    // 2. Générer l'aléatoire cryptographique
    this.random = crypto.getRandomValues(new Uint8Array(opts.byteLength));
    this.prefix = opts.prefix;
  }
  
  toString(): string {
    // 3. Construire le buffer avec version et longueur
    const buf = new Uint8Array(2 + this.random.length);
    buf[0] = 1;                    // Version
    buf[1] = this.random.length;   // Longueur
    buf.set(this.random, 2);       // Données aléatoires
    
    // 4. Encoder en Base58 (alphabet sans 0, O, I, l)
    const enc = base58.encode(buf);
    
    // 5. Ajouter le préfixe si présent
    return this.prefix ? `${this.prefix}_${enc}` : enc;
  }
}
```

**Choix de l'alphabet Base58** :
- Exclut `0, O, I, l` pour éviter la confusion visuelle
- Compatible copier-coller (pas de caractères spéciaux)
- Densité d'information optimale (~5.86 bits/caractère)

#### Stockage Sécurisé

Les clés ne sont **jamais** stockées en clair. Le système stocke :

1. **Hash SHA-256** (pour la lookup) : `await sha256(key)` → Base64
2. **Start prefix** : Les 5 premiers caractères après le préfixe (pour identification visuelle)
3. **Encrypted (optionnel)** : Si `recoverable=true`, la clé est chiffrée via le Vault service

```sql
-- Table keys
hash VARCHAR(256) NOT NULL  -- SHA-256 de la clé
start VARCHAR(256) NOT NULL  -- Préfixe visible (ex: "abc_123xx")

-- Table encrypted_keys (si recoverable)
encrypted TEXT NOT NULL      -- Clé chiffrée par le Vault
encryption_key_id VARCHAR    -- Référence à la clé de chiffrement
```

### 3.2 Système de Cache (Stale-While-Revalidate)

#### Architecture Multi-Niveau

```
┌─────────────────────────────────────────────────────────────────┐
│                      REQUEST FLOW                               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    MEMORY STORE (L1)                            │
│  • In-isolate Map                                               │
│  • Freshness: 60s                                               │
│  • Staleness: 5min                                              │
│  • Eviction: Probabilistic (10% chance, max 5000 items)         │
└─────────────────────────────────────────────────────────────────┘
                              │ MISS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                 CLOUDFLARE ZONE CACHE (L2)                      │
│  • Edge-distributed                                             │
│  • Domain: cache.unkey.dev                                      │
│  • Cache-Buster: "v9" (pour invalidation globale)               │
└─────────────────────────────────────────────────────────────────┘
                              │ MISS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       DATABASE (L3)                             │
│  • PlanetScale (MySQL)                                          │
│  • Primary/Readonly split                                       │
│  • Retry: 3 attempts avec SWR                                   │
└─────────────────────────────────────────────────────────────────┘
```

#### Pattern SWR (Stale-While-Revalidate)

```typescript
const CACHE_FRESHNESS_TIME_MS = 60_000;      // 60 secondes
const CACHE_STALENESS_TIME_MS = 300_000;     // 5 minutes

// Le pattern SWR permet de :
// 1. Retourner immédiatement les données du cache (même stales)
// 2. Déclencher une revalidation en arrière-plan si stale
// 3. Ne bloquer que si les données sont absentes ou expirées

await cache.keyByHash.swr(keyHash, async (h) => this.getData(h));
```

#### Invalidation du Cache

L'invalidation est effectuée de manière chirurgicale :

```typescript
// Après modification d'une clé
await Promise.all([
  cache.keyById.remove(key.id),
  cache.keyByHash.remove(key.hash)
]);
```

### 3.3 Rate Limiting Distribué

#### Architecture avec Durable Objects

```
┌─────────────────────────────────────────────────────────────────┐
│                    RATE LIMIT FLOW                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DURABLE OBJECT ID                            │
│  • Composé de: workspaceId + name + identifier                  │
│  • Garantit l'unicité globale                                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              CLOUDFLARE DURABLE OBJECT                          │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ Memory State:                                               ││
│  │  • current: number        (compteur actuel)                 ││
│  │  • alarmScheduled: number (timestamp de reset)              ││
│  └─────────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ /limit endpoint:                                            ││
│  │  1. Vérifier si alarm programmé                             ││
│  │  2. Tester current + cost > limit                           ││
│  │  3. Incrémenter current                                     ││
│  │  4. Persister dans storage                                  ││
│  └─────────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ alarm() handler:                                            ││
│  │  • Appelé au moment du reset                                ││
│  │  • Supprime tout l'état → DO disparaît                      ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

#### Multi-Rate Limiting

Le système supporte plusieurs limites simultanées :

```typescript
// Requête de vérification avec limites multiples
{
  ratelimits: [
    { name: "requests", limit: 500, duration: 3_600_000 },     // 500/heure
    { name: "tokens", limit: 20000, duration: 86_400_000 }     // 20k/jour
  ]
}

// Implémentation
const res = await this.rateLimiter.multiLimit(c, 
  Object.values(ratelimits).map(r => ({
    name: r.name,
    workspaceId: key.workspaceId,
    identifier: r.identity,
    cost: r.cost,
    interval: r.duration,
    limit: r.limit,
  }))
);
```

### 3.4 Usage Limiting (Remaining Counter)

#### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                  USAGE LIMIT FLOW                               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                DURABLE OBJECT (Usage Limiter)                   │
│  • Un DO par clé avec remaining != null                         │
│  • Stocke le compteur restant                                   │
│  • Atomique et consistent                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    REFILL MECHANISM                             │
│  • refillAmount: nombre à restaurer                             │
│  • refillDay: jour du mois (1-31, null=quotidien)               │
│  • lastRefillAt: timestamp du dernier refill                    │
│  • Exécuté par un workflow externe                              │
└─────────────────────────────────────────────────────────────────┘
```

#### Coût Variable

```typescript
// Le coût par défaut est 1, mais peut être customisé
const cost = req.remaining?.cost ?? DEFAULT_REMAINING_COST; // 1

const limited = await this.usageLimiter.limit({
  keyId: data.key.id,
  cost,  // Permet des opérations "coûteuses"
});
```

### 3.5 Système d'Identités

Les identités permettent de grouper les clés par utilisateur/organisation externe :

```
┌─────────────────────────────────────────────────────────────────┐
│                      IDENTITY                                   │
│  • externalId: référence vers le système client                 │
│  • meta: métadonnées JSON arbitraires                           │
│  • environment: "default", "test", "production"                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ 1:N
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       KEYS                                      │
│  • identityId: référence à l'identité                           │
│  • Hérite des ratelimits de l'identité                          │
└─────────────────────────────────────────────────────────────────┘
```

**Cas d'usage** : Un client veut que toutes les clés de son utilisateur `user_123` partagent les mêmes rate limits → créer une identité avec `externalId: "user_123"` et attacher les clés.

---

## 4. Patterns et Choix d'Implémentation

### 4.1 Design Patterns Identifiés

| Pattern | Utilisation | Justification |
|---------|-------------|---------------|
| **Service Layer** | `KeyService` | Encapsule la logique métier complexe de vérification |
| **Repository/Cache Pattern** | `Cache` avec `swr()` | Abstraction du stockage avec stratégie de cache |
| **Result Monad** | `Result<T, E>` | Gestion explicite des erreurs sans exceptions |
| **Builder Pattern** | `buildUnkeyQuery()` | Construction typesafe des requêtes RBAC |
| **Middleware Chain** | `init()`, `cors()`, `metrics()` | Pipeline de traitement des requêtes |
| **Durable Object Pattern** | Rate limiter, Usage limiter | État distribué consistent |

### 4.2 Idiomes TypeScript Notables

#### Result Monad avec Early Returns

```typescript
const { val, err } = await keyService.verifyKey(c, req);
if (err) {
  // Gestion explicite de l'erreur
  return Err(new UnkeyApiError({ code: "...", message: err.message }));
}
// val est garanti d'exister ici
```

#### Discriminated Unions pour les Réponses

```typescript
type VerifyKeyResult = 
  | { valid: false; code: "NOT_FOUND"; key?: never }
  | { valid: false; code: "DISABLED" | "EXPIRED"; key: Key }
  | { valid: true; code: "VALID"; key: Key };
```

#### waitUntil pour les Opérations Asynchrones

```typescript
// Les analytics et le cache sont mis à jour en arrière-plan
c.executionCtx.waitUntil(
  analytics.insertKeyVerification({ ... })
);
```

### 4.3 Dépendances Critiques

| Dépendance | Rôle | Impact si indisponible |
|------------|------|------------------------|
| **PlanetScale DB** | Stockage principal | Fallback sur cache, puis échec |
| **Cloudflare Zone Cache** | Cache L2 distribué | Dégradation performance |
| **Durable Objects** | Rate/Usage limiting | Limiting désactivé |
| **Vault Service** | Chiffrement des clés | Création de clés récupérables impossible |
| **ClickHouse** | Analytics | Analytics indisponibles, pas d'impact sur auth |

---

## 5. Points d'Attention (Savoir-Faire Tacite)

### 5.1 Gestion des Dates en Cache

⚠️ **Piège** : Le cache Cloudflare Zone sérialise les dates en strings.

```typescript
// Zone cache returns dates as strings
const expires = data.key.expires 
  ? new Date(data.key.expires).getTime()  // Reconversion nécessaire
  : undefined;
```

### 5.2 Retry avec Invalidation du Cache

En cas d'erreur de vérification, le système effectue un retry SANS cache :

```typescript
const res = await this._verifyKey(c, req).catch(async (err) => {
  this.logger.error("verify error, retrying without cache", { error: err.message });
  await this.cache.keyByHash.remove(await this.hash(req.key));
  return await this._verifyKey(c, req, { skipCache: true });
});
```

### 5.3 Hash Caching Local

Pour éviter les calculs SHA-256 répétés dans une même requête :

```typescript
private readonly hashCache = new Map<string, string>();

private async hash(key: string): Promise<string> {
  const cached = this.hashCache.get(key);
  if (cached) return cached;
  
  const hash = await sha256(key);
  this.hashCache.set(key, hash);
  return hash;
}
```

### 5.4 Création de Permissions/Rôles à la Volée

Lors de la création d'une clé, les permissions/rôles peuvent être créés automatiquement si le root key a les droits :

```typescript
// Si la permission n'existe pas ET que create=true ET que le root key a rbac.*.create_permission
const missingPermissionSlugs = permissionsSlugs.filter(
  (slug) => !permissions.some((permission) => permission.slug === slug),
);

if (missingPermissionSlugs.length > 0) {
  // Vérifier la permission de création
  const { val } = rbac.evaluatePermissions(
    buildUnkeyQuery(({ or }) => or("*", "rbac.*.create_permission")),
    auth.permissions,
  );
  if (val.valid) {
    await db.insert(schema.permissions).values(newPermissions);
  }
}
```

### 5.5 IP Whitelisting

L'extraction de l'IP client dépend des headers Cloudflare :

```typescript
const ip = c.req.header("True-Client-IP") ?? c.req.header("CF-Connecting-IP");
```

**Attention** : Ces headers ne sont fiables que derrière Cloudflare. En développement local, ils seront absents.

### 5.6 Audit Logging Différé

Les audit logs sont émis via `waitUntil` pour ne pas bloquer la réponse :

```typescript
await insertUnkeyAuditLog(c, undefined, auditLogs);
// Cette fonction utilise waitUntil en interne
```

---

## 6. Dettes Techniques et Risques Potentiels

### 6.1 Risques Identifiés

| Risque | Sévérité | Description |
|--------|----------|-------------|
| **Cache Inconsistency** | Moyenne | Le cache peut être désynchronisé en cas de modification directe en DB |
| **Workspace Not Found Edge Case** | Faible | Code de fallback pour workspace manquant suggère des données inconsistentes historiques |
| **Rate Limit Precision** | Faible | Les Durable Objects ont une latence incompressible (~50ms) |
| **Single Point of Failure** | Moyenne | Le Vault service est critique pour les clés récupérables |

### 6.2 Anti-Patterns Mineurs

1. **Logs excessifs** : Certains logs `info` en production pourraient impacter les performances, notamment la sérialisation JSON de grandes structures qui consomme CPU et mémoire :
   ```typescript
   this.logger.info("raw db response", { dbRes: JSON.stringify(dbRes) });
   // Impact: allocation mémoire pour la chaîne JSON + temps CPU pour sérialiser
   // des objets potentiellement volumineux avec relations imbriquées
   ```

2. **Magic Numbers** : Certaines valeurs hardcodées mériteraient des constantes nommées. Par exemple, la limite de 16 caractères pour les préfixes de clés est un compromis entre lisibilité et espace disponible dans les interfaces utilisateur (la plupart des préfixes utilisent 2-8 caractères comme `sk_`, `pk_`, `test_`).

3. **Code en évolution** : Certains paramètres sont marqués comme "bientôt requis" (`apiId` dans la vérification), indiquant une migration progressive de l'API.

### 6.3 Recommandations

1. **Ajouter du monitoring** sur les miss rate du cache pour détecter les dégradations
2. **Documenter** le format des permissions dans l'API publique
3. **Implémenter** des circuit breakers pour les dépendances externes (Vault, Analytics)
4. **Considérer** un mécanisme de soft-delete avec TTL pour les clés supprimées

---

## 7. Annexes

### 7.1 Codes de Réponse de Vérification

| Code | HTTP | Description |
|------|------|-------------|
| `VALID` | 200 | Clé valide |
| `NOT_FOUND` | 200 | Clé inexistante ou supprimée |
| `DISABLED` | 200 | Clé désactivée |
| `EXPIRED` | 200 | Clé expirée |
| `RATE_LIMITED` | 200 | Rate limit atteint |
| `USAGE_EXCEEDED` | 200 | Remaining = 0 |
| `FORBIDDEN` | 200 | API mismatch ou IP non whitelistée |
| `INSUFFICIENT_PERMISSIONS` | 200 | Permissions RBAC insuffisantes |

**Note** : Tous ces codes retournent HTTP 200 car c'est une "validation" réussie même si la clé est invalide.

### 7.2 Schema de Base de Données Simplifié

```sql
-- Principales tables du système d'authentification
CREATE TABLE workspaces (
  id VARCHAR(256) PRIMARY KEY,
  enabled BOOLEAN DEFAULT true
);

CREATE TABLE key_auth (
  id VARCHAR(256) PRIMARY KEY,
  workspace_id VARCHAR(256) NOT NULL,
  store_encrypted_keys BOOLEAN DEFAULT false,
  default_prefix VARCHAR(8),
  default_bytes INT DEFAULT 16
);

CREATE TABLE keys (
  id VARCHAR(256) PRIMARY KEY,
  key_auth_id VARCHAR(256) NOT NULL,
  workspace_id VARCHAR(256) NOT NULL,
  for_workspace_id VARCHAR(256),  -- Pour les root keys
  hash VARCHAR(256) NOT NULL UNIQUE,
  start VARCHAR(256) NOT NULL,
  enabled BOOLEAN DEFAULT true,
  expires DATETIME,
  remaining_requests INT,
  identity_id VARCHAR(256),
  INDEX (hash),
  INDEX (key_auth_id, deleted_at_m)
);

CREATE TABLE permissions (
  id VARCHAR(256) PRIMARY KEY,
  workspace_id VARCHAR(256) NOT NULL,
  slug VARCHAR(128) NOT NULL,
  UNIQUE (workspace_id, slug)
);

CREATE TABLE roles (
  id VARCHAR(256) PRIMARY KEY,
  workspace_id VARCHAR(256) NOT NULL,
  name VARCHAR(512) NOT NULL,
  UNIQUE (workspace_id, name)
);

CREATE TABLE keys_permissions (
  key_id VARCHAR(256) NOT NULL,
  permission_id VARCHAR(256) NOT NULL,
  workspace_id VARCHAR(256) NOT NULL,
  PRIMARY KEY (key_id, permission_id, workspace_id)
);

CREATE TABLE keys_roles (
  key_id VARCHAR(256) NOT NULL,
  role_id VARCHAR(256) NOT NULL,
  workspace_id VARCHAR(256) NOT NULL,
  PRIMARY KEY (role_id, key_id, workspace_id)
);

CREATE TABLE roles_permissions (
  role_id VARCHAR(256) NOT NULL,
  permission_id VARCHAR(256) NOT NULL,
  workspace_id VARCHAR(256) NOT NULL,
  PRIMARY KEY (role_id, permission_id, workspace_id)
);

CREATE TABLE identities (
  id VARCHAR(256) PRIMARY KEY,
  external_id VARCHAR(256) NOT NULL,
  workspace_id VARCHAR(256) NOT NULL,
  environment VARCHAR(256) DEFAULT 'default',
  meta JSON,
  UNIQUE (workspace_id, external_id, deleted)
);

CREATE TABLE ratelimits (
  id VARCHAR(256) PRIMARY KEY,
  name VARCHAR(256) NOT NULL,
  workspace_id VARCHAR(256) NOT NULL,
  key_id VARCHAR(256),
  identity_id VARCHAR(256),
  `limit` INT NOT NULL,
  duration BIGINT NOT NULL,
  auto_apply BOOLEAN DEFAULT false,
  UNIQUE (key_id, name),
  UNIQUE (identity_id, name)
);
```

### 7.3 Exemple de Flow Complet

**Scénario** : Vérification d'une clé avec rate limiting et permissions

```typescript
// 1. Client envoie une requête
POST /v1/keys.verifyKey
{
  "key": "sk_live_abc123xyz...",
  "apiId": "api_abc123",
  "authorization": {
    "permissions": { "and": ["documents.read", "documents.write"] }
  },
  "ratelimits": [
    { "name": "requests", "cost": 1 }
  ]
}

// 2. Le système :
//    a. Hash la clé → SHA-256
//    b. Cherche dans le cache (Memory → Cloudflare → DB)
//    c. Vérifie: enabled, expires, apiId match, workspace enabled
//    d. Évalue la permission query contre les permissions de la clé
//    e. Appelle le Durable Object pour le rate limit
//    f. Retourne le résultat

// 3. Réponse
{
  "valid": true,
  "code": "VALID",
  "keyId": "key_xyz789",
  "ownerId": "user_456",
  "permissions": ["documents.read", "documents.write", "documents.delete"],
  "roles": ["editor"],
  "ratelimit": {
    "limit": 1000,
    "remaining": 999,
    "reset": 1701547200000
  },
  "requestId": "req_abc123"
}
```

---

*Document généré par analyse du code source Unkey - Décembre 2024*
