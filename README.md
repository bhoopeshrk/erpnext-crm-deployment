# ERPNext + Frappe CRM (ARM64)

Reproducible ARM64 image build and Docker Compose deployment for ERPNext 16 with Frappe CRM 16.

## Pinned application versions

- Frappe Framework builder branch: `version-16`
- ERPNext: `v16.63.0`
- Frappe CRM: `v16.8.0`
- frappe_docker build definitions: commit `630d41287eb4521db0df442e7801012873f42391`

The image is built in GitHub Actions for `linux/arm64` and published to GHCR. The VPS does not build application images.

## Build

A push to `main` that changes `apps.json`, the workflow, or this README starts the build. A manual run is also available under GitHub Actions.

The workflow publishes:

- `ghcr.io/bhoopeshrk/erpnext-crm-deployment:latest`
- `ghcr.io/bhoopeshrk/erpnext-crm-deployment:sha-<commit>`

The `apps.json` manifest is passed as a BuildKit secret.

## Coolify deployment

1. Create a Docker Compose resource from this repository and the `main` branch.
2. Set the Compose file to `docker-compose.yml`.
3. Add the variables from `.env.example` in Coolify. Set a strong unique `DB_PASSWORD`.
4. For the first deployment, use `CUSTOM_TAG=latest`. After a successful build, pin production to `sha-<commit>` and update it deliberately for each release.
5. Configure Coolify's domain and HTTPS for the `frontend` service on internal port `8080`.
6. Do not expose MariaDB, Redis, backend, or websocket ports publicly. Reuse Coolify's existing reverse proxy; do not deploy another Traefik.
7. Deploy only after the image build succeeds and the GHCR package is readable by the VPS.

## First site creation

The Compose stack intentionally does not create a site automatically. After the database and application services are healthy, create the site once from the backend container, using the exact intended hostname and secure passwords.

Example command shape:

```bash
bench new-site <your-site-hostname> \
  --mariadb-root-password '<DB_PASSWORD>' \
  --admin-password '<ADMIN_PASSWORD>' \
  --install-app erpnext \
  --install-app crm
```

Do not run this again on an existing site. For an existing site, back up first and use the appropriate migration procedure.

## Operations

- All Frappe application services use the same custom image.
- Compose does not force `linux/amd64`; the VPS uses its native ARM64 architecture.
- MariaDB, Frappe sites/files, and Redis queue data use persistent named volumes.
- `pull_policy: always` makes Compose pull the selected GHCR tag. Prefer immutable commit tags for production.
- Back up the database and the complete `sites` volume off-host before upgrades.
- A new image does not automatically mean an existing site has been migrated. Plan and back up before running `bench migrate`.
- Verify the actual running image digest after every deployment.

## Security

This repository is public. Never commit passwords, API keys, SSH keys, database dumps, site files, or private configuration.
