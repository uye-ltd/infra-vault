# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

Dockerized HashiCorp Vault for the UYE project. Single-node, Raft storage, behind a reverse proxy. CI builds and cosign-signs the vault-unseal image; the infra-runner deployer applies it automatically (GitOps — no deploy job in CI).

## Architecture 

```
vault/config/vault.hcl               Vault server config (Raft storage, TCP listener)
vault/policies/*.hcl                 ACL policy files — applied on every deploy
docker/docker-compose.yml            vault + vault-unseal services
docker/vault-unseal/                 Alpine container that polls health and auto-unseals
.infra-runner.plugin                 Plugin descriptor for infra-runner's deployer (image, cert identity, compose coords, hooks)
docker-compose.infra-runner.yml      Compose overlay — mounts workspace + plugin descriptor into infra-runner's deployer container
scripts/bootstrap.sh                 One-time server setup: clone, build, start (run via curl | bash)
scripts/init-vault.sh                One-time init: enables KV v2, AppRole, audit, applies policies
scripts/apply-policies.sh            Idempotent policy sync — called by infra-runner deployer as a post-deploy hook every cycle
scripts/new-app-role.sh              Creates an AppRole + policy file for a new app
.github/workflows/ci.yml             Push to main + PRs: validate policies (GitHub-hosted), then build/push/sign vault-unseal (GitHub-hosted, gated on validate)
```

### Key design decisions

- **Raft storage** — integrated backend, no Consul dependency
- **TLS disabled on listener** — port bound to `127.0.0.1`; TLS terminated by the reverse proxy
- **Auto-unseal via companion container** — `vault-unseal` polls `/v1/sys/health` every 15s and calls `/v1/sys/unseal` when sealed; key sourced from `VAULT_UNSEAL_KEY` env var
- **AppRole auth** — one role per app; `role_id` is static config, `secret_id` is the runtime credential
- **`vault-net` Docker network** — external named network that app compose files join to reach `http://vault:8200` without host port exposure
- **GitOps deployment via [infra-runner](https://github.com/uye-ltd/infra-runner) plugin system** — no deploy job in CI; `.infra-runner.plugin` registers this repo as a plugin; the deployer polls GHCR every 60s, verifies the cosign signature, restarts `vault-unseal`, and runs `scripts/apply-policies.sh` as a post-deploy hook every cycle. `docker-compose.infra-runner.yml` is a Compose overlay that mounts this repo and the plugin descriptor into the deployer container — activate by appending it to `COMPOSE_FILE` in infra-runner's `.env`
- **GHCR for vault-unseal image** — built in CI on a GitHub-hosted runner with docker buildx (single-manifest image, no provenance/SBOM attestations). Cosign-signed by digest with keyless OIDC; infra-runner deployer verifies before deploying; local bootstrap uses `build:` for first run. All GitHub Actions `uses:` references are SHA-pinned. Vault CLI is installed via APT in the validate job.

### Adding a new app to Vault

```bash
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=<ops-token>
./scripts/new-app-role.sh my-app            # read-only
./scripts/new-app-role.sh my-app --readwrite
```

This creates `vault/policies/my-app.hcl` and prints `VAULT_ROLE_ID` / `VAULT_SECRET_ID`.

App compose files connect to Vault by joining the external network:

```yaml
networks:
  vault-net:
    external: true
```

Then reach Vault at `http://vault:8200`.

## Common Commands

```bash
make up              # start vault + vault-unseal
make down            # stop services
make build           # rebuild images (use after editing vault-unseal/)
make logs            # tail vault logs
make status          # vault status on localhost:8200
make init            # first-time initialization (run once)
make apply-policies  # sync all vault/policies/*.hcl
```

## First-time setup and operational procedures

See `README.md` for full step-by-step instructions covering: server setup, secret management, connecting apps, AppRole rotation, token management, and troubleshooting.

## GitHub Actions Secrets Required

**None required for deployment.** Deployment is handled entirely by the infra-runner deployer on the server — no SSH keys, WireGuard config, or `VAULT_TOKEN` are stored in GitHub Secrets.

The `VAULT_TOKEN` (ops policy token from `make init`) is stored in infra-runner's `.env` on the server. See [infra-runner](https://github.com/uye-ltd/infra-runner)'s vault integration setup.
