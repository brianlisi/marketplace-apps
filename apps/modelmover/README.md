# Akamai Cloud Compute - ModelMover One-Click App

> *Bring your model. Live in 30 minutes.*

ModelMover is a one-click app for the Akamai Compute Marketplace that deploys **any open-weight Hugging Face LLM** onto a Linode GPU instance and exposes it as a production OpenAI-API-compatible inference endpoint via vLLM. Unlike model-specific apps that hard-code a single model, ModelMover lets the customer choose the model at deploy time — Llama, Mistral, Qwen, DeepSeek, Gemma, Phi, custom fine-tunes, gated commercial weights, anything that runs on vLLM.

The endpoint speaks the standard OpenAI REST API format (`/v1/chat/completions`, `/v1/completions`, `/v1/models`), so customers can repoint existing client code from OpenAI/Anthropic/Bedrock to their self-hosted Akamai endpoint with a single base-URL change — no application rewrite.

Built and maintained by [MobileRider Networks](https://www.mobilerider.com), an Akamai Qualified Compute Partner.

## Software Included

| Software        | Version       | Description                                       |
| :---            | :---          | :---                                              |
| Docker          | latest stable | Container management runtime                      |
| Docker Compose  | v2 plugin     | Multi-container orchestration                     |
| NVIDIA Drivers  | 550-server    | NVIDIA CUDA-compatible drivers for Linode GPU     |
| NVIDIA Container Toolkit | latest | GPU passthrough for Docker containers           |
| vLLM            | v0.14.0       | High-performance LLM inference server             |

**Supported Distributions:**

- Ubuntu 24.04 LTS

## Resource Requirements

ModelMover supports any GPU plan in the Linode catalog. GPU memory is the binding constraint — pick a plan large enough for your model.

| Model size        | Recommended Linode plan                  | Notes                                  |
| :---              | :---                                     | :---                                   |
| 7B (Mistral, Qwen)| RTX 4000 Ada (20GB) or RTX A4000 (16GB)  | Default. ~$1/hr.                       |
| 8B (Llama 3)      | RTX 4000 Ada (20GB)                      | Gated — requires Hugging Face token.   |
| 13B–14B           | RTX 6000 (48GB) or 2× RTX 4000 Ada       |                                        |
| 70B               | RTX PRO 6000 Blackwell (96GB)            | Quantization recommended.              |

## User-Defined Fields (UDFs)

When deploying via Cloud Manager, you'll be asked to fill in:

| UDF                            | Required | Default                                  | Notes                                                                 |
| :---                           | :---     | :---                                     | :---                                                                  |
| `huggingface_model_id`         | Yes      | `mistralai/Mistral-7B-Instruct-v0.3`    | Any HF model ID. Format: `org/name`.                                  |
| `huggingface_token`            | No       | (empty)                                  | Required for gated models (Llama, etc.). Generate at huggingface.co.  |
| `vllm_max_model_len`           | No       | `16384`                                  | Max context length. Lower = less GPU memory.                          |
| `vllm_gpu_memory_utilization`  | No       | `0.90`                                   | Fraction of GPU memory vLLM may use (0.0–1.0).                        |
| `vllm_dtype`                   | No       | (empty, auto)                            | `float16`, `bfloat16`, `float32`. Leave blank for vLLM auto-detect.   |
| `vllm_quantization`            | No       | (empty, none)                            | `awq`, `gptq`, `fp8`. Required for some quantized model checkpoints.  |

## After Deploy

The instance exposes a vLLM OpenAI-API-compatible endpoint on port 8000. After deploy completes (5–25 minutes depending on model size), test it from your laptop:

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

## Linode Helpers Included

| Name      | Description                               |
| :---      | :---                                      |
| UFW       | Adds UFW firewall rules; opens port 8000  |
| Hostname  | Assigns hostname based on UDF or rDNS     |

## Status

This is the v0.1 source under active development. Production hardening — Open WebUI integration, S3 / GCS / Azure Blob model sources, multi-replica deploys, on-prem telemetry sink — coming in v1.

## Maintainer

MobileRider Networks — `brianlisi@gmail.com`
