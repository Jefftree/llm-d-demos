<!-- SPDX-License-Identifier: Apache-2.0 -->
# AX (Agent Executor) Integration — Path A Prototype

Runs `session-router` against [AX (`google/ax`)](https://github.com/google/ax) instead of calling `kubectl ate` directly for per-session actor lifecycle:

- **Lifecycle (`CONTROLLER=ax`)**: `session-router` creates an `ax.io/v1alpha1` `Task` referencing `spec.profile.ateTemplate` (`hermes-ax`) and `spec.gateway` (`llmd-egress`), resumes it on first creation so `ax-runner` receives the pushed Task spec and starts Hermes, and calls `ax suspend task` on idle timeout.
- **Port split (`ACTOR_PORT=8080`)**: `ax-runner` owns port `80` inside the sandbox (`/readyz` wakeup probe + task push). Hermes runs on port `8080` as UID/GID `1000` with `HOME=/workspace` and `HERMES_HOME=/workspace/.hermes` (since `ax-runner` drops privileges to `1000:1000` and chowns `/workspace`, not `/data`).
- **Routing (`ROUTER_CONNECT_URL`)**: Because `ACTOR_PORT != 80`, `session-router` forwards `POST /v1/chat/completions` through `atenet-router`'s mTLS HTTP `CONNECT` listener on port `8444` using `CONNECT <actor>:8080 HTTP/1.1` with header `ate-target-actor: <atespace>/<actor>`.

## Prerequisites

1. A cluster with Agent Substrate (`v1.0.0+`), AX (`ax-server`), and `llm-d` installed.
2. The `session-router` image built with the `ax` CLI at `/usr/local/bin/ax` (see `session-router/Dockerfile` `AX_BINARY_URL` / copy step).
3. The digest-pinned `ax-runner-volume` image matching your `ax-server` (`AX_RUNNER_VOLUME_IMAGE`).
4. `session-router`'s SPIFFE ID (`spiffe://cluster.local/ns/${NAMESPACE}/sa/session-router`) on `atenet-router`'s `--ingress-allowed-spiffe-ids` allowlist.

## Deploy

Export the required variables:

```bash
export NAMESPACE=llm-d-agent-substrate
export GUIDE_NAME=agent-substrate
export INTERACTIVE_ATESPACE=agent-hermes-interactive
export LLMD_HOST=agent-substrate-epp.llm-d-agent-substrate.svc.cluster.local
export LLMD_BASE_URL="http://${LLMD_HOST}:80/v1"
export MODEL_NAME=Qwen/Qwen3-32B
export HERMES_IMAGE="ghcr.io/.../hermes@sha256:..."
export HERMES_API_KEY="$(kubectl -n "${NAMESPACE}" get secret hermes-api-key -o jsonpath='{.data.HERMES_API_KEY}' | base64 -d)"
export AX_RUNNER_VOLUME_IMAGE="ghcr.io/google/ax/ax-runner-volume@sha256:..."
export AX_SERVER_URL="ax-server.ax-system.svc.cluster.local:8080"
export ATENET_ADDR="atenet-router.ate-system.svc:443"
export SESSION_ROUTER_IMAGE="ghcr.io/.../session-router:ax"
```

1. Create the atespace (if not already present) and the AX-compatible Hermes `ActorTemplate`:

```bash
kubectl ate create atespace "${INTERACTIVE_ATESPACE}" || true
envsubst < deploy/ax/hermes-ax-template.yaml.tmpl | kubectl ate create actor-template -f -
```

2. Create the AX `Gateway` (use `ax apply -f -` if running AX `7fc39f7` on Substrate `v1.0.0`):

```bash
envsubst < deploy/ax/gateway.yaml.tmpl | ax --server "${AX_SERVER_URL}" create -f -
```

3. Deploy `session-router`:

```bash
envsubst < deploy/ax/session-router-ax.yaml | kubectl apply -f -
```

   If running AX `7fc39f7` (Substrate `v1.0.0`), set `AX_APPLY_CMD=apply` in `session-router-ax.yaml`.

## Environment Variables (AX mode)

| Variable | Default | Description |
| --- | --- | --- |
| `CONTROLLER` | `substrate` | Set to `ax` to manage sessions via the `ax` CLI |
| `AX_SERVER_URL` | `""` | `ax-server` gRPC address passed as `--server` |
| `AX_GATEWAY_NAME` | `llmd-egress` | `ax.io/v1alpha1` `Gateway` bound to every created Task |
| `AX_BIN` | `ax` | Path or name of the `ax` binary |
| `AX_APPLY_CMD` | `create` | Subcommand for submitting Task YAML (`create` or `apply`) |
| `AX_TASK_COMMANDS` | `""` | Optional JSON string array overriding `spec.commands` |
| `ACTOR_PORT` | `80` | Target HTTP port inside the actor (`!= 80` enables `CONNECT`) |
| `ROUTER_CONNECT_URL` | derived `:8444` | `atenet-router` `CONNECT` proxy URL (e.g. `https://atenet-router.ate-system.svc:8444`) |
