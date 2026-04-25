# Akamai Cloud Compute - ModelMover One-Click App

> *Bring your model. Live in 30 minutes.*

ModelMover is a one-click app for the Akamai Compute Marketplace that deploys **any open-weight Hugging Face LLM** onto a Linode GPU instance and exposes it as a production OpenAI-API-compatible inference endpoint via vLLM. Unlike model-specific apps that hard-code a single model, ModelMover lets the customer choose the model at deploy time — Llama, Mistral, Qwen, DeepSeek, Gemma, Phi, custom fine-tunes, gated commercial weights, anything that runs on vLLM.

The endpoint speaks the standard OpenAI REST API format (`/v1/chat/completions`, `/v1/completions`, `/v1/models`), so customers can repoint existing client code from OpenAI/Anthropic/Bedrock to their self-hosted Akamai endpoint with a single base-URL change — no application rewrite.

As of v0.2, ModelMover also bundles [Open WebUI](https://github.com/open-webui/open-webui) by default — an HTTPS chat interface in front of vLLM so a non-technical stakeholder can hit a URL, log in, and chat with the deployed model without touching curl.

Built and maintained by [MobileRider Networks](https://www.mobilerider.com), an Akamai Qualified Compute Partner.

## Software Included

| Software        | Version       | Description                                       |
| :---            | :---          | :---                                              |
| Docker          | latest stable | Container management runtime                      |
| Docker Compose  | v2 plugin     | Multi-container orchestration                     |
| NVIDIA Drivers  | 550-server    | NVIDIA CUDA-compatible drivers for Linode GPU     |
| NVIDIA Container Toolkit | latest | GPU passthrough for Docker containers           |
| vLLM            | v0.14.0       | High-performance LLM inference server             |
| Open WebUI      | v0.6.10       | Optional bundled chat UI (pinned tag, opt-out)    |
| Nginx           | distro        | Reverse proxy + TLS termination (when bundled)    |
| Certbot         | distro        | Let's Encrypt SSL provisioning (when bundled)     |

**Supported Distributions:**

- Ubuntu 24.04 LTS

## Resource Requirements

ModelMover supports any GPU plan in the Linode catalog. GPU memory is the binding constraint — pick a plan large enough for your model. Open WebUI overhead is ~250MB RAM, negligible CPU.

| Model size        | Recommended Linode plan                  | Notes                                  |
| :---              | :---                                     | :---                                   |
| 7B (Mistral, Qwen)| RTX 4000 Ada (20GB) or RTX A4000 (16GB)  | Default. ~$1/hr.                       |
| 8B (Llama 3)      | RTX 4000 Ada (20GB)                      | Gated — requires Hugging Face token.   |
| 13B–14B           | RTX 6000 (48GB) or 2× RTX 4000 Ada       |                                        |
| 70B               | RTX PRO 6000 Blackwell (96GB)            | Quantization recommended.              |

## User-Defined Fields (UDFs)

When deploying via Cloud Manager, you'll be asked to fill in:

| UDF                            | Required           | Default                                  | Notes                                                                 |
| :---                           | :---               | :---                                     | :---                                                                  |
| `huggingface_model_id`         | Yes                | `mistralai/Mistral-7B-Instruct-v0.3`    | Any HF model ID. Format: `org/name`.                                  |
| `huggingface_token`            | No                 | (empty)                                  | Required for gated models (Llama, etc.). Generate at huggingface.co.  |
| `vllm_max_model_len`           | No                 | `16384`                                  | Max context length. Lower = less GPU memory.                          |
| `vllm_gpu_memory_utilization`  | No                 | `0.90`                                   | Fraction of GPU memory vLLM may use (0.0–1.0).                        |
| `vllm_dtype`                   | No                 | (empty, auto)                            | `float16`, `bfloat16`, `float32`. Leave blank for vLLM auto-detect.   |
| `vllm_quantization`            | No                 | (empty, none)                            | `awq`, `gptq`, `fp8`. Required for some quantized model checkpoints.  |
| `bundle_open_webui`            | No                 | `true`                                   | Bundle Open WebUI as a chat UI behind HTTPS. Set `false` for vLLM-only. |
| `open_webui_admin_email`       | If bundling        | (empty)                                  | Email for the auto-created admin account. Required when bundled.       |
| `open_webui_version`           | No                 | `v0.6.10`                                | Pinned Open WebUI image tag. Bump deliberately.                       |

## Deploy modes

### Bundled (default — `bundle_open_webui=true`)

```
              HTTPS (443) ── Let's Encrypt
                  │
              Nginx (host)
                  │
                  ▼
            Open WebUI :3000  ──►  vLLM :8000  ──►  GPU
            (admin auth)         (internal-only;
                                  not publicly reachable)
```

What gets deployed:
- vLLM container, **bound to the docker network only** (no public 8000 port)
- Open WebUI container with admin auth enabled, bound to `127.0.0.1:3000`
- Nginx vhost on 80/443, reverse-proxying `/` to Open WebUI
- Let's Encrypt cert against the instance's Linode rDNS hostname
- Auto-generated admin credentials at `/root/modelmover-credentials.txt` (mode 0600)
- UFW open: 22, 80, 443

After deploy, hit `https://<rdns-hostname>/`, log in with the email you supplied + the password from the credentials file, and chat.

### Unbundled (`bundle_open_webui=false`) — same as v0.1

```
              HTTP (8000)
                  │
                  ▼
              vLLM  ──►  GPU
```

What gets deployed:
- vLLM container exposed on `0.0.0.0:8000` (UFW open: 22, 8000)
- No Open WebUI, no Nginx, no Let's Encrypt

After deploy:

```bash
curl http://<linode-ip>:8000/v1/models
curl http://<linode-ip>:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<your-model-id>",
    "messages": [{"role": "user", "content": "Hello, are you working?"}]
  }'
```

Or repoint your existing OpenAI client:

```bash
export OPENAI_API_BASE=http://<linode-ip>:8000/v1
export OPENAI_API_KEY=not-needed
```

A `/root/modelmover-deploy.txt` file on the instance records the deployed model, endpoint, and example commands.

## API consumers in bundled mode

When `bundle_open_webui=true` (the default), **vLLM is not publicly exposed**. The chat UI is the only external surface. Production API consumers have two options:

1. **Redeploy with `bundle_open_webui=false`** to get the v0.1 vLLM-only deploy with a public `:8000` endpoint.
2. **Reach vLLM over a Linode VLAN / VPC peer** — exec into the box or run your client on the same private network and hit `http://vllm:8000/v1` via the docker network.

Switching modes requires a redeploy. v0.2 does not support runtime dual-access (UI + public API on the same instance); that is a v0.3 candidate if a customer asks.

## Linode Helpers Included

| Name      | Description                                              |
| :---      | :---                                                     |
| UFW       | Adds UFW firewall rules                                  |
| Hostname  | Assigns hostname based on UDF or rDNS (used when bundled)|
| Certbot   | Let's Encrypt cert + auto-renew (used when bundled)      |

## Status

This is the v0.2 source under active development. Open WebUI bundling is in. Production hardening — S3 / GCS / Azure Blob model sources, multi-replica deploys, on-prem telemetry sink, runtime dual-access — coming in later versions.

## Maintainer

MobileRider Networks — `brianlisi@gmail.com`
