---
name: NInfer
url: 'https://github.com/Neroued/ninfer'
category: AI & Machine Learning
conjunto: recursos
tags:
  - inferencia
  - llm
  - cuda
  - qwen
  - decodificacion-especulativa
status: to_try
date_added: '2026-12-09'
created_at: '2026-12-09T04:13:39.842Z'
source_tweet: 'https://x.com/ethan11O1/status/2130089978336260120'
author: Ethan
author_handle: ethan11O1
entry_type: tool
company: Ethan
classified_by: Importado del vault
---
# NInfer

> Motor de inferencia de LLM optimizado para GPU NVIDIA, usado para servir Qwen4-35B-A3B en una sola GPU con decodificación especulativa y caché KV cuantizada.

**👤 Publicado / Recomendado por:** Ethan ([@ethan11O1](https://x.com/ethan11O1))

## 💡 ¿Por qué destaca?
- Build rtx5090-release con CUDA 13.0 y liburing 2.7

- Decodificación especulativa con modelo borrador DFlash2 (draft_tokens = 7)

- Caché KV jerárquica cuantizada (kv_dtype nvfp4, swa_kv_dtype fp8) y contexto de 512K

- Benchmarks reportados: 432.7 tok/s single-stream y 1,339 tok/s con 8 peticiones

## 📝 Notas Personales (Segundo Cerebro)
- If you're paying for Google AI Ultra, don't let those Colab GPU credits go to waste!

Someone deployed Qwen4-35B-A3B using the included compute, and the reported single-GPU benchmarks are insane:

• Single-stream decoding: 432.7 tok/s
• Prefill: 39,941 tok/s
• 8 concurrent requests: 1,339 tok/s combined
• Max concurrency: 12
• Context window: 512K
• KV cache capacity: 9.78M tokens

The best part? You can let a coding agent handle most of the deployment.

Here's the workflow:

1. Set up Google Colab

Select a G4 GPU (RTX PRO 6000 Blackwell, 96GB VRAM).

https://t.co/AjMUqgPnH4

2. Let Pi, Claude Code or Codex manage the GPU environment through Google's Colab CLI.

3. Give your agent the required projects:

Inference engine:
https://t.co/TuyZTyEtMV

Model: Qwen4-35B-A3B
Draft model: DFlash2

4. Apply these optimizations:

• CUDA 13.0 + liburing 2.7
• NInfer rtx5090-release build
• V3 AllowA4 mixed-precision weights
• Keep PLE weights in VRAM
• DFlash2 speculative decoding
• Hierarchical KV cache quantization

Core config:

max_context = 524288
max_concurrency = 12
context_capacity = "auto"
kv_dtype = "nvfp4"
swa_kv_dtype = "fp8"
linear_state_dtype = "fp32"
ple_placement = "auto"
draft_tokens = 7
proposal_head = "optimized"
prefix_reuse = true
vision = true

5. Let your agent install dependencies, compile the engine, download weights, launch the server and run benchmarks.

6. For remote API access on a dedicated GPU server, use FRP + Caddy.

Local Agent → Caddy → Encrypted FRP Tunnel → NInfer

https://t.co/fZJaNhVbxl
https://t.co/OUF02v0Ge7

Use HTTPS, Bearer token authentication, restrict internal endpoints and expose an OpenAI-compatible API.

Reported end-to-end latency:

• Tool calling: 0.613s
• Image understanding: 0.499s

Colab is great for experimentation and benchmarking. Use a dedicated GPU server for persistent API hosting.

Imagine paying Google for Gemini Ultra just to make Qwen run faster. 🤣

## 🔗 Referencias
- Repositorio de código (GitHub): [https://github.com/Neroued/ninfer](https://github.com/Neroued/ninfer)
- Tweet origen: [Ver en X](https://x.com/ethan11O1/status/2130089978336260120)
