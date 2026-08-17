# Anthropic API Proxy for Gemini, OpenAI & Vertex AI Claude Models 🔄

**Use Anthropic clients (like Claude Code) with Gemini, OpenAI, Claude on Vertex AI, or direct Anthropic backends.** 🤝

A proxy server that lets you use Anthropic clients with Gemini, OpenAI, Claude models hosted on Vertex AI, or Anthropic models themselves (a transparent proxy of sorts), all via LiteLLM. 🌉


![Anthropic API Proxy](pic.png)

## Quick Start ⚡

### Prerequisites

- OpenAI API key 🔑
- Google AI Studio (Gemini) API key (if using Google provider) 🔑
- Google Cloud Project with Vertex AI API enabled (if using Application Default Credentials for Gemini or Claude) ☁️
- [uv](https://github.com/astral-sh/uv) installed.

### Setup 🛠️

#### From source

1. **Clone this repository**:
   ```bash
   git clone https://github.com/1rgs/claude-code-proxy.git
   cd claude-code-proxy
   ```

2. **Install uv** (if you haven't already):
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
   *(`uv` will handle dependencies based on `pyproject.toml` when you run the server)*

3. **Configure Environment Variables**:
   Copy the example environment file:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and fill in your API keys and model configurations:

   *   `ANTHROPIC_API_KEY`: (Optional) Needed only if proxying *to* Anthropic models.
   *   `OPENAI_API_KEY`: Your OpenAI API key (Required if using the default OpenAI preference or as fallback).
   *   `GEMINI_API_KEY`: Your Google AI Studio (Gemini) API key (Required if `PREFERRED_PROVIDER=google` and `USE_VERTEX_AUTH=true`).
   *   `USE_VERTEX_AUTH` (Optional): Set to `true` to use Application Default Credentials (ADC) will be used (no static API key required) for Gemini models. Claude models (`PREFERRED_PROVIDER=vertex`) always use ADC.
   *   `VERTEX_PROJECT` (Optional): Your Google Cloud Project ID. When unset, the project from your Application Default Credentials is used.
   *   `VERTEX_LOCATION` (Optional): The Google Cloud region for Vertex AI (e.g., `us-east5`). Defaults to `global`.
   *   `VERTEX_MODELS_CACHE_TTL` (Optional): How long (in seconds) the dynamically discovered Vertex AI Claude model list is cached. Defaults to `3600`.
   *   `PREFERRED_PROVIDER` (Optional): Set to `openai` (default), `google`, `anthropic`, or `vertex`. This determines the primary backend for mapping `haiku`/`sonnet`.
   *   `BIG_MODEL` (Optional): The model to map `sonnet` (and `opus`) requests to. Defaults to `gpt-4.1` (if `PREFERRED_PROVIDER=openai`) or `gemini-2.5-pro-preview-03-25`. Ignored when `PREFERRED_PROVIDER=anthropic`.
   *   `SMALL_MODEL` (Optional): The model to map `haiku` requests to. Defaults to `gpt-4.1-mini` (if `PREFERRED_PROVIDER=openai`) or `gemini-2.0-flash`. Ignored when `PREFERRED_PROVIDER=anthropic`.

   **Mapping Logic:**
   - If `PREFERRED_PROVIDER=openai` (default), `haiku`/`sonnet` map to `SMALL_MODEL`/`BIG_MODEL` prefixed with `openai/`.
   - If `PREFERRED_PROVIDER=google`, `haiku`/`sonnet` map to `SMALL_MODEL`/`BIG_MODEL` prefixed with `gemini/` *if* those models are in the server's known `GEMINI_MODELS` list (otherwise falls back to OpenAI mapping).
   - If `PREFERRED_PROVIDER=anthropic`, `haiku`/`sonnet` requests are passed directly to Anthropic with the `anthropic/` prefix without remapping to different models.
   - If `PREFERRED_PROVIDER=vertex`, Claude requests are served from Vertex AI with the `vertex_ai/` prefix using ADC. The requested Claude model is kept whenever Vertex AI offers it (e.g. `claude-sonnet-4-5-20250929` ➡️ `vertex_ai/claude-sonnet-4-5@20250929`); set `BIG_MODEL`/`SMALL_MODEL` to a Vertex Claude model id to pin the mapping instead.
   - A model requested as `vertex_ai/<model>` is always served from Vertex AI, whatever the preferred provider is.

4. **Run the server**:
   ```bash
   uv run uvicorn server:app --host 0.0.0.0 --port 8082 --reload
   ```
   *(`--reload` is optional, for development)*

#### Docker

If using docker, download the example environment file to `.env` and edit it as described above.
```bash
curl -O .env https://raw.githubusercontent.com/1rgs/claude-code-proxy/refs/heads/main/.env.example
```

Then, you can either start the container with [docker compose](https://docs.docker.com/compose/) (preferred):

```yml
services:
  proxy:
    image: ghcr.io/1rgs/claude-code-proxy:latest
    restart: unless-stopped
    env_file: .env
    ports:
      - 8082:8082
```

Or with a command:

```bash
docker run -d --env-file .env -p 8082:8082 ghcr.io/1rgs/claude-code-proxy:latest
```

### Using with Claude Code 🎮

1. **Install Claude Code** (if you haven't already):
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

2. **Connect to your proxy**:
   ```bash
   ANTHROPIC_BASE_URL=http://localhost:8082 claude
   ```

3. **That's it!** Your Claude Code client will now use the configured backend models (defaulting to Gemini) through the proxy. 🎯

## Model Mapping 🗺️

The proxy automatically maps Claude models to OpenAI, Gemini, or Vertex AI Claude models based on the configured provider:

| Claude Model | Default Mapping | When BIG_MODEL/SMALL_MODEL is a Gemini model | When PREFERRED_PROVIDER=vertex |
|--------------|--------------|---------------------------|---------------------------|
| haiku | openai/gpt-4o-mini | gemini/[model-name] | vertex_ai/[requested or SMALL_MODEL] |
| sonnet | openai/gpt-4o | gemini/[model-name] | vertex_ai/[requested or BIG_MODEL] |
| opus | not remapped | not remapped | vertex_ai/[requested or BIG_MODEL] |

### Supported Models

#### OpenAI Models
The following OpenAI models are supported with automatic `openai/` prefix handling:
- o3-mini
- o1
- o1-mini
- o1-pro
- gpt-4.5-preview
- gpt-4o
- gpt-4o-audio-preview
- chatgpt-4o-latest
- gpt-4o-mini
- gpt-4o-mini-audio-preview
- gpt-4.1
- gpt-4.1-mini

#### Gemini Models
The following Gemini models are supported with automatic `gemini/` prefix handling:
- gemini-2.5-pro
- gemini-2.5-flash

#### Claude Models on Vertex AI
The Claude models are **discovered dynamically** from the Vertex AI `anthropic` publisher (using your Application Default Credentials), so newly released models work without updating the proxy. If that lookup is not possible (no credentials, missing permissions, no network), the proxy falls back to the Vertex Claude models LiteLLM knows about, and finally to a small built-in list.

`GET /v1/models` returns the models the proxy currently serves, in Anthropic's list models format.

### Model Prefix Handling
The proxy automatically adds the appropriate prefix to model names:
- OpenAI models get the `openai/` prefix
- Gemini models get the `gemini/` prefix
- Claude models served from Vertex AI get the `vertex_ai/` prefix, and their Anthropic date suffix is converted to a Vertex version (`-20250929` ➡️ `@20250929`)
- The BIG_MODEL and SMALL_MODEL will get the appropriate prefix based on whether they're in the OpenAI, Gemini or Vertex Claude model lists

For example:
- `gpt-4o` becomes `openai/gpt-4o`
- `gemini-2.5-pro-preview-03-25` becomes `gemini/gemini-2.5-pro-preview-03-25`
- `claude-sonnet-4-5-20250929` becomes `vertex_ai/claude-sonnet-4-5@20250929` when `PREFERRED_PROVIDER=vertex`
- When BIG_MODEL is set to a Gemini model, Claude Sonnet will map to `gemini/[model-name]`

### Customizing Model Mapping

Control the mapping using environment variables in your `.env` file or directly:

**Example 1: Default (Use OpenAI)**
No changes needed in `.env` beyond API keys, or ensure:
```dotenv
OPENAI_API_KEY="your-openai-key"
GEMINI_API_KEY="your-google-key" # Needed if PREFERRED_PROVIDER=google
# PREFERRED_PROVIDER="openai" # Optional, it's the default
# BIG_MODEL="gpt-4.1" # Optional, it's the default
# SMALL_MODEL="gpt-4.1-mini" # Optional, it's the default
```

**Example 2a: Prefer Google (using GEMINI_API_KEY)**
```dotenv
GEMINI_API_KEY="your-google-key"
OPENAI_API_KEY="your-openai-key" # Needed for fallback
PREFERRED_PROVIDER="google"
# BIG_MODEL="gemini-2.5-pro" # Optional, it's the default for Google pref
# SMALL_MODEL="gemini-2.5-flash" # Optional, it's the default for Google pref
```

**Example 2b: Prefer Google (using Vertex AI with Application Default Credentials)**
```dotenv
OPENAI_API_KEY="your-openai-key" # Needed for fallback
PREFERRED_PROVIDER="google"
VERTEX_PROJECT="your-gcp-project-id"
VERTEX_LOCATION="us-central1"
USE_VERTEX_AUTH=true
# BIG_MODEL="gemini-2.5-pro" # Optional, it's the default for Google pref
# SMALL_MODEL="gemini-2.5-flash" # Optional, it's the default for Google pref
```

**Example 3: Use Direct Anthropic ("Just an Anthropic Proxy" Mode)**
```dotenv
ANTHROPIC_API_KEY="sk-ant-..."
PREFERRED_PROVIDER="anthropic"
# BIG_MODEL and SMALL_MODEL are ignored in this mode
# haiku/sonnet requests are passed directly to Anthropic models
```

*Use case: This mode enables you to use the proxy infrastructure (for logging, middleware, request/response processing, etc.) while still using actual Anthropic models rather than being forced to remap to OpenAI or Gemini.*

**Example 4: Use Specific OpenAI Models**
```dotenv
OPENAI_API_KEY="your-openai-key"
GEMINI_API_KEY="your-google-key"
PREFERRED_PROVIDER="openai"
BIG_MODEL="gpt-4o" # Example specific model
SMALL_MODEL="gpt-4o-mini" # Example specific model
```

**Example 5: Claude models via Vertex AI (Application Default Credentials)**
```dotenv
PREFERRED_PROVIDER="vertex"
# VERTEX_PROJECT="your-gcp-project-id" # Optional, taken from ADC when unset
# VERTEX_LOCATION="us-east5"           # Optional, defaults to the global endpoint
# BIG_MODEL="claude-sonnet-4-5@20250929"  # Optional, pins sonnet/opus requests
# SMALL_MODEL="claude-haiku-4-5@20251001" # Optional, pins haiku requests
```

Authenticate first (any ADC source works: user credentials, service account, workload identity):
```bash
gcloud auth application-default login
```

*Use case: Claude Code (and other Anthropic clients) keep speaking the Anthropic API — including the features they only enable when they believe they are talking to `api.anthropic.com` — while the requests are actually billed to and served by your Google Cloud project through Vertex AI, with no Anthropic API key involved.*

Claude Code just needs the proxy URL (any non-empty API key value works, it is not forwarded to Vertex AI):
```bash
ANTHROPIC_BASE_URL=http://localhost:8082 ANTHROPIC_API_KEY=dummy claude
```

## How It Works 🧩

This proxy works by:

1. **Receiving requests** in Anthropic's API format 📥
2. **Translating** the requests to OpenAI format via LiteLLM 🔄
3. **Sending** the translated request to the configured backend (OpenAI, Gemini, Vertex AI or Anthropic) 📤
4. **Converting** the response back to Anthropic format 🔄
5. **Returning** the formatted response to the client ✅

The proxy handles both streaming and non-streaming responses, maintaining compatibility with all Claude clients. 🌊

## Contributing 🤝

Contributions are welcome! Please feel free to submit a Pull Request. 🎁
