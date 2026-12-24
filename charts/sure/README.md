# sure

![Version: 0.2.4](https://img.shields.io/badge/Version-0.2.4-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.7.7](https://img.shields.io/badge/AppVersion-0.7.7-informational?style=flat-square)
Self-hosted personal finance and budgeting app (community fork of Maybe Finance)
**Homepage:** <https://sure.am/>

## Features
- Single pod running both the Rails/Puma web server (`:3000`, including the
  `/mcp` endpoint) and the Sidekiq worker, sharing the storage/tmp volumes
- PostgreSQL via the packaged `postgres` subchart, or CloudNativePG (`cnpg.enabled`)
- Packaged Redis subchart (or bring your own via `redis.external`) — used as
  the Sidekiq broker and the Rails cache store
- Env-based OpenID Connect, SMTP and OpenAI-compatible AI assistant config,
  injected via `envFromSecrets`

## Database
Offer either the packaged `postgres` subchart (default) or CloudNativePG,
mutually exclusive:

```yaml
postgres:
  enabled: false
cnpg:
  enabled: true
  clusterName: sure-db
rawResources:
  db:
    enabled: true
    manifest:
      apiVersion: postgresql.cnpg.io/v1
      kind: Cluster
      spec:
        instances: 1
        imageCatalogRef:
          apiGroup: postgresql.cnpg.io
          kind: ClusterImageCatalog
          name: postgresql
          major: 18
        storage:
          size: 5Gi
```

## Redis
The packaged Redis subchart is enabled by default with authentication. To use an
existing Redis instead:

```yaml
redis:
  enabled: false
  external:
    host: my-redis.example.com
    secretKeyRef:
      name: my-redis
      key: redis-password
```

## Install

```bash
helm install sure oci://ghcr.io/swagner-de/charts/sure
```

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://bjw-s-labs.github.io/helm-charts/ | common | 5.4.0 |
| oci://registry-1.docker.io/cloudpirates | postgres | 0.24.2 |
| oci://registry-1.docker.io/cloudpirates | redis | 0.42.11 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| appDomain | string | `""` | Domain Sure is reached at. Used for mailer links (APP_DOMAIN) and as the default WebAuthn RP ID when webauthn.rpId is unset. |
| cnpg | object | `{"clusterName":"sure-db","enabled":false,"prependReleaseName":false}` | CloudNativePG database configuration. Mutually exclusive with `postgres`. |
| cnpg.clusterName | string | `"sure-db"` | CNPG cluster name |
| cnpg.enabled | bool | `false` | Enable CNPG operator integration |
| cnpg.prependReleaseName | bool | `false` | Prepend release name and chart name to clusterName (use when the CNPG cluster is deployed via rawResources and the release name differs from the chart name) |
| config | object | `{}` | Extra environment variables (plain, non-secret). Use for the OIDC redirect URI, SMTP host settings, the OpenAI-compatible endpoint/model, legal URLs, etc. See https://github.com/we-promise/sure/blob/main/.env.example |
| envFromSecrets | list | `[]` | Existing secrets injected as environment variables into both containers. Use this to provide SECRET_KEY_BASE, OIDC client credentials, SMTP credentials, and the OpenAI-compatible access token from ExternalSecrets. Each entry: {name: <secret>, optional: <bool>}. |
| ingress | object | `{"main":{"enabled":false}}` | Ingress configuration (disabled by default; prefer the Gateway API `route`). |
| ingress.main.enabled | bool | `false` | Enable ingress |
| networkPolicy | object | `{"enabled":true,"gatewayNamespace":"envoy-gateway-system"}` | NetworkPolicy configuration. When enabled, restricts the pod to: ingress from the gateway namespace (to :3000), and egress to DNS, the database, Redis, and outbound HTTP(S) (bank/market-data providers, OIDC, SMTP, AI). |
| networkPolicy.enabled | bool | `true` | Create a NetworkPolicy for the app pod |
| networkPolicy.gatewayNamespace | string | `"envoy-gateway-system"` | Namespace of the Gateway/ingress controller allowed to reach the app |
| onboardingState | string | `"open"` | Controls the local signup page (valid: open, closed, invite_only). Leave "open" for first-run setup (creating the super-admin account), then switch to "closed" once onboarded — either here or on the Self-Hosting settings page. See docs/hosting/docker.md "Upgrading" and the Self-Hosting settings page in-app. |
| persistence | object | `{"storage":{"accessMode":"ReadWriteOnce","enabled":true,"existingClaim":"","size":"10Gi"}}` | Persistent storage configuration. |
| persistence.storage | object | `{"accessMode":"ReadWriteOnce","enabled":true,"existingClaim":"","size":"10Gi"}` | Active Storage uploads (bank statement/CSV imports, PDF imports, exports), mounted at /rails/storage and shared by the web and worker containers. |
| persistence.storage.accessMode | string | `"ReadWriteOnce"` | Storage access mode |
| persistence.storage.enabled | bool | `true` | Enable storage persistence |
| persistence.storage.existingClaim | string | `""` | Use an existing PVC instead of provisioning one |
| persistence.storage.size | string | `"10Gi"` | Storage volume size |
| postgres | object | `{"auth":{"database":"sure_production","password":"CHANGEME","username":"sure"},"enabled":true,"persistence":{"accessMode":"ReadWriteOnce","enabled":true,"size":"5Gi"}}` | PostgreSQL database configuration (packaged subchart). Mutually exclusive with `cnpg`. |
| postgres.auth | object | `{"database":"sure_production","password":"CHANGEME","username":"sure"}` | PostgreSQL authentication |
| postgres.auth.database | string | `"sure_production"` | Database name |
| postgres.auth.password | string | `"CHANGEME"` | Database password |
| postgres.auth.username | string | `"sure"` | Database username |
| postgres.enabled | bool | `true` | Enable packaged PostgreSQL |
| postgres.persistence | object | `{"accessMode":"ReadWriteOnce","enabled":true,"size":"5Gi"}` | PostgreSQL persistence |
| postgres.persistence.accessMode | string | `"ReadWriteOnce"` | Storage access mode |
| postgres.persistence.enabled | bool | `true` | Enable PostgreSQL persistence |
| postgres.persistence.size | string | `"5Gi"` | PostgreSQL volume size |
| redis | object | `{"architecture":"standalone","auth":{"enabled":true,"existingSecret":"","existingSecretPasswordKey":"redis-password","password":"CHANGEME"},"enabled":true,"external":{"host":"","secretKeyRef":{}},"persistence":{"enabled":true,"size":"1Gi"}}` | Redis configuration. Uses the packaged Redis subchart by default; set `enabled: false` and fill in `external` to use an existing Redis. Used as the Sidekiq broker and the Rails cache store. |
| redis.architecture | string | `"standalone"` | Redis architecture |
| redis.auth | object | `{"enabled":true,"existingSecret":"","existingSecretPasswordKey":"redis-password","password":"CHANGEME"}` | Redis authentication |
| redis.auth.enabled | bool | `true` | Enable Redis authentication |
| redis.auth.existingSecret | string | `""` | Use an existing Secret for the Redis password (instead of `password`) |
| redis.auth.existingSecretPasswordKey | string | `"redis-password"` | Key in the existing Secret holding the Redis password (also the key in the auto-generated Secret when the packaged Redis manages its own password) |
| redis.auth.password | string | `"CHANGEME"` | Redis password |
| redis.enabled | bool | `true` | Enable the packaged Redis subchart |
| redis.external | object | `{"host":"","secretKeyRef":{}}` | External Redis (used only when `redis.enabled: false`) |
| redis.external.host | string | `""` | External Redis host |
| redis.external.secretKeyRef | object | `{}` | Reference to a Secret holding the external Redis password |
| redis.persistence | object | `{"enabled":true,"size":"1Gi"}` | Redis persistence |
| redis.persistence.enabled | bool | `true` | Enable Redis persistence |
| redis.persistence.size | string | `"1Gi"` | Redis volume size |
| secrets | object | `{"app":{"enabled":true,"stringData":{"SECRET_KEY_BASE":"CHANGEME"}}}` | Application secrets rendered into a Secret and injected via envFrom. For production, disable this and supply an existing Secret via envFromSecrets (e.g. an ExternalSecret) carrying SECRET_KEY_BASE. |
| secrets.app.enabled | bool | `true` | Create the packaged application Secret |
| secrets.app.stringData.SECRET_KEY_BASE | string | `"CHANGEME"` | Rails secret key base (REQUIRED). Generate with `openssl rand -hex 64`. A stable value is required: replacing it on an existing install makes sessions and encrypted data (API keys, provider tokens) unreadable. |
| webauthn | object | `{"allowedOrigins":"","rpId":""}` | WebAuthn / passkey configuration. RP ID is usually the registrable domain (example.com), not a full URL. Allowed origins is a comma-separated list of full origins (scheme included). See docs/hosting/webauthn.md. |

## Authentication (OIDC)
Sure supports OpenID Connect via environment variables. Provide the client
credentials and issuer through an external Secret referenced in `envFromSecrets`
(`OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_ISSUER`) and set the non-secret
`OIDC_REDIRECT_URI` in `config`. The callback URL is
`<scheme>://<host>/auth/openid_connect/callback`. To hide the local
email/password login form, set `config.AUTH_LOCAL_LOGIN_ENABLED: "false"`. See
https://github.com/we-promise/sure/blob/main/docs/hosting/oidc.md

## Email (SMTP)
SMTP is configured via environment variables. Set the host settings in `config`
(`SMTP_ADDRESS`, `SMTP_PORT`, `SMTP_TLS_ENABLED`, `SMTP_TLS_SKIP_VERIFY`) and
supply `SMTP_USERNAME`/`SMTP_PASSWORD`/`EMAIL_SENDER` via an external Secret in
`envFromSecrets`.

## AI assistant (optional)
Sure's chat assistant and background AI jobs (categorization, PDF import) can
use any OpenAI-compatible endpoint. Set `config.OPENAI_URI_BASE` and
`config.OPENAI_MODEL`, and supply `OPENAI_ACCESS_TOKEN` via an external Secret
in `envFromSecrets`. Leave all three unset to disable the AI assistant.

## Security
The web and worker containers run fully hardened: `runAsNonRoot: true` (UID/GID
1000), `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, all
capabilities dropped, seccomp `RuntimeDefault`. Writable paths (`/rails/tmp`,
`/rails/log`) are `emptyDir`s; `/rails/storage` is the persistent volume.

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| swagner-de | <swagner-de@users.noreply.github.com> |  |
