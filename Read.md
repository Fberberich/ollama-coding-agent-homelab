# Local Claude Code on an Old Dual-Xeon Server (Ollama + Qwen)

Run the real **Claude Code** terminal agent against **local open-weight models** on a CPU-only Proxmox VM, reached over a VPN. No Anthropic models, no API charges, and your code never leaves your network.

> Not affiliated with Anthropic, Ollama, or Alibaba/Qwen. Claude Code is Anthropic's product; this project only points it at a local, Anthropic-compatible endpoint.

---

## Table of contents

1. [What this is](#what-this-is)
2. [Topology](#topology)
3. [Hardware and software](#hardware-and-software)
4. [Model lineup](#model-lineup)
5. [Benchmarks (measured)](#benchmarks-measured)
6. [Setup, step by step](#setup-step-by-step)
7. [Daily usage](#daily-usage)
8. [What to expect](#what-to-expect)
9. [Troubleshooting](#troubleshooting)
10. [Roadmap](#roadmap)

---

## What this is

| Layer | Component | Role |
|---|---|---|
| Agent / UI | **Claude Code** (official CLI) | Terminal UI, file edits, command execution, `/model`, `CLAUDE.md`, permissions |
| Model server | **Ollama** (v0.14.0+) | Loads models and exposes an Anthropic-compatible API |
| Models | **Qwen3-Coder 30B-A3B**, **Qwen3 1.7B** | The actual "brains" |

Claude Code normally talks to Anthropic's servers. Environment variables in a small launcher script (`claude-local`) redirect it to Ollama, which understands the same request format. Claude Code does not know the difference.

Your normal `claude` command is unaffected, because the local settings live only inside the launcher script.

---

## Topology

### Network and system layout

<img width="911" height="245" alt="image" src="https://github.com/user-attachments/assets/10375b35-1a60-4632-8a86-b9cf5b5a84f6" />


```mermaid
flowchart LR
  subgraph Client["Your computer"]
    T["Terminal or VS Code Remote-SSH"]
  end

  VPN{{"VPN tunnel"}}

  subgraph Host["Proxmox host: dual Xeon E5-2650, 108GB DDR3"]
    subgraph VM["Ubuntu VM (CPU type: host)"]
      SSHD["sshd"]
      TM["tmux session 'code'"]
      CC["Claude Code CLI via claude-local"]
      OL["Ollama server, localhost:11434"]
      subgraph Models["Models resident in RAM (keep_alive = -1)"]
        M1["qwen3-coder:30b - opus and sonnet slots"]
        M2["qwen3:1.7b - haiku slot"]
      end
      PROJ[("~/projects")]
    end
    GPU["RX 570 (planned, not installed)"]
  end

  T -->|SSH| VPN
  VPN --> SSHD
  SSHD --> TM
  TM --> CC
  CC -->|"Anthropic-compatible API"| OL
  OL --> M1
  OL --> M2
  CC <-->|"read / edit / run"| PROJ
  OL -.->|"future: Vulkan offload"| GPU
```

### Request flow

<img width="1091" height="530" alt="image" src="https://github.com/user-attachments/assets/e4056ed4-588a-49f9-a2ff-29a05a5d1e29" />


```mermaid
sequenceDiagram
  participant U as You
  participant C as Claude Code
  participant O as Ollama
  participant M as Qwen model

  U->>C: Type a prompt
  C->>O: POST /v1/messages (system prompt, tool definitions, history)
  O->>M: Prefill the prompt (slow on this CPU, cached afterwards)
  M-->>O: Generated tokens and tool calls
  O-->>C: Streamed response
  C->>C: Run the tool (edit a file, run a command)
  C->>O: Send tool result
  O-->>C: Next response
  C-->>U: Rendered in the terminal UI
```

### Model slot mapping

<img width="1097" height="634" alt="image" src="https://github.com/user-attachments/assets/d0db3915-2278-431a-83b1-cc4bfd7dbb3f" />

```mermaid
flowchart LR
  subgraph Aliases["Claude Code /model aliases"]
    A1["opus"]
    A2["sonnet"]
    A3["haiku"]
  end
  A1 --> Q30["qwen3-coder:30b"]
  A2 --> Q30
  A3 --> Q17["qwen3:1.7b"]
```

---

## Hardware and software

| Item | Value |
|---|---|
| Host | Proxmox VE |
| CPU | 2x Intel Xeon E5-2650 (Sandy Bridge-EP, 2012) - **AVX only, no AVX2/FMA/F16C** |
| RAM | 108GB DDR3 |
| GPU | None yet (AMD RX 570 planned) |
| VM OS | Ubuntu (Server or Desktop) |
| Access | VPN, then SSH into the VM |
| Ollama | 0.14.0 or newer (needed for the Anthropic-compatible API) |
| Claude Code | Official installer |

**Important Proxmox setting:** set the VM's CPU type to **`host`**. The default `kvm64` hides AVX and makes inference dramatically slower.

Check inside the VM:

```bash
lscpu | grep -E 'Model name|^CPU\(s\)|Socket|Core|Thread'
lscpu | grep -o -w -E 'avx|avx2'
free -h
```

Keep the vCPU count at or below the host's physical thread count (a dual E5-2650 has 16 cores / 32 threads).

---

## Model lineup

Claude Code relies heavily on **tool calling**, so every model must list `tools` under its capabilities (`ollama show <model>`).

| Claude Code alias | Role | Model | Notes |
|---|---|---|---|
| `opus` | Strong | `qwen3-coder:30b` | Mixture-of-experts (about 3B active parameters). Best coder here, and on this CPU also the fastest per unit of quality. |
| `sonnet` | Medium | `qwen3-coder:30b` | Same model. A smaller medium model was slower and weaker on this CPU, so it adds nothing. |
| `haiku` | Weak | `qwen3:1.7b` | Fast and cheap. Good for Claude Code's small background tasks, too weak for real agentic edits. |

Why MoE models: on this hardware, speed is bound by memory bandwidth and compute per token. A MoE model with ~3B active parameters costs about as much per token as a dense 4B, while delivering much better quality.

Models tried and rejected:

| Model | Why it was dropped |
|---|---|
| `deepseek-coder-v2:16b`, `qwen2.5-coder:7b` | Poor or missing tool-calling support in Ollama |
| `gpt-oss:20b` | Slowest of the set on this CPU (reasoning tokens plus slow prefill) |
| `qwen3:4b-instruct` | Slower than the 30B MoE and weaker; unexplained low generation speed |
| Dense 32B+ models | Around 1 tok/s on DDR3 |

---

## Benchmarks (measured)

Test method: a ~2,000-token prompt through `ollama run <model> --verbose`.

| Model | Prefill (reading) | Generation (writing) | Est. first Claude Code message (~15k tokens) |
|---|---|---|---|
| `qwen3:1.7b` | 24.0 tok/s | 7.3 tok/s | ~10 min |
| `qwen3-coder:30b` | 12.2 tok/s | ~5.0 tok/s | ~20 min |
| `qwen3:4b-instruct` | 9.7 tok/s | 2.2 tok/s | ~26 min |
| `gpt-oss:20b` | 4.4 tok/s | 2.1 tok/s | ~57 min |

Thread tuning on the 30B: `num_thread 16` gave 11.3 tok/s prefill versus 12.2 tok/s with defaults, so within noise. Thread count is not the bottleneck.

Notes:
- Re-running an identical prompt on a loaded model hits the prompt cache (`prompt eval cached`) and looks falsely fast. Use a fresh prompt for each test.
- The "first message" estimates assume a ~15k-token starting prompt. Measure yours.

---

## Setup, step by step

All commands run on the Ubuntu VM unless noted.

### 1. Base packages

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y curl git tmux zstd build-essential htop
```

### 2. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama --version    # must be 0.14.0 or newer
```

### 3. Configure the Ollama service

Ollama stays on localhost, since Claude Code runs on the same VM.

```bash
sudo mkdir -p /etc/systemd/system/ollama.service.d
sudo tee /etc/systemd/system/ollama.service.d/override.conf >/dev/null <<'EOF'
[Service]
Environment="OLLAMA_KEEP_ALIVE=-1"
Environment="OLLAMA_MAX_LOADED_MODELS=3"
Environment="OLLAMA_NUM_PARALLEL=1"
Environment="OLLAMA_CONTEXT_LENGTH=65536"
Environment="OLLAMA_FLASH_ATTENTION=1"
EOF
sudo systemctl daemon-reload && sudo systemctl restart ollama
```

| Variable | Why |
|---|---|
| `KEEP_ALIVE=-1` | Never unload models. Keeps the prompt cache warm, which is critical on a slow CPU. |
| `MAX_LOADED_MODELS=3` | Keep several models resident for instant switching. |
| `NUM_PARALLEL=1` | Prevents memory use from multiplying per request. |
| `CONTEXT_LENGTH=65536` | Claude Code needs a large context (64k+ recommended). Ollama's small default silently truncates its prompt and breaks it. |
| `FLASH_ATTENTION=1` | Lower memory use for the KV cache. |

### 4. Pull the models and verify tool support

```bash
ollama pull qwen3-coder:30b
ollama pull qwen3:1.7b

for m in qwen3-coder:30b qwen3:1.7b; do
  echo "== $m"; ollama show $m | grep -A6 -i capabilities
done
```

Every model must list **tools**.

### 5. Install Claude Code

```bash
curl -fsSL https://claude.ai/install.sh | bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
claude --version
```

### 6. Create the `claude-local` launcher

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/claude-local <<'EOF'
#!/usr/bin/env bash
export ANTHROPIC_BASE_URL=http://localhost:11434
export ANTHROPIC_AUTH_TOKEN=ollama
export ANTHROPIC_API_KEY=""
export ANTHROPIC_DEFAULT_OPUS_MODEL="qwen3-coder:30b"
export ANTHROPIC_DEFAULT_SONNET_MODEL="qwen3-coder:30b"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="qwen3:1.7b"
export ANTHROPIC_MODEL="qwen3-coder:30b"
exec claude "$@"
EOF
chmod +x ~/.local/bin/claude-local
```

`ANTHROPIC_AUTH_TOKEN=ollama` is just a placeholder; no Anthropic account is used.

Ollama also offers an interactive shortcut, `ollama launch claude`, but the script above pins this project's model mapping.

### 7. Preload the models

```bash
for m in qwen3-coder:30b qwen3:1.7b; do
  curl -s localhost:11434/api/generate -d "{\"model\":\"$m\",\"keep_alive\":-1}" >/dev/null
done
ollama ps
```

### 8. Terminal polish (tmux)

```bash
cat > ~/.tmux.conf <<'EOF'
set -g default-terminal "tmux-256color"
set -as terminal-overrides ",*:RGB"
set -g mouse on
EOF
tmux kill-server 2>/dev/null; true
```

Check `locale` reports UTF-8 so the UI's box-drawing characters render correctly.

### 9. Benchmark

```bash
python3 -c 'print("Summarize this in one sentence:\n" + "The quick brown fox jumps over the lazy dog. " * 200)' > /tmp/long.txt
ollama run qwen3-coder:30b --verbose "$(cat /tmp/long.txt)"
```

Record **prompt eval rate** (reading) and **eval rate** (writing).

---

## Daily usage

From your computer, over the VPN:

```bash
ssh youruser@<vm-ip>
tmux new -A -s code
cd ~/projects/yourproject
claude-local
```

Optional conveniences on your computer:

```bash
# ~/.ssh/config
Host llm
    HostName <vm-ip>
    User youruser
```

```bash
# One-command launch (add to ~/.bashrc or ~/.zshrc)
alias qc="ssh -t llm 'tmux new -A -s code -c ~/projects/yourproject claude-local'"
```

Setup tips:
- Use SSH keys (`ssh-keygen -t ed25519`, then `ssh-copy-id`).
- VS Code **Remote-SSH** gives a normal editor on the VM's files, with `claude-local` running in the integrated terminal.
- Detach from tmux with `Ctrl+b`, then `d`. The session, and its cached context, survives VPN drops.

Inside Claude Code: `/status` confirms the base URL, and `/model` switches between opus, sonnet, and haiku.

---

## What to expect

This is a patient-person setup, not a Claude-like speed experience.

1. **The first message is slow.** Claude Code's system prompt and tool definitions are large, and prefill runs at about 12 tok/s on the 30B. Expect a long wait.
2. **Later turns are much faster** because Ollama reuses the cached prefix, as long as the model stays loaded.
3. **Switching models mid-session re-reads the whole conversation** on the new model's first use. Choose a model per task.
4. **Quality is lower than hosted Claude.** Small local models make more mistakes on multi-step agentic work. Keep tasks tightly scoped and use `/clear` often.
5. **Some Anthropic-hosted features do not work**, such as hosted web search and advanced tool controls.

Habits that help:
- Start a session once, send a tiny first message, and leave it running in tmux.
- Never restart Ollama or let models unload.
- Point Claude Code at specific functions or line ranges rather than whole large files. At 12 tok/s, a 6,000-token file costs about 8 minutes.
- Keep `CLAUDE.md` short.

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Everything is very slow | VM CPU type is not `host`. Fix it in Proxmox, then check `lscpu` shows `avx`. |
| Model errors with "does not support tools" | Pick a model whose `ollama show` capabilities list `tools`. |
| Claude Code behaves oddly or loses instructions | Context truncated. Confirm `OLLAMA_CONTEXT_LENGTH=65536` is applied (`systemctl show ollama -p Environment`). |
| `claude-local: command not found` | `~/.local/bin` is not on PATH. Re-run the PATH line from step 5. |
| Garbled UI | Use a modern terminal, enable the tmux settings from step 8, and check `locale`. |
| Generation slower than expected | Check CPU steal: `top -bn1 | head -5` and look at `st`. High steal means the host or other VMs are competing for CPU. Lower the vCPU count. |
| Duplicate or unwanted models | `ollama list`, then `ollama rm <name>`. Two names with the same ID share disk space. |
| Benchmark looks too fast | The prompt cache was hit. Use a different prompt or model name. |
| Ollama not responding | `systemctl status ollama` and `journalctl -u ollama --no-pager | tail -50`. |

Useful commands:

```bash
ollama list     # downloaded models
ollama ps       # models loaded in RAM
ollama show qwen3-coder:30b
df -h /         # disk space
```

---

## Roadmap

- [ ] Install the RX 570 and test Vulkan offload (ROCm does not support Polaris). Prefill is the biggest bottleneck, so GPU offload should help most there.
- [ ] Diagnose the `qwen3:4b-instruct` low generation speed (CPU steal, vCPU oversubscription).
- [ ] Try a lighter agent such as Aider, which sends far smaller prompts and suits slow prefill.
- [ ] Revisit model choices as new low-active-parameter MoE coders appear.
- [ ] Optional: expose Ollama over the VPN (`OLLAMA_HOST=0.0.0.0:11434`) to run Claude Code from a laptop. Ollama has no authentication, so restrict it to the VPN subnet and never forward the port to the internet.

---
