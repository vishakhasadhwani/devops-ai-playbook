# Lab 8: AI Infrastructure and Inference

Previous: [Lab 7](../07-security/) · [Roadmap](../../README.md#layer-8-ai-infrastructure-and-inference) · Next: [Lab 9](../09-observability/)

**Goal.** Serve a model on your own laptop, talk to it like an API, and connect what you see to prefill, decode and the KV cache.

---

## Lab 8.1: Serve a model locally

Install [Ollama](https://docs.ollama.com/quickstart), then:

```bash
ollama pull llama3.2:1b
ollama run llama3.2:1b "Explain Kubernetes in one sentence."
ollama ps            # what's loaded, and on CPU or GPU?
```

## Lab 8.2: Call the model over HTTP

Ollama serves an HTTP API on port 11434, including an OpenAI-compatible endpoint:

```bash
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "llama3.2:1b", "messages": [{"role": "user", "content": "What is a KV cache?"}]}'
```

From here the model is a service like any other, with a port, a request, a response and a latency, so Layers 3, 6 and 9 all apply.

## Lab 8.3: Measure prefill and decode

```bash
# short prompt, long answer: mostly decode
ollama run llama3.2:1b --verbose "Write 200 words about the ocean."

# long prompt, short answer: mostly prefill
ollama run llama3.2:1b --verbose "$(cat ~/some-long-file.txt) Summarize that in one sentence."
```

`--verbose` prints timing. Compare **prompt eval rate** (prefill) with **eval rate** (decode). Answer: which one is faster per token, and why?

No `--verbose` in your version? The API returns the same numbers:

```bash
curl -s http://localhost:11434/api/generate \
  -d '{"model":"llama3.2:1b","prompt":"Write 200 words about the ocean.","stream":false}' \
  | python3 -c 'import json,sys; r=json.load(sys.stdin); print({k:r[k] for k in ("prompt_eval_count","prompt_eval_duration","eval_count","eval_duration")})'
```

Durations are in nanoseconds. Tokens ÷ seconds gives you the rate for each phase.

## Lab 8.4: Watch the memory

Run a bigger model (`llama3.2:3b`), then check Activity Monitor or `nvidia-smi` while it answers. Go back to your Lab 1.4 notes: how much of your RAM or GPU memory went to the weights?

## Lab 8.5: Pick one codebase and follow it

Choose one: [vLLM](https://github.com/vllm-project/vllm), [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo), [Triton Inference Server](https://github.com/triton-inference-server/server), or [SGLang](https://github.com/sgl-project/sglang).

Every week, for 30 minutes:
1. Read the titles of the pull requests merged that week.
2. Open one and read the description and the diff.
3. Write one line in your notes: what changed and why it matters.

On the repository page, choose **Watch**, then **Custom**, then **Releases**, to be notified of each release.

## Lab 8.6: Further work

Once the steps above are clear, continue with the [DevOps + LLM project with Docker, Kubernetes and vLLM](https://www.youtube.com/watch?v=cm2tZm8lGSg). For a 10-week deep dive into serving, benchmarking and optimizing one inference service, follow [Time to First Token](https://github.com/patchy631/time-to-first-token).

---

## Self-check

1. Data processing, training, inference, RL: what happens in each?
2. Training vs inference: which one runs once, and which one runs on every user request?
3. What is prefill? What is decode?
4. What is stored in the KV cache, and why does it grow?
5. Which phase is compute-bound and which is memory-bandwidth-bound?
6. vLLM vs SGLang vs TensorRT-LLM: what does each one focus on?
7. Name two model optimizations and two workload optimizations.
