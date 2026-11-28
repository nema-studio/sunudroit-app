# 13 · Authentification

Conception de la connexion des utilisateurs de l'app : menaces, jetons, tables, flux, sécurité Spring, tests.
Ce document **fait référence pour le backend** : quand il diffère de ce que l'app attend aujourd'hui, c'est l'app
qui s'adapte (principe posé le 28.11.2026).

> État : **proposition, 28 novembre 2026.** Décisions DEC-21 à DEC-27 ([11](11-decisions.md)). Rien n'est encore codé.

**Références** : OWASP ASVS 5.0 niveau 2 (chapitres authentification, sessions, jetons) ·
RFC 9700 (bonnes pratiques de sécurité OAuth 2.0) · RFC 8725 (bonnes pratiques JWT) ·
RFC 6750 (jetons *Bearer*) · RFC 9457 (Problem Details) · NIST SP 800-63B (codes à usage unique).

---

## 1. Choix d'ensemble

| Sujet | Décision | Règle |
|---|---|---|
| Approche | Le backend **émet ses propres jetons** ; Spring Security (*OAuth2 Resource Server*) les **vérifie** | DEC-21 |
| Jeton d'accès | JWT signé **ES256**, 15 minutes, champs standard (`iss`, `aud`, `sub`, `sid`, `jti`) | DEC-22, RG-42 |
| Jeton de rafraîchissement | Valeur aléatoire opaque (pas un JWT), 30 jours, **remplacée à chaque usage**, famille révoquée si un ancien jeton revient | DEC-23, RG-42 |
| Comptes de l'équipe | **Séparés** des comptes publics : autres tables, autre chaîne de sécurité, autre mode de connexion | DEC-24 |
| Blocage | **Immédiat** : chaque requête vérifie que la session est encore active | DEC-25, RG-45 |
| Code par e-mail | 6 chiffres, HMAC, 5 essais, 10 minutes, limites de demandes dans PostgreSQL | DEC-26, RG-41 |
| Envoi des e-mails | Port `EmailSender`, SMTP ; Mailpit en développement, Brevo en production ; envoi par événement enregistré | DEC-27 |

**Pourquoi l'approche C** (DEC-21) :
- **A, service externe** (Keycloak, Auth0) : lourd à exploiter seul ou coûteux quand les utilisateurs augmentent.
- **B, Spring Authorization Server** : le standard OAuth pour les apps mobiles (RFC 8252) passe par le navigateur.
  De plus, Spring Security 7.2.0 **refuse de donner un jeton de rafraîchissement à un client public** comme une app
  mobile (`OAuth2RefreshTokenGenerator`, vérifié dans le code source). Il faudrait le contourner.
- **C** garde un parcours natif dans l'app et s'appuie sur Spring pour toute la vérification. Les jetons ont le
  **format standard**, ce qui permet de passer à B plus tard sans changer les routes protégées ni l'app.

---

## 2. Menaces et protections

Chaque ligne a au moins un test (colonne « Test », voir §10).

| # | Menace | Protection | Test |
|---|---|---|---|
| M-01 | Deviner le code à 6 chiffres | 5 essais par demande, puis demande bloquée ; validité 10 minutes ; au plus 5 demandes par heure et par adresse | T-03, T-04 |
| M-02 | Deviner beaucoup de codes en parallèle | Compteur d'essais protégé par verrou optimiste (`@Version`) : deux essais simultanés ne peuvent pas lire le même compteur | T-05 |
| M-03 | Savoir si une adresse a un compte | `request` répond pareil pour toutes les adresses ; le compte n'est créé qu'à la vérification | T-06 |
| M-04 | Inonder une boîte e-mail, faire payer des envois | 5 demandes par heure et par adresse, 20 par heure et par IP ; délai de renvoi (`resendIn`) | T-07 |
| M-05 | Fausse adresse IP pour contourner la limite | L'IP vient de `X-Forwarded-For` **seulement** derrière le proxy de l'hébergeur (`server.forward-headers-strategy`) | T-08 |
| M-06 | Fuite de la base | Codes stockés en HMAC-SHA256 avec un secret serveur ; jetons de rafraîchissement stockés en SHA-256 ; rien en clair | T-09 |
| M-07 | Comparaison qui fuit par le temps de réponse | Comparaison en temps constant (`MessageDigest.isEqual`) | revue |
| M-08 | Vol du jeton de rafraîchissement | Rotation à chaque usage ; un ancien jeton présenté révoque **toute la session** (famille) | T-12 |
| M-09 | Vol du jeton d'accès | Durée courte (15 min) ; session vérifiée à chaque requête (révocation immédiate) ; HTTPS seulement | T-13 |
| M-10 | Jeton forgé ou modifié | Signature ES256 vérifiée par Spring ; `alg` imposé (pas de `none`, pas de HS256) ; `iss` et `aud` vérifiés | T-14 |
| M-11 | Jeton de l'app utilisé sur l'administration | Chaînes de sécurité séparées ; l'administration n'accepte pas les JWT de l'app (DEC-24) | T-15 |
| M-12 | Compte supprimé encore utilisable | Suppression = toutes les sessions révoquées, effet sur la requête suivante (DEC-25) | T-16 |
| M-13 | Prise de compte par changement d'e-mail | Code envoyé à la nouvelle adresse (RG-44) ; e-mail d'alerte à l'ancienne ; toutes les autres sessions révoquées | T-17 |
| M-14 | Données personnelles dans les journaux | Jamais d'e-mail, de code ni de jeton dans les logs ; seulement des identifiants techniques (RG-80) | T-18 |
| M-15 | Route oubliée, ouverte par erreur | Tout est refusé par défaut ; chaque route publique est listée ; un test parcourt toutes les routes | T-19 |
| M-16 | Clé de signature volée ou à changer | Clé privée hors du dépôt ; chaque clé a un `kid` ; deux clés acceptées pendant un changement | T-20 |

---

## 3. Modules et paquets

Organisation selon DEC-20 (par sujet, puis par couche).

```
sn.sunudroit.account                 ← comptes publics (utilisateurs de l'app)
├── package-info.java                ← API du module : AccountSessions (vérifie qu'une session est active)
├── user/                            ← AppUser : création, prénom, suppression
├── login/                           ← LoginCode : demande et vérification du code
├── session/                         ← UserSession, RefreshToken : émission, rotation, révocation
└── email/                           ← port EmailSender et son adaptateur SMTP

sn.sunudroit.security                ← infrastructure partagée
├── SecurityConfiguration            ← les chaînes de sécurité (§7)
├── TokenKeysConfiguration           ← clés ES256, JwtEncoder, JwtDecoder
├── ActiveSessionValidator           ← vérifie `sid` à chaque requête (appelle account)
└── ProblemAuthenticationEntryPoint  ← 401 et 403 au format Problem Details

sn.sunudroit.staff                   ← comptes de l'équipe (plus tard, avec le back-office)
```

Le module `security` dépend de l'API publique de `account` (`AccountSessions`), jamais de son intérieur.
`ModularityTests` le vérifie.

---

## 4. Données

Les tables de [06](06-modele-donnees.md) (section compte, encore en français) sont remplacées par celles-ci.

```mermaid
erDiagram
    app_user ||--o{ user_session : "sessions"
    user_session ||--o{ refresh_token : "jetons successifs"
    app_user |o--o{ login_code : "changement d'e-mail"

    app_user {
        uuid id PK
        varchar email "normalisée (RG-40), unique parmi les comptes actifs"
        varchar first_name "nul tant que non saisi"
        varchar last_name
        varchar status "ACTIVE, DELETION_REQUESTED"
        timestamptz created_at
        timestamptz last_login_at
        timestamptz deletion_requested_at
        bigint version
    }
    login_code {
        uuid id PK "le requestId"
        varchar purpose "LOGIN, EMAIL_CHANGE"
        varchar email
        uuid user_id FK "pour EMAIL_CHANGE"
        varchar code_hash
        int attempts
        varchar status "ISSUED, VERIFIED, EXPIRED, BLOCKED, REPLACED"
        inet ip_address
        timestamptz expires_at
        timestamptz created_at
        bigint version
    }
    user_session {
        uuid id PK "le sid du JWT"
        uuid user_id FK
        timestamptz created_at
        timestamptz last_refreshed_at
        timestamptz revoked_at
        varchar revoke_reason "LOGOUT, TOKEN_REUSE, ACCOUNT_DELETED, EMAIL_CHANGED"
        bigint version
    }
    refresh_token {
        uuid id PK
        uuid session_id FK
        varchar token_hash UK "SHA-256"
        timestamptz expires_at
        timestamptz used_at "rempli quand il est remplacé"
        timestamptz created_at
    }
```

| Choix | Pourquoi |
|---|---|
| `app_user` et pas `user` | `user` est un mot réservé de PostgreSQL |
| Unicité de l'e-mail **parmi les comptes actifs** | Index unique partiel `UNIQUE (email) WHERE status = 'ACTIVE'` : un compte en suppression libère son adresse, une nouvelle inscription est possible tout de suite ([07](07-cycles-de-vie.md) §10) |
| `user_session` séparée de `refresh_token` | Une session = un appareil connecté = une famille de jetons. La vérification de chaque requête lit **une seule ligne** par sa clé (`sid`). Révoquer une session révoque tous ses jetons |
| L'e-mail reste dans `app_user` | C'est le seul moyen de connexion en V1. Google et Apple viendront dans une table `external_identity (provider, subject, user_id)`, sans migrer les comptes (DEC-17) |
| `login_code.purpose` | La même table sert à la connexion et au changement d'adresse (RG-44) |
| `version` | Verrou optimiste : deux requêtes simultanées sur le même code ou la même session ne peuvent pas toutes les deux réussir (M-02) |

**Index** : `login_code (email, created_at)` et `login_code (ip_address, created_at)` pour compter les demandes de la
dernière heure ; `refresh_token (session_id)`.

**Purge** (tâche planifiée, CU-40) : codes de plus de 24 heures, sessions révoquées ou expirées depuis plus de 30 jours,
comptes à J+30 (RG-45). Quand il y aura plusieurs serveurs, un verrou (ShedLock) garantit qu'une tâche ne tourne qu'une fois.

---

## 5. Jetons

### Jeton d'accès (JWT)

```json
{ "alg": "ES256", "typ": "JWT", "kid": "2026-11" }
{
  "iss": "https://api.<domaine>",
  "aud": "sunudroit-app",
  "sub": "8b0e6c1e-…",
  "sid": "f3a1…",
  "jti": "c9d2…",
  "iat": 1795862400,
  "exp": 1795863300
}
```

- **Pas d'e-mail ni de prénom dans le jeton** (RG-80) : l'app les reçoit dans `user`.
- `sub` = identifiant du compte (UUID), jamais l'adresse.
- `sid` = identifiant de la session : c'est lui qui permet le blocage immédiat (DEC-25).
- Spring vérifie la signature, `exp` et `nbf` (60 secondes de tolérance d'horloge), `iss` et `aud`.
- **Clés** : paire EC P-256. La clé privée vient d'une variable d'environnement de l'hébergeur, jamais du dépôt.
  Pendant un changement de clé, le serveur signe avec la nouvelle et accepte encore l'ancienne jusqu'à l'expiration des
  derniers jetons (15 minutes). Publication des clés publiques (`/.well-known/jwks.json`) : seulement le jour où un autre
  service devra vérifier nos jetons.

### Jeton de rafraîchissement

- 32 octets aléatoires (`SecureRandom`), encodés en Base64 URL : 256 bits, impossibles à deviner.
- Stocké en **SHA-256** : un HMAC ou Argon2 n'apporte rien sur une valeur de cette entropie.
- Valable 30 jours après son émission. Chaque usage le remplace par un nouveau (rotation, RG-42).
- **Règle stricte, sans délai de grâce** : un jeton déjà utilisé qui revient révoque la session (`TOKEN_REUSE`).
  Conséquence pour l'app : elle ne lance **jamais deux rafraîchissements en même temps** (un seul appel en cours,
  les autres attendent son résultat).

---

## 6. Flux

### Demander un code

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant API as API (account)
    participant DB as PostgreSQL
    participant Out as event_publication
    participant Mail as SMTP

    App->>API: POST /auth/email/request {email}
    API->>API: normalise l'adresse (RG-40)
    API->>DB: compte les demandes de la dernière heure (adresse, IP)
    alt limite atteinte
        API-->>App: 429 RATE_LIMITED + Retry-After
    else
        API->>DB: passe l'ancien code ISSUED à REPLACED
        API->>DB: crée login_code (HMAC du code, expire dans 10 min)
        API->>Out: événement LoginCodeRequested (même transaction)
        API-->>App: 200 {requestId, expiresIn, resendIn}
        Out-->>Mail: après validation : envoie l'e-mail (réessaie si échec)
    end
```

Le code en clair n'existe qu'en mémoire, le temps de calculer son HMAC et de le mettre dans l'événement d'envoi.
L'événement est effacé de `event_publication` une fois l'e-mail envoyé (`spring.modulith.events.completion-mode: delete`) ;
un envoi qui échoue définitivement est effacé par la purge, et le code a de toute façon expiré après 10 minutes.

### Vérifier le code et ouvrir une session

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant API as API (account)
    participant DB as PostgreSQL

    App->>API: POST /auth/email/verify {requestId, code}
    API->>DB: lit login_code
    alt introuvable, expiré, remplacé
        API-->>App: 400 CODE_EXPIRED
    else bloqué
        API-->>App: 400 TOO_MANY_ATTEMPTS
    else code faux
        API->>DB: attempts + 1 (BLOCKED au 5e)
        API-->>App: 400 INVALID_CODE {attemptsLeft}
    else code juste
        API->>DB: login_code VERIFIED
        API->>DB: trouve ou crée app_user
        API->>DB: crée user_session + refresh_token
        API-->>App: 200 {accessToken, refreshToken, expiresAt, user, isNewUser}
    end
```

Un compte en `DELETION_REQUESTED` ne peut pas se reconnecter. Une nouvelle inscription avec la même adresse crée un
nouveau compte vide ([07](07-cycles-de-vie.md) §10) : l'ancien compte libère son adresse au moment de la suppression.

### Requête protégée (blocage immédiat)

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant SS as Spring Security
    participant V as ActiveSessionValidator
    participant DB as PostgreSQL
    participant C as Controller

    App->>SS: GET /me (Authorization: Bearer …)
    SS->>SS: signature, exp, iss, aud
    SS->>V: sid du jeton
    V->>DB: user_session active ? (lecture par clé)
    alt révoquée
        V-->>SS: refus
        SS-->>App: 401 SESSION_REVOKED
    else active
        SS->>C: requête authentifiée (sub, sid)
        C-->>App: 200
    end
```

`ActiveSessionValidator` est un `OAuth2TokenValidator<Jwt>` ajouté aux validateurs standard de Spring : c'est le point
d'extension prévu pour ce besoin. Coût : une lecture par clé primaire et par requête, négligeable pour PostgreSQL.
Pas de cache en V1, pour que le blocage reste immédiat même avec plusieurs serveurs.

### Rafraîchir

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant API as API (account)
    participant DB as PostgreSQL

    App->>API: POST /auth/refresh {refreshToken}
    API->>DB: cherche refresh_token par son SHA-256
    alt inconnu ou expiré, ou session révoquée
        API-->>App: 401 SESSION_REVOKED
    else déjà utilisé (vol probable)
        API->>DB: révoque la session (TOKEN_REUSE)
        API->>API: événement RefreshTokenReuseDetected (alerte)
        API-->>App: 401 SESSION_REVOKED
    else valide
        API->>DB: marque le jeton utilisé, crée le suivant (même transaction)
        API-->>App: 200 {accessToken, refreshToken, expiresAt, user}
    end
```

**Déconnexion** (`POST /auth/logout`) : révoque la session (`LOGOUT`) ; répond 204 même si le jeton est inconnu.
**Suppression du compte** (`DELETE /me`) : statut `DELETION_REQUESTED`, toutes les sessions révoquées
(`ACCOUNT_DELETED`), dans la même transaction.

---

## 7. Configuration de Spring Security

Une chaîne par type de client (`securityMatcher`), essayées dans l'ordre :

| Ordre | Chaîne | Routes | Authentification | Session | CSRF |
|---|---|---|---|---|---|
| 1 | Administration JSON | `/api/v1/admin/**` | Développement : HTTP Basic (`editor`) ; ensuite comptes de l'équipe (DEC-24) | aucune | non (pas de cookie) |
| 2 | App | `/api/v1/**` | JWT (*Resource Server*) | aucune (`STATELESS`) | non (pas de cookie) |
| 3 | Back-office web (plus tard) | `/admin/**` | Formulaire + 2e facteur (DEC-11) | cookie de session | **oui** |
| 4 | Le reste | `/actuator/health`, `/error` publics | | | |

Routes publiques de la chaîne 2, et **seulement** celles-ci : `POST /auth/email/request`, `POST /auth/email/verify`,
`POST /auth/refresh`, `POST /auth/logout`, `GET /corpus/**`, `PUT /devices/{id}` (jeton facultatif). Tout le reste exige
un jeton (`anyRequest().authenticated()`), et tout ce qui n'est dans aucune chaîne est refusé.

Autres réglages :
- **Erreurs** : un `AuthenticationEntryPoint` et un `AccessDeniedHandler` répondent en Problem Details
  (`UNAUTHENTICATED`, `SESSION_REVOKED`, `FORBIDDEN`) avec l'en-tête `WWW-Authenticate: Bearer error="invalid_token"` (RFC 6750).
- **Droits fins** : `@EnableMethodSecurity` et `@PreAuthorize` sur les use cases sensibles.
- **CORS** : désactivé. Une app mobile n'en a pas besoin ; on l'ouvrira pour un futur client web, domaine par domaine.
- **En-têtes** : ceux de Spring par défaut, et HSTS en production.
- **Identité dans le code** : les controllers reçoivent `@AuthenticationPrincipal Jwt jwt` et lisent `sub` ; jamais
  d'identifiant de compte venant du corps de la requête.

---

## 8. Comptes de l'équipe (DEC-24)

- Module `staff`, table `staff_member`, construits avec le back-office. **Aucune table commune** avec `app_user`.
- Mot de passe haché en Argon2id (`DelegatingPasswordEncoder`), 2e facteur TOTP, rôles `EDITOR`, `REVIEWER`, `ADMIN`.
- Une même personne peut avoir un compte public et un compte d'équipe : ce sont deux comptes distincts.
- **Pourquoi** : une faille dans la connexion publique (code par e-mail) ne doit jamais donner accès à l'édition du
  corpus. Les deux connexions n'ont ni les mêmes risques ni les mêmes règles.
- En attendant : le compte `editor` du profil `dev` (DEC-19), absent en production.

---

## 9. Journaux, audit, mesures

| Événement (Spring Modulith) | Contenu | Usage |
|---|---|---|
| `LoginCodeRequested` | id de la demande, adresse, code | Envoi de l'e-mail ; **seul** endroit où le code circule |
| `UserLoggedIn` | id du compte, id de la session, nouveau compte ou non | Statistiques, `last_login_at` |
| `LoginCodeBlocked` | id de la demande | Mesure des tentatives |
| `SessionRevoked` | id de la session, motif | Audit |
| `RefreshTokenReuseDetected` | id du compte, id de la session | **Alerte** : vol probable |

- Journaux : identifiants techniques seulement (RG-80). Un test vérifie qu'aucune adresse e-mail n'apparaît (T-18).
- Mesures (Micrometer, Actuator) : codes demandés, codes refusés, demandes limitées, réutilisations détectées.

---

## 10. Tests de sécurité

| Test | Vérifie |
|---|---|
| T-01 | Parcours complet : demande, e-mail reçu (Mailpit ou faux `EmailSender`), vérification, appel de `/me` |
| T-02 | Le code n'est jamais stocké en clair ; le HMAC change si le secret change |
| T-03 | 5 codes faux bloquent la demande ; le bon code est ensuite refusé |
| T-04 | Un code de plus de 10 minutes est refusé (horloge simulée avec `Clock`) |
| T-05 | Deux vérifications simultanées : une seule réussit |
| T-06 | Même réponse et même travail pour une adresse connue ou inconnue |
| T-07 | 6e demande dans l'heure pour une adresse : 429 avec `Retry-After` ; 21e pour une IP : 429 |
| T-08 | Un en-tête `X-Forwarded-For` envoyé directement par le client est ignoré |
| T-09 | Le jeton de rafraîchissement n'est stocké qu'en SHA-256 |
| T-10 | Une nouvelle demande de code rend l'ancienne inutilisable |
| T-11 | Le rafraîchissement donne un nouveau couple de jetons et rend l'ancien inutilisable |
| T-12 | Un ancien jeton de rafraîchissement présenté : session révoquée, le nouveau jeton est refusé aussi |
| T-13 | Après la déconnexion, le jeton d'accès encore valable est refusé (401 `SESSION_REVOKED`) |
| T-14 | Jetons refusés : signature fausse, `alg: none`, HS256, `aud` ou `iss` différent, expiré |
| T-15 | Un JWT de l'app est refusé sur `/api/v1/admin/**` |
| T-16 | Après `DELETE /me`, toutes les sessions sont refusées à la requête suivante |
| T-17 | Changement d'adresse : code à la nouvelle, alerte à l'ancienne, autres sessions révoquées |
| T-18 | Aucune adresse e-mail, aucun code ni jeton dans les journaux d'un parcours complet |
| T-19 | Chaque route non publique répond 401 sans jeton |
| T-20 | Un jeton signé par l'ancienne clé reste accepté pendant le changement de clé, puis refusé |

---

## 11. Écarts avec l'app actuelle

L'app s'adapte au backend sur ces points :

| Point | Aujourd'hui dans l'app | À faire |
|---|---|---|
| Rafraîchissement | Peut partir plusieurs fois en parallèle | Un seul rafraîchissement à la fois (§5) |
| Réponse 401 `SESSION_REVOKED` sur une requête | Non gérée hors `/auth/refresh` | Retour au mode visiteur, comme pour un rafraîchissement refusé |
| `Retry-After` sur 429 | Ignoré | L'afficher dans le compte à rebours |
| Faux serveur (`MockAuthApi`) | Code `123456` | À garder pour le développement, avec les mêmes codes d'erreur |

---

## 12. Mise en œuvre, étape par étape

Chaque étape se termine par ses tests, avant de passer à la suivante.

| # | Étape | Tests |
|---|---|---|
| 1 | Dépendances : `spring-boot-starter-mail`, `spring-boot-starter-security-oauth2-resource-server` ; Mailpit dans `compose.yaml` | L'application démarre |
| 2 | Migration `app_user`, entité `AppUser`, repository | Repository |
| 3 | `login_code`, `RequestLoginCodeUseCase`, port `EmailSender`, événement d'envoi | T-02, T-06, T-07, T-10 ; e-mail visible dans Mailpit |
| 4 | `user_session`, `refresh_token`, clés ES256, `VerifyLoginCodeUseCase` | T-01, T-03, T-04, T-05, T-09 |
| 5 | Chaîne de sécurité de l'app, `ActiveSessionValidator`, erreurs 401, `GET` et `PATCH /me` | T-13, T-14, T-15, T-19 |
| 6 | `RefreshSessionUseCase`, `LogoutUseCase` | T-11, T-12 |
| 7 | IP derrière le proxy, journaux, mesures | T-08, T-18 |
| 8 | Brancher l'app (`EXPO_PUBLIC_API_URL`) et les écarts du §11 | Connexion réelle sur le simulateur |
| Ensuite | `DELETE /me`, changement d'adresse, purge planifiée, changement de clé | T-16, T-17, T-20 |
