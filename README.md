# cofiswarm-mode-flat

HTTP mode plugin that runs Cofiswarm’s **flat** orchestration: broadcast one prompt to every reachable agent in parallel and return their replies with no reducer.

**Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/).** Author: Bret Kuhne, Coficube LLC.

## What it does

This repo is a thin Go service around [`cofiswarm-mode-sdk`](https://github.com/keepdevops/cofiswarm-mode-sdk). The binary loads a mode YAML, starts the SDK HTTP server as `mode-flat`, and optionally announces presence on the observer bus.

**Flat mode (non-streaming):** for each agent in the swarm roster (optionally filtered by `mode_config.agents`), call inference in parallel with the same user prompt. The response envelope is:

```json
{
  "mode": "flat",
  "agents": { "<name>": "<reply or [unavailable: ...]>" },
  "final": null,
  "meta": { "infer": true, "participants": ["..."], "dispatch_url": "..." }
}
```

If the roster file is missing or no supported agents are reachable, the SDK returns a **stub** envelope (`meta.stub: true`) instead of failing the HTTP call.

**HTTP endpoints** (from the mode SDK handler mounted by this binary):

| Method | Path | Behavior |
|--------|------|----------|
| `GET` | `/healthz` | `200` with body `ok` |
| `GET` | `/v1/info` | JSON: `mode`, `dispatch_url`, `slot_manager_url` |
| `POST` | `/v1/execute` | JSON body `{"prompt":"...","mode_config":{...}}` → envelope above |
| `POST` | `/v1/execute/stream` | SSE stream of tokens (`event: token`, `agent_done`, `done`, …) |

`POST` is required for the execute routes; other methods return `405`. An empty or missing `prompt` returns `400` with `{"error":"empty prompt"}`.

**Optional observer presence** (default off):

- `COFISWARM_NATS_URL` — connect to NATS and serve `swarm.observer.mode.flat.info` / `.health`
- `COFISWARM_BRIDGE_URL` — broker-free presence via the zmq bridge (`cofiswarm-observer-sdk` buspresence)

Graceful shutdown on `SIGINT`/`SIGTERM` flips presence offline, then drains HTTP (5s timeout).

Legacy reference implementation: `legacy/cpp/flat.cpp` (parallel broadcast; quality-pass / variant-policy behavior there is **not** reimplemented in this Go binary).

## How it fits in Cofiswarm

Cofiswarm Go repos are self-supporting modules of a larger Go application. `cofiswarm-mode-flat` is the flat-mode plugin process that `cofiswarm-dispatch` (and related stack pieces) call over HTTP. Config must point at dispatch and slot-manager URLs so the mode can sit in that stack; agent inference uses the shared swarm roster (`swarm-config.json`) and optional RAG blocks forwarded in `mode_config.rag`.

## Requirements

- Go **1.25** or newer (`go.mod`)
- Network access to fetch Go modules on first build
- A mode YAML with `dispatch_url` and `slot_manager_url` (required; the process exits if either is missing)
- For real (non-stub) inference: a swarm roster JSON and healthy agent backends (`llama` / `mlx` / `vllm`) on the configured infer host

## Install / build

```bash
make build
# equivalent:
go build -o bin/cofiswarm-mode-flat ./cmd/cofiswarm-mode-flat
```

Binary: `bin/cofiswarm-mode-flat`.

Tests:

```bash
make test          # layout + config-gate scripts after build
go test ./...      # unit tests (bus routes)
```

A multi-stage `Dockerfile` builds the same binary (`EXPOSE 8021`); it is not required for local use.

## Usage

Flags:

```text
-config string   mode yaml path
-listen string   listen address override
```

Config path resolution order: `-config` → `COFISWARM_MODE_CONFIG` → `$XDG_CONFIG_HOME/cofiswarm/mode-flat/mode-flat.yaml` (else `~/.config/cofiswarm/mode-flat/mode-flat.yaml`).

Run with the checked-in standalone config (listens on `:8021` unless overridden):

```bash
./bin/cofiswarm-mode-flat -config test/standalone/config/cofiswarm/mode-flat/mode-flat.yaml
```

Override the listen address:

```bash
./bin/cofiswarm-mode-flat \
  -config test/standalone/config/cofiswarm/mode-flat/mode-flat.yaml \
  -listen :18021
```

Or via env:

```bash
COFISWARM_MODE_CONFIG=test/standalone/config/cofiswarm/mode-flat/mode-flat.yaml \
  ./bin/cofiswarm-mode-flat -listen :18023
```

Verified against a running process:

```bash
curl -sS http://127.0.0.1:8021/healthz
# ok

curl -sS http://127.0.0.1:8021/v1/info
# {"dispatch_url":"http://127.0.0.1:8010","mode":"mode-flat","slot_manager_url":"http://127.0.0.1:8013"}

curl -sS -X POST http://127.0.0.1:8021/v1/execute \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"hello from mode-flat"}'
# stub envelope when no swarm-config.json is present, e.g.
# {"mode":"mode-flat","agents":{"architect":"hello from mode-flat"},"final":"hello from mode-flat","meta":{"dispatch_url":"...","infer_error":"...","stub":true}}
```

## Configuration

Example YAML (`configs/mode-flat.yaml.example` and the standalone test copy):

```yaml
mode: mode-flat
listen: ":8021"
dispatch_url: http://127.0.0.1:8010
slot_manager_url: http://127.0.0.1:8013
kvpool_url: http://127.0.0.1:8014
agent_registry_url: http://127.0.0.1:8012
```

| Field / env | Role |
|-------------|------|
| `listen` / `-listen` | HTTP bind address (YAML default in examples: `:8021`; SDK fallback if empty: `:8020`) |
| `dispatch_url` / `COFISWARM_DISPATCH_URL` | Required; surfaced in `/v1/info` and execute `meta` |
| `slot_manager_url` / `COFISWARM_SLOT_MANAGER_URL` | Required; `/v1/execute` probes `…/healthz` (best-effort, non-fatal) |
| `kvpool_url` / `COFISWARM_KVPOOL_URL` | Optional neighbor URL |
| `agent_registry_url` / `COFISWARM_AGENT_REGISTRY_URL` | Optional neighbor URL |
| `swarm_config_path` / `COFISWARM_SWARM_CONFIG` | Agent roster JSON; default `~/.config/cofiswarm/config/swarm-config.json` |
| `infer_host` / `COFISWARM_AGENT_HOST` | Host for agent inference (default `127.0.0.1`) |
| `default_max_tokens` | Default max tokens (SDK default used when unset/≤0: `256`; overridable per request via `mode_config.max_tokens`) |
| `COFISWARM_NATS_URL` | Optional NATS URL for bus presence |
| `COFISWARM_BRIDGE_URL` | Optional zmq-bridge base URL for carrier presence |

Env overrides for the YAML neighbor/infer fields are applied by the mode SDK and logged when set.

## Status / limitations

- **Thin wrapper:** almost all mode logic lives in `cofiswarm-mode-sdk` v1.3.0; this repo wires config, listen address, and optional presence.
- **Stub without roster/backends:** with only the standalone YAML (no `swarm-config.json` / agents), `/v1/execute` returns a stub envelope; `/v1/execute/stream` emits an SSE `error` event.
- **Streaming ≠ full flat broadcast:** the SDK’s `StreamFlat` path streams the **first** healthy agent and then finishes; parallel multi-agent broadcast is the non-streaming `/v1/execute` path.
- **Legacy parity gap:** C++ `legacy/cpp/flat.cpp` supports quality-pass targeting and `variant_policy`; the Go path does not.
- **Tests are shallow:** `make test` checks standalone layout dirs and that the sample YAML contains `dispatch_url` / `slot_manager_url`; `go test ./...` covers NATS route reply shapes only—no live multi-agent integration test in this repo.
- **Dockerfile** is present for container builds; local docs above use the host binary.

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Bret Kuhne, Coficube LLC.
