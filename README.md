# Orca server in an OpenShell sandbox

Runs `orca serve` (Orca's headless runtime server) inside an OpenShell sandbox,
with the desktop app connecting as a paired client through a local port
forward. Agents run inside the sandbox under OpenShell's kernel-enforced
filesystem and network policy.

## Files

- `Dockerfile` — Debian 13 + git + Node/Codex + Antigravity CLI + the checksum-pinned
  [`orca-server-linux-x64`][bundle] release bundle. The bundle ships its own
  Node (glibc-only deps, no GUI stack), so no Electron libraries are needed.
- `build.sh` — builds the base image, applies `openshell-build-image` on top,
  optionally pushes to a registry.
- `server.sh` — sandbox lifecycle: `up`, `link`, `stop`, `start`, `destroy`.
- `policy.yaml` — base sandbox policy adding the bundled Orca node to the
  `api.openai.com` and `github.com` network rules (see the Codex gotcha below).
  Applied automatically when a sandbox is created; override with
  `ORCA_SERVER_POLICY=path/to/policy.yaml`.

[bundle]: https://github.com/stablyai/orca/releases/latest

## Usage

### OpenShell Gateway setup

The POC requires the OpenShell CLI installed locally and access to an OpenShell Gateway.

You may use an OpeShell Gateway installation on your local machine, on Kubernetes or a corporate or a cloud instance. Setting up locally or in kuberntes is well documented in the [OpenShell docs](https://docs.nvidia.com/openshell/about/installation).

Check the status with:

```bash
openshell status
```

### OpenShell Policy, Profile and Providers

An OpenShell Policy will be driven off a main Policy file, with additional permissions granted in Profile objects. An OpenShell Provider is an object that provides a credential in to this Profile.

This is a highly secure way of supplying API keys (e.g for Codex or Claude) in to an OpenShell sandbox in such a way that they cannot be leaked by an agent. Inside the Sandbox the key is shown as a masked value, and is dynamically replaced as the API is called.

In this POC we have a set of [profiles](./profiles) for Open AI API, Claude API, Gemini API and GitHub API. You can lint and import each one like:

```bash
openshell profile lint -f profiles/openai.yaml

openshell profile import -f profiles/openai.yaml

openshell profile list
```

Building on top of these we [configure Providers](https://docs.nvidia.com/openshell/how-it-works/providers/overview) by adding a credential to replace the env var in each profile. You will generally name the Provider with a prefix containing the owner of the credential.

```bash
OPENAI_API_KEY=<your Open AI key>

openshell provider create --name "$USER-openai" --type openai --credential OPENAI_API_KEY=$OPENAI_API_KEY

openshell provider list
```

### Deploying Orca Server

Once the OpenShell setup is complete, you can start the Orca Server install.

It will use the image `quay.io/aicatalyst/orca-server:latest` built from Dockerfile.

```sh
# Only add in the Providers you have created
ORCA_SERVER_PROVIDERS="$USER-antigravity $USER-github $USER-openai" ./server.sh up
./server.sh link    # print the desktop pairing link (asks the running serve)
```

> Using `./server.sh up` loads the local policy.yaml in to the sandbox. An alternative policy can be loaded by setting 'ORCA_SERVER_POLICY'. 

## Launch Orca Desktop locally

Depending on the OS you run you can find the instructions to launch in the [install docs](https://orca.dev/docs/install).

### Adding the sandbox as a Remote Server

Then in Orca desktop:

New Workspace → Remote Hosts  → Remote Orca Servers → server panel → paste the
access link  → Give the remote server a name (other than `localhost`) → Check the "I reach this address through an SSH tunnel"

Pairing state (E2EE keypair, device tokens) lives under `/sandbox`
and is destroyed with the sandbox; recreating means re-pairing.

### Configure Agents

In Settings → AI Capabilities → Agents choose the remote server in the top right.

You will see it has detected Codex and Antigravity. Set one of them to be the default.

### Configure Antigravity to use `GEMINI_API_KEY`

While the sanbox has a masked verion of the `GEMINI_API_KEY` Antigravity will not use it by default.

In Settings → AI Capabilities  → AI Provider Accounts choose the remote server in the top right.

Under Antigravity choose `Sign In with: Gemini API Key`.
**Do not** paste your key - instead Antigravity will pick up the masked value inside the sandbox.


### Accessing the browser inside the sandbox

When using the browser, access to the internet will use the sandbox's OpenShell certificate authority.

To save this CA from the sanbox to your local system, use:

```bash
openshell sandbox exec -n orca-server --no-tty --   cat /run/openshell-supervisor-ca/material/ca.crt > /tmp/orca-openshell-ca.crt

certutil -d sql:"$HOME/.pki/nssdb" -A -t "C,,"   -n "OpenShell orca-server" -i /tmp/orca-openshell-ca.crt
```

You will need to restart the Orca desktop again to use this.

## Prerequisites and gotchas

- **The gateway must be able to pull the image.** Your gateway runs remote
  Kubernetes, so the image has to be in a reachable registry — a local podman
  tag is invisible to it. A private registry needs pull credentials on the
  cluster; a public repo works (the image itself contains no secrets).
- **Attach your credential providers and network policy.** Pass provider names
  via `ORCA_SERVER_PROVIDERS="my-codex-provider"`. `sandbox create` applies the
  bundled policy at creation; use `ORCA_SERVER_POLICY=path/to/policy.yaml` to
  override it. Existing sandboxes retain their current policy. Allow at least
  `api.openai.com` (Codex) and `github.com` (clones,
  pushes). The serve port itself is reached through the forward, not the
  network policy.
- **The desktop connects via `localhost:6769`** (the `forward service` tunnel;
  `ORCA_SERVER_FORWARD_PORT` to change). The local forward port must differ
  from Orca's default 6768 because the local Orca desktop's own runtime
  listens there — with both on 6768, the pairing link literally points back
  at the desktop's local runtime and adding the server fails with "This link
  points back to this device". Even on 6769 the desktop warns about
  localhost links; enable the SSH-tunnel option in the Add Server dialog
  (the forward is a tunnel, same situation). If pairing is ever refused as a
  public client, add `--allow-public` to `serve_cmd` in `server.sh` — the
  forward relay should make this unnecessary.
- **The forward is supervised because it dies on its own.** `forward service`
  does not renew its gateway token while running, and the OIDC access token
  from the hypershell Keycloak is short-lived (~5 minutes), so an unattended
  forward eventually dies with `invalid token: ExpiredSignature`. `server.sh`
  runs it under a restart loop: each restart re-authenticates with the stored
  refresh token, so the tunnel comes back within ~5 seconds. `stop`/`destroy`
  tear the supervisor down. When the refresh token itself expires (Keycloak
  SSO session limits), re-authenticate once with
  `openshell gateway login` and restart with `./server.sh start`.
- **`TMPDIR=/tmp` is set in the image — do not remove it.** With `TMPDIR`
  unset, SQLite (node:sqlite inside orcad) resolves its temp directory to
  `/var/tmp`, which the sandbox fs policy denies while its usability probe
  still passes. Any SQLite query that spills a sorter or temp file to disk
  (the chat journal's ordered writes do) then fails with `SQLITE_CANTOPEN
  (14)`, surfacing in the desktop as "Orca couldn't save this to the chat's
  history. Your message was not sent." `/tmp` is writable in the sandbox.
- **Install under `/usr/local`, not `/opt`.** OpenShell's default sandbox
  policy denies all access (read/list/exec) to `/opt/**`. With the bundle in
  `/opt`, the canonical `orca serve` command fails to exec and provisioning
  times out with a misleading `DependenciesNotReady: sandbox-runtime
  enforcement dependencies are not ready` error. Exec from `/usr/local/**`
  (and standard system paths) is allowed. The sandbox filesystem is otherwise
  read-only, so the install path must be baked into the image.
- **Agent binaries need per-binary network rules.** Even after exec works, the
  sandbox's network policy gates egress per binary: the bundled orca node
  (`/usr/local/orca-server/runtimes/node-*/bin/node`) was initially denied
  `github.com:443` because the provider policy only allowed git/gh. Denied
  connections generate a policy proposal draft on the gateway; approve it
  (e.g. in the OpenShell TUI draft inbox) to merge the rule. Alternatively
  ship a policy YAML via `ORCA_SERVER_POLICY` (see `server.sh`).
- **"Codex unconfigured" despite OPENAI_API_KEY is the same per-binary rule,
  not a credentials problem.** Orca picks the key up fine: the attached
  OpenAI provider injects `OPENAI_API_KEY` into the sandbox, and orcad's
  identity resolution falls back to API-key auth when `~/.codex/auth.json`
  is absent. But the desktop's *configured* status comes from a probe that
  orcad's own node process sends to `api.openai.com` — and the bundled orca
  node is not in the provider rule's binary list, so the probe is denied and
  Codex shows as unconfigured. Diagnose with
  `grep codex /sandbox/.config/orca/logs/orcad.trace.ndjson` (look for
  `agentModelCatalog.discovery` failing with `ECONNRESET`/`EACCES`). Fix on a
  live sandbox with
  `openshell policy update orca-server --add-endpoint api.openai.com:443:read-write:rest --binary '/usr/local/orca-server/runtimes/node-*/bin/node' --wait`,
  or use the bundled policy when creating a sandbox.
- **Getting the access link with `--detach`:** detached serve output isn't in
  `openshell logs`. `./server.sh link` handles it: it runs
  `orca pair --address localhost` inside the sandbox (the CLI lives at
  `/sandbox/.config/orca/cli/bin/orca`). `--address localhost:6769` matters —
  the default advertises the sandbox's internal IP, which the desktop can't
  reach; it must dial the local forward port through the tunnel.
- **Pin the release.** `ORCA_VERSION` (build arg / env, default `v1.4.273`) and
  the matching `ORCA_SERVER_SHA256` in the Dockerfile move together; take the
  checksum from the release's `orca-server-sha256sums.txt`.
- **openshell-build-image is optional.** `sandbox create --from` accepts the
  plain base image; the tool adds OpenShell-specific image preparation. Audit
  what it baked in with the `--copy-containerfile` output (see `build.sh`).
- **Stopping vs destroying.** `stop` preserves the `/sandbox` workspace and
  pairing; `destroy` deletes it. `--restart-policy always` brings serve back
  if it exits (Orca's serve handles SIGTERM and cleans up descendants).
- **What's not in the image:** no Claude CLI, no python (the Orca bundle's
  computer-use feature needs it — add `python3` if you use that), no FUSE (not
  needed; the server bundle is a plain tarball, not an AppImage).
