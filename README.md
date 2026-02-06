## Backstage Helm Template (Prod)

- Deploys Backstage with a Gateway API `HTTPRoute` to expose `https://my-backstage.com` via `httproute` settings in `envs/prod/backstage-prod-values.yml`.
- Secrets are sourced from AWS Secrets Manager through Kubernetes `SecretStore`/`ExternalSecret` (`secretEnv.secretStoreRef`), injecting GitLab OAuth/token values into the pod.
- PostgreSQL is provisioned by the PGO Crunchy Data operator (`postgres.*` block) with Longhorn as the `storageClass` for data and optional backups.
- The Backstage `app-config.production.yaml` and environment variables are injected via a ConfigMap (`appConfig.enabled: true` and `env` block).
- Bootstrap catalog entities create the initial admin group/user at launch.

### Key Files
- `envs/prod/backstage-prod-values.yml` – Helm values: registry secret, env vars, app-config/secret wiring, Gateway API route, PGO/Longhorn storage, resources, and image/tag.
- `envs/prod/app-config.production.yaml` – Backstage runtime config (base URL, backend, Postgres connection envs, GitLab auth provider, catalog integrations/providers).
- `envs/prod/bootstrap-admin.yaml` – Bootstrap entities for the admin group and user (`taxrakoto`).

### Auth & Integrations
- GitLab is the configured auth provider with OAuth credentials coming from AWS Secrets Manager (`GITLAB_CLIENT_ID`, `GITLAB_SECRET_OAUTH`); catalog provider pulls from GitLab with token `GITLAB_TOKEN`.

### Persistence
- Database: PGO-managed PostgreSQL 17; storage and optional backups use Longhorn via `storageClass: longhorn`.

### Exposure
- Gateway API `HTTPRoute` drives ingress; domain and path are set by `domain` and `httproute` in the values file (default path prefix `/`).
