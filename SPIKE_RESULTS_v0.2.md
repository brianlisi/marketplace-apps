# ModelMover v0.2 — Open WebUI Integration Spike Results

**Date:** 2026-04-25
**Branch:** `modelmover-v0.2-webui` (off `modelmover-v0.1-spike-fixes`)
**Owner:** MobileRider Networks (Brian Lisi)
**Scope doc:** [Open WebUI Integration — Requirements & Scope](https://www.notion.so/34d89d5cc56a8175b5f8faa9bafbbeb6)

---

## 1. Outcome summary

| Test | Result |
| :--- | :--- |
| **v0.2 bundled deploy validates** (Open WebUI + Nginx + Let's Encrypt) | ✓ Mistral-7B responding over HTTPS chat URL |
| **v0.2 unbundled = v0.1 behavior** (`bundle_open_webui=false`) | ✓ All 7 parity checks pass — no regression |
| **v1 idempotency gate** (rerun playbook on a green box, expect 0 changes) | ✗ 3 tasks reported `changed: true` on rerun — punch list in §5 |

The bundled-mode user-facing acceptance criterion from the kickoff prompt — *"a non-technical person can hit a public HTTPS URL, log into Open WebUI, type a prompt, and see Mistral-7B respond — no curl, no API key, no code"* — is met.

---

## 2. Deploy commands used

### Bundled (validation instance, `172.234.231.109`)

```bash
# Provision
linode-cli linodes create \
  --type g2-gpu-rtx4000a1-s \
  --region us-sea \
  --image linode/ubuntu24.04 \
  --root_pass "$(openssl rand -base64 32)" \
  --authorized_keys "<modelmover-spike-key public key>" \
  --label modelmover-v0.2-webui-${TIMESTAMP} \
  --tags modelmover,v0.2-webui,spike --booted true --json

# Deploy (after rsync of apps/modelmover/ + apps/linode_helpers/ to /root/)
WEBUI_PW=$(openssl rand -base64 24 | tr -d '/+=' | head -c 32)
ansible-playbook -i hosts.yml site.yml \
  -e mode=production \
  -e huggingface_model_id=mistralai/Mistral-7B-Instruct-v0.3 \
  -e bundle_open_webui=true \
  -e open_webui_admin_email=brianlisi@gmail.com \
  -e open_webui_admin_password=$WEBUI_PW \
  -e default_dns=172-234-231-109.ip.linodeusercontent.com \
  -e soa_email_address=brianlisi@gmail.com
```

### Unbundled / regression (instance `172.238.49.146`)

```bash
# Provision: same shape, label modelmover-v0.2-regression-<TS>

# Deploy — note: no default_dns / soa_email_address / WebUI vars needed
ansible-playbook -i hosts.yml site.yml \
  -e mode=production \
  -e huggingface_model_id=mistralai/Mistral-7B-Instruct-v0.3 \
  -e bundle_open_webui=false
```

### Both deploys required a manual reboot mid-run

The `Reboot if driver newly installed` handler fails under `connection: local` ("Running ansible.builtin.reboot with local connection would reboot the control node"). Workaround for the spike: SSH in, `reboot`, wait for box back, re-run the same `site.yml` invocation. Driver-install task is `changed=false` on rerun so the handler doesn't re-fire.

This is **Part 2** in the post-spike work — see §5.

---

## 3. Manual UDFs required for non-Marketplace deploys

The Akamai Marketplace pipeline injects several UDFs into `group_vars/linode/vars` automatically at deploy time. Direct `ansible-playbook` invocations (the spike, support reruns, dev workflows) must pass them explicitly via `-e`. v0.2 surfaced two:

| UDF | Why it's needed | What the Marketplace pipeline does |
| :--- | :--- | :--- |
| `default_dns` | Sets `_domain` (used by Nginx vhost path, `server_name`, and Certbot `-d` flag). Consumed by the `hostname` linode_helper. | Auto-set from the instance's reverse DNS (e.g. `172-234-231-109.ip.linodeusercontent.com`). |
| `soa_email_address` | `certbot -m <email>` flag — required for the Let's Encrypt account registration. | Pulled from a customer-supplied UDF in the deploy form. |
| `open_webui_admin_email` | Email for the bootstrap WebUI admin account. New in v0.2. | Should be wired to the same form field as `soa_email_address` for v1 (one UDF, two uses — see §6). |

For non-Marketplace deploys, also generate `open_webui_admin_password` locally and pass via `-e` (the v0.2 spike skipped `provision.yml` entirely; see §4 entry on the sudouser failure).

---

## 4. Failures and fixes (chronological)

### 4.1 `provision.yml` failed — `'username' is undefined`

`provision.yml` calls the `sudouser` linode_helper which expects a `username` UDF. The Marketplace pipeline supplies it; direct deploys don't. Rather than add another manual UDF, we skipped `provision.yml` for the spike and ran `site.yml` only — matching the kickoff prompt's documented Step 4 exactly. WebUI admin password generated locally with `openssl rand -base64 24 | tr -d '/+=' | head -c 32` and passed via `-e open_webui_admin_password=…`.

### 4.2 Driver-install reboot handler failed — Part 1 / Part 2 split

`ansible.builtin.reboot` refuses to reboot the control node under `connection: local`. Driver was installed but kernel module wasn't bound (`modprobe nvidia` → "No such device"). Latent bug from v0.1.

**Part 1 (immediate, applied):** SSH in, `reboot`, wait for box, re-run `site.yml`. Driver-install is idempotent on rerun so the handler doesn't fire.

**Part 2 (pending decision):** For Marketplace v1, customers click Deploy and walk away — they cannot manually re-run. Three candidate fixes:

- **(a) Detect-and-skip:** check whether the Linode GPU image's bundled `nvidia-driver-570-server` alone is sufficient to serve vLLM. If yes, skip our explicit `nvidia-driver-550-server` install entirely. **Cleanest path** — avoids the reboot loop.
- **(b) Hard-pin to the image driver:** drop our 550 install, expect 570 to be present.
- **(c) systemd-oneshot reboot survival:** detach the reboot via `shell` + `async`, write a one-shot service that resumes the playbook after boot. Highest engineering cost.

Decision deferred until we test option (a) on a fresh box. Both spike instances still up at the time of writing — the experiment can run against either.

### 4.3 WebUI admin signup returned 403

Initial v0.2 compose template included three defensive env vars on the `open-webui` service:

```yaml
- WEBUI_AUTH=true
- ENABLE_SIGNUP=false
- DEFAULT_USER_ROLE=admin
```

`ENABLE_SIGNUP=false` blocked `/api/v1/auths/signup` immediately, and the bootstrap signup POST returned HTTP 403. Reading `apps/linode-marketplace-gpt-oss/roles/gpt-oss/templates/docker-compose.yml.j2` showed the canonical Akamai pattern uses **none** of those three env vars and relies on Open WebUI's default behavior:

- `ENABLE_SIGNUP` defaults `true` → `/api/v1/auths/signup` is open
- The first registered user is auto-promoted to admin
- Subsequent signups land as pending; admin must approve via UI

**Fix (applied):** removed all three env vars to mirror gpt-oss exactly. **Two notes worth flagging**:

- **`DEFAULT_USER_ROLE=admin` was actively dangerous.** It would have made *every* future signup an admin, not just the bootstrap. The default user role should never be `admin` on a production deploy.
- **Two-phase signup flip is still the right v1 pattern.** With our current setup, `ENABLE_SIGNUP=true` stays after bootstrap, so the public WebUI URL accepts new signups (they land as pending — not admin — but it's still extra surface). For v1 production deploys, the cleaner pattern is: deploy with signup enabled → POST bootstrap signup → flip env to `ENABLE_SIGNUP=false` → restart container. Captured as a v1 design item; not blocking v0.2.

### 4.4 Certbot failed — `'soa_email_address' is undefined`

Same class as 4.1: `linode_helpers/roles/certbot_ssl/tasks/nginx-certbot.yml` expects `soa_email_address` for the `certbot -m` flag, normally injected by the Marketplace pipeline. Fix: pass `-e soa_email_address=brianlisi@gmail.com`. Certificate issued cleanly on the next run; `/etc/letsencrypt/live/172-234-231-109.ip.linodeusercontent.com/` populated, no rate-limit cost.

### 4.5 Idempotent rerun: signup task re-fired and got 403 again

After Certbot landed cleanly, the rerun also tried to signup again. The `open_webui_data` named volume had persisted across the Docker daemon restart (Bug 1, §5), so the SQLite DB still had the bootstrap admin user. Open WebUI returns **403** on `/api/v1/auths/signup` once any user exists in the DB — which our `failed_when` only tolerated `200`/`400`, not `403`.

**Fix (applied — Fix A):** rather than just adding `403` to `failed_when`, gate the entire wait/signup/credentials-write block on whether `/root/modelmover-credentials.txt` already exists:

```yaml
- name: Check whether bootstrap admin credentials already exist
  ansible.builtin.stat:
    path: /root/modelmover-credentials.txt
  register: modelmover_creds_stat

# wait + signup + write tasks all gated:
  when: not modelmover_creds_stat.stat.exists
```

Truly idempotent: first run creates the admin and writes the creds file; all subsequent runs skip those three tasks entirely.

### 4.6 vLLM health probe hung in bundled mode

The bundled deploy reached "Wait for vLLM /v1/models to respond" on the rerun and hung. Root cause: the wait task probes `http://localhost:8000/v1/models` from the **host**, but in bundled mode vLLM uses `expose: 8000` (docker-network-only, no host port mapping) — the host has nothing listening on `:8000`. WebUI → vLLM via `http://vllm:8000/v1` was working the whole time (Mistral was actually responding through Nginx → WebUI), but the ansible task can't see that.

Captured as **Fix D** for the cleanup batch — same theme as Fix B.

### 4.7 Idempotency gate: 3 tasks `changed: true` on regression rerun

After the unbundled deploy went green (`ok=26 changed=10 failed=0`), we re-ran the same playbook against the same instance to test the v1 productization gate. Expected outcome: `ok=26 changed=0`. Actual outcome: `ok=26 changed=3`.

Each of the three is a documented bug, see §5.

---

## 5. v1 cleanup batch (punch list)

Per Brian's directive: every non-idempotent task is recurring support load for v1. The bugs surfaced in the rerun + the latent issues from §4 cluster into a single cleanup batch. Theme: *tasks not updated for bundled mode + idempotent rerun.*

### Fix B — `Restart Docker daemon to pick up NVIDIA runtime` always fires

**File:** `roles/modelmover/tasks/containers.yml`
**Why it's wrong:** `state: restarted` fires unconditionally; on rerun this kills running containers, wasting time + (if the container was serving traffic) interrupting users.
**One-line fix:** add `when: ctk_configure.changed` to the restart task.

### Fix D — vLLM health probe doesn't work in bundled mode

**File:** `roles/modelmover/tasks/modelmover.yml`
**Why it's wrong:** `Wait for vLLM /v1/models to respond` and `Sample chat completion to verify the model actually responds` both probe `http://localhost:8000/...` from the host. In bundled mode vLLM is docker-network-only (`expose: 8000`); host-localhost has nothing listening.
**Fix:** rewrite both tasks to use `docker exec vllm curl http://localhost:8000/...` so they work in both modes. Single code path, no Jinja conditionals.

### Fix E — Deploy summary not idempotent

**File:** `roles/modelmover/tasks/modelmover.yml`
**Why it's wrong:** the summary file embeds `ansible_date_time.iso8601`, so the rendered file content differs on every rerun → `ansible.builtin.copy` reports `changed`.
**Fix:** gate on `when: not <stat>.stat.exists` against `/root/modelmover-deploy.txt`, mirroring the Fix A pattern on the signup task. Render once, never overwrite.

### Cascade: `Pull all images and bring up containers` reports changed

This was the third `changed` task on the rerun and is purely a downstream effect of Fix B (Docker just restarted, so containers were not running, so docker_compose_v2 brings them back up). Fixing Fix B self-resolves this.

### Part 2 — driver-handler decision (still open)

Per §4.2 — needs the option-(a) experiment on a fresh box before deciding. Recommendation: option (a) detect-and-skip if 570-only is sufficient.

---

## 6. v1 design implications

Surfaced during the spike, applicable to the v0.2 → v1 productization work.

### 6.1 Idempotency gate: every non-idempotent task = support ticket

v1 customers (and our support workflows) will rerun playbooks routinely — to apply config changes, recover from partial failures, bump model versions, rotate credentials. **Every task that reports `changed: true` when it shouldn't is recurring support load.** The v0.2 punch list (Fixes B, D, E) is the starting point. Recommend: ship v1 with a CI test pattern of "deploy → rerun → assert `changed=0`."

### 6.2 `DEFAULT_USER_ROLE=admin` security warning

The early v0.2 compose template included `DEFAULT_USER_ROLE=admin` as a defensive default. That setting is the opposite of defensive — it would have promoted *every* future signup to admin, not just the bootstrap. The Akamai gpt-oss reference does not set it. Open WebUI's default (first user → admin, subsequent → pending) is the correct behavior. **Rule for v1 (and any future security review): never set `DEFAULT_USER_ROLE=admin` on a deploy that exposes a public signup form.**

### 6.3 Two-phase signup flip pattern for production

v0.2 follows the gpt-oss pattern: `ENABLE_SIGNUP=true` stays after bootstrap, relying on "subsequent signups land as pending." Anyone hitting the public WebUI URL can register and end up pending in the admin queue — a small DoS / nuisance vector. For v1, implement the two-phase flip:

1. Deploy compose with `ENABLE_SIGNUP=true` (no env var, default behavior).
2. Bootstrap admin via `/api/v1/auths/signup`.
3. Re-render compose with `ENABLE_SIGNUP=false`.
4. `docker compose up -d` → recreate WebUI container with locked-down env.

Adds ~15 lines of ansible, requires the `open_webui_data` volume to persist across the recreate (which it does — same as our current rerun behavior). Worth doing before any first paid customer pilot.

### 6.4 vLLM health probe must work in both modes

The same probe needs to work whether vLLM is on `0.0.0.0:8000` (unbundled, public) or `expose: 8000` (bundled, docker-network-only). `docker exec vllm curl http://localhost:8000/...` is the single-code-path solution. Captured as Fix D — but worth calling out separately as a v1 design rule: **infrastructure-internal probes should not depend on the bundled/unbundled mode toggle.**

### 6.5 One UDF, two uses: `soa_email_address` ↔ `open_webui_admin_email`

For v1 Marketplace deploy, the customer's `admin_email` field on the deploy form should populate **both** `soa_email_address` (Let's Encrypt registration) and `open_webui_admin_email` (WebUI bootstrap admin). One field, one source of truth, two downstream consumers. v0.2 keeps them as separate vars to avoid coupling; v1 should wire them together at the form layer.

---

## 7. Cost + time totals

| Metric | Value |
| :--- | :--- |
| Instances provisioned | 2 (`g2-gpu-rtx4000a1-s` × 2, `us-sea`) |
| Plan rate | $0.52/hr × 2 = $1.04/hr combined |
| Wall-clock active time | ~2 hours (start ~18:21Z → SPIKE_RESULTS draft ~20:18Z) |
| Cost burned so far | ~$2.10 |
| Budget cap | $5 |
| Headroom remaining | ~$2.90 (sufficient for option-(a) driver experiment + teardown) |

Both instances still running at time of writing — kept alive briefly for the option-(a) driver experiment described in §4.2 / §5 / §6.4. Teardown immediately after.

---

## 8. Screenshots

Captured by Brian during validation; archived locally for the Notion writeup:

- **Login screen** of `https://172-234-231-109.ip.linodeusercontent.com/` showing valid Let's Encrypt HTTPS cert
- **Chat exchange** — "Hello, are you working?" prompt + Mistral-7B-Instruct-v0.3 response, served entirely through the bundled stack (Nginx → Open WebUI → vLLM → GPU)

---

## 9. Branch state and what's NOT yet pushed

- **Branch:** `modelmover-v0.2-webui` (local checkout: `~/marketplace-apps-fork`, remote `brianlisi/marketplace-apps`)
- **Branched from:** `modelmover-v0.1-spike-fixes` (commit `20a3d87c`)
- **Status as of this doc:** changes squashed into clean commits; **NOT YET PUSHED to GitHub.** Brian to review the squashed log before authorizing push.
- **Sacred constraint:** `modelmover-v0.1-spike-fixes` was not touched during this session.

### Files changed (12 modified, 4 new)

```
apps/modelmover/README.md                                          (modified)
apps/modelmover/provision.yml                                      (modified)
apps/modelmover/roles/common/tasks/main.yml                        (modified)
apps/modelmover/roles/modelmover/defaults/main.yml                 (modified)
apps/modelmover/roles/modelmover/handlers/main.yml                 (modified)
apps/modelmover/roles/modelmover/tasks/containers.yml              (modified)
apps/modelmover/roles/modelmover/tasks/main.yml                    (modified)
apps/modelmover/roles/modelmover/tasks/modelmover.yml              (modified)
apps/modelmover/roles/modelmover/templates/docker-compose.yml.j2   (modified)
apps/modelmover/roles/modelmover/tasks/nginx.yml                   (new)
apps/modelmover/roles/modelmover/tasks/open_webui_setup.yml        (new)
apps/modelmover/roles/modelmover/templates/nginx.conf.j2           (new)
SPIKE_RESULTS_v0.2.md                                              (new — this file)
```

### Pending work (NOT in this branch)

- Cleanup batch (Fixes B, D, E + Part 2 driver-handler decision) — separate branch off `modelmover-v0.2-webui` after PR review
- Idempotency CI test pattern — v1 work
- Two-phase signup flip — v1 work
- `soa_email_address` ↔ `open_webui_admin_email` form-level wiring — v1 work
