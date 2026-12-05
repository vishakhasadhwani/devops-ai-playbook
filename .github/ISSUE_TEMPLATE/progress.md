---
name: Roadmap progress
about: Track your way through the DevOps and AI Infrastructure roadmap. Open this in your own fork.
title: 'Roadmap progress: [your name or handle]'
labels: progress
---

Tick steps as you finish them. GitHub saves checkbox state to your account, so this works across every device you sign in from.

Started on:

Track: starting out / already in DevOps, focusing on the AI rows

### Layer 1: Systems and hardware
- [ ] 1.1 Pick an operating system
- [ ] 1.2 Operating system playlist
- [ ] 1.3 Linux Journey
- [ ] 1.4 Inspect your own laptop
- [ ] 1.5 CPU vs GPU
- [ ] 1.6 Memory hierarchy
- [ ] 1.7 Latency numbers
- [ ] Lab 1 and self-check
- [ ] Deliverable: explain what happens between launching an application and it running on a CPU core

### Layer 2: Programming languages
- [ ] 2.1 Python virtual environments and packages
- [ ] 2.2 Automate the Boring Stuff
- [ ] 2.3 Automate a weekly task
- [ ] 2.4 Compare your script with an AI agent's version
- [ ] 2.5 CS50, the C weeks
- [ ] 2.6 CUDA programming model
- [ ] 2.7 Go (optional)
- [ ] 2.8 Rust (optional)
- [ ] 2.9 Languages by role (optional)
- [ ] Lab 2 and self-check
- [ ] Deliverable: a scheduled script and a written comparison with the agent's version

### Layer 3: Networking and the GPU networking stack
- [ ] 3.1 Networking crash course
- [ ] 3.2 MTU
- [ ] 3.3 APIs crash course
- [ ] 3.4 TLS handshake and BGP
- [ ] 3.5 ping, traceroute, dig, curl and Wireshark
- [ ] 3.6 RDMA, NVIDIA AI Networking path
- [ ] 3.7 NVLink
- [ ] 3.8 RoCE and InfiniBand
- [ ] Lab 3 and self-check
- [ ] Deliverable: a traced request with every hop and protocol named

### Layer 4: Databases and storage
- [ ] 4.1 CS50 SQL
- [ ] 4.2 SQLBolt
- [ ] 4.3 RAG and vector search
- [ ] 4.4 Text-to-SQL access design
- [ ] 4.5 Block, file and object storage
- [ ] 4.6 Cold vs warm model load
- [ ] Lab 4 and self-check
- [ ] Deliverable: a JOIN query, an index before-and-after, and a timed model load

### Layer 5: Infrastructure as code, cloud and GitOps
- [ ] 5.1 Terraform
- [ ] 5.2 One cloud provider's core services
- [ ] 5.3 60DaysToCloud
- [ ] 5.4 Practitioner-level course
- [ ] 5.5 GPU instances and managed Kubernetes
- [ ] 5.6 GitOps (build after Layer 6)
- [ ] Lab 5 and self-check
- [ ] Deliverable: drift created by hand and caught by `terraform plan`

### Layer 6: Containers, Kubernetes, Slurm and CI/CD
- [ ] 6.1 Docker crash course
- [ ] 6.2 Docker project
- [ ] 6.3 Kubernetes Part 1 on a kind cluster
- [ ] 6.4 CI/CD crash course
- [ ] 6.5 DevOps and AIOps project
- [ ] 6.6 GPUs in Kubernetes
- [ ] 6.7 Operators and custom resources
- [ ] 6.8 Slurm (optional)
- [ ] Lab 6 and self-check
- [ ] Deliverable: an image built, scanned and pushed by CI, running on kind

### Layer 7: Security
- [ ] 7.1 CS50 Cybersecurity
- [ ] 7.2 The Big IAM Challenge
- [ ] 7.3 Container and Kubernetes security
- [ ] 7.4 CKS curriculum
- [ ] 7.5 GPU time-slicing and MIG
- [ ] Lab 7 and self-check
- [ ] Deliverable: a non-root pod behind a network policy, from a scanned image

### Layer 8: AI infrastructure and inference
- [ ] 8.1 Training vs inference
- [ ] 8.2 AI inference crash course
- [ ] 8.3 Transformer Explainer and LLM Visualization
- [ ] 8.4 Serve a model with Ollama
- [ ] 8.5 vLLM project on Docker and Kubernetes
- [ ] 8.6 Follow one inference codebase
- [ ] Lab 8 and self-check
- [ ] Deliverable: prefill and decode timings measured and explained

### Layer 9: Observability
- [ ] 9.1 Metrics, logs and traces
- [ ] 9.2 Prometheus and Grafana
- [ ] 9.3 CPU and memory dashboard
- [ ] 9.4 DCGM exporter
- [ ] 9.5 Inference benchmarking metrics
- [ ] 9.6 Monitoring stage of the DevOps and AIOps project
- [ ] Lab 9 and self-check
- [ ] Deliverable: your own dashboard, and TTFT vs inter-token latency explained

### Habits to keep
- [ ] Reviewing an inference project's merged pull requests weekly
- [ ] Reading code an AI agent generates before running it
- [ ] Intentional issues in the DevOps and AIOps project found and fixed
