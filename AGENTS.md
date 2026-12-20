# AGENTS.md

Flux GitOps config of the self-hosted k3s cluster. Manifest comments and commits are in French; talk to the user in French. The cluster itself (k3s on thinkcentre-1 and thinkcentre-2, NFS) is in `~/nix-cfg`.

## Layout

- `clusters/production/` — entry point: an `ArtifactGenerator` splits the repo into `infrastructure` and `apps` (applied after infrastructure).
- `infrastructure/` — flat files: flux-operator, sealed-secrets, NFS provisioner (StorageClass `nfs`), kube-prometheus-stack, Grafana dashboards, cert-manager, Tailscale operator.
- `apps/base/<app>/` — one directory and one namespace per app (`media` for media-center), with its `kustomization.yaml`.
- `apps/production/kustomization.yaml` — the apps actually deployed + production patches.

## Guidelines

- Copy the closest existing app (grep first): `HTTPRoute` on `traefik-gateway` (`kube-system`) with host `<app>.nathan-fouere.com`, PVCs on `nfs`, memory requests/limits only, label `app.kubernetes.io/name`, pinned image tags (Renovate updates them).
- **Check the docs with the documentation MCP (context7)** before writing a manifest: Flux CRDs, Helm chart values, Gateway API, app images. Match the version pinned in the repo; don't guess. Add a `# cf. <link>` comment for non-obvious settings.
- Secrets: SealedSecrets only (`kubeseal --controller-namespace flux-system --controller-name sealed-secrets-controller`), never a plain value in git. Never decrypt or print them.
- Exposure: every app is private by default (LAN + tailnet, through Traefik exposed by `apps/base/tailscale`). It is public only if its host is also listed in `~/nix-cfg/modules/system/server/cloudflared.nix`.
- `hermes` has an egress NetworkPolicy: a new destination needs a rule there.
- Validate with `kubectl kustomize apps/production > /dev/null`.
- Never commit, push (pushing to `main` deploys), `flux reconcile` or `kubectl apply` unless asked.
