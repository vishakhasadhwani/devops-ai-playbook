---
name: Roadmap progress
about: Track your way through the DevOps + AI Infrastructure roadmap. Open this in your own fork.
title: 'Roadmap progress: [your name or handle]'
labels: progress
---

Tick sessions as you finish them. GitHub saves checkbox state to your account, so this works across every device you sign in from.

Started on:
Track: ☐ Starting out  ☐ Already in DevOps, focusing on the AI layer

---

### Layer 1: Systems and Hardware

**Foundations**

- [ ] 1.1 Pick an OS (read)
- [ ] 1.2 How an OS works (watch)
- [ ] 1.3 Hands-on Linux: processes, permissions, the filesystem (read)
- [ ] 1.4 Dissect your own laptop (build)

**The AI layer**

- [ ] 1.5 Compute accelerators (watch)
- [ ] 1.6 Memory hierarchy (watch)
- [ ] 1.7 Get a feel for the speed gap between cache, RAM, disk and network (play)
- [ ] 🧪 [Lab 1](https://github.com/vishakhasadhwani/devops-ai-playbook/blob/main/roadmap/01-systems-and-hardware/) done and self-check answered
- [ ] ✅ Done when: you can explain, in your own words, what happens between double-clicking an app and it running on a CPU core, and why a GPU would be the wrong tool for that same app.

### Layer 2: Programming Languages

**Foundations**

- [ ] 2.1 Python for automation (read)
- [ ] 2.2 Automate a task you do by hand every week (build)
- [ ] 2.3 Compare your script with an AI agent's version (build)
- [ ] 2.4 C, for how code runs on hardware (watch)

**The AI layer**

- [ ] 2.5 CUDA (read)

**Optional: the platform side**

- [ ] 2.6 Go (play)
- [ ] 2.7 Rust (read)
- [ ] 2.8 Which language for which role (watch)
- [ ] 🧪 [Lab 2](https://github.com/vishakhasadhwani/devops-ai-playbook/blob/main/roadmap/02-programming-languages/) done and self-check answered
- [ ] ✅ Done when: one script of yours runs on a schedule, and you can point to a line in the agent's version and explain exactly what it does.

### Layer 3: Networking and the GPU Networking Stack

**Foundations**

- [ ] 3.1 The basics (watch)
- [ ] 3.2 Protocols (watch)
- [ ] 3.3 BGP (read)
- [ ] 3.4 Laptop lab: ping, traceroute, dig, curl, Wireshark (build)

**The AI layer: the GPU networking stack**

- [ ] 3.5 RDMA (read)
- [ ] 3.6 NVLink (read)
- [ ] 3.7 RoCE and InfiniBand (read)
- [ ] 🧪 [Lab 3](https://github.com/vishakhasadhwani/devops-ai-playbook/blob/main/roadmap/03-networking/) done and self-check answered
- [ ] ✅ Done when: you can follow one request from your browser to a server and name every hop and protocol on the way, and explain why GPU-to-GPU traffic wants to skip the CPU.

### Layer 4: Databases and Storage

**Foundations**

- [ ] 4.1 Relational vs non-relational (watch)
- [ ] 4.2 Practice queries in the browser (play)

**The AI layer**

- [ ] 4.3 RAG and vector search (read)
- [ ] 4.4 Text-to-SQL agents (read)
- [ ] 4.5 Storage layers: object, block, file (read)
- [ ] 4.6 Feel storage speed yourself (build)
- [ ] 🧪 [Lab 4](https://github.com/vishakhasadhwani/devops-ai-playbook/blob/main/roadmap/04-databases-and-storage/) done and self-check answered
- [ ] ✅ Done when: you can write a query with a `JOIN` and a `WHERE`, explain what an index costs you, and explain why a model takes longer to start the first time.

### Layer 5: Infrastructure as Code, Cloud and GitOps

**Foundations**

- [ ] 5.1 Terraform, properly (watch)
- [ ] 5.2 Pick ONE cloud provider (watch)
- [ ] 5.3 Step-by-step cloud guidance, week by week (read)
- [ ] 5.4 Practitioner-level course for your cloud (read)

**The AI layer**

- [ ] 5.5 GPU instances and managed Kubernetes (read)
- [ ] 5.6 GitOps (watch)
- [ ] 🧪 [Lab 5](https://github.com/vishakhasadhwani/devops-ai-playbook/blob/main/roadmap/05-iac-cloud-gitops/) done and self-check answered
- [ ] ✅ Done when: you've run `terraform plan`, `apply` and `destroy` on a real resource, changed it by hand in the console, and watched `plan` catch the drift.

### Layer 6: Containers, Kubernetes, Slurm and CI/CD

**Foundations**

- [ ] 6.1 Containers (watch)
- [ ] 6.2 Build a complete Docker project end to end (build)
- [ ] 6.3 Kubernetes basics (watch)
- [ ] 6.4 CI/CD (watch)
- [ ] 6.5 See the whole flow, from code to production (build)

**The AI layer**

- [ ] 6.6 GPUs in Kubernetes (watch)
- [ ] 6.7 Custom operators (read)
- [ ] 6.8 Slurm (optional) (read)
- [ ] 🧪 [Lab 6](https://github.com/vishakhasadhwani/devops-ai-playbook/blob/main/roadmap/06-containers-kubernetes-cicd/) done and self-check answered
- [ ] ✅ Done when: a push to your repo builds an image, scans it, pushes it to a registry, and that image runs on your local kind cluster.

### Layer 7: Security

**Foundations**

- [ ] 7.1 Intro to information security (watch)
- [ ] 7.2 IAM, least privilege, secrets, segmentation (play)
- [ ] 7.3 Container and Kubernetes security (watch)
- [ ] 7.4 CKS curriculum modules (read)

**The AI layer**

- [ ] 7.5 GPU sharing and tenant isolation (read)
- [ ] 🧪 [Lab 7](https://github.com/vishakhasadhwani/devops-ai-playbook/blob/main/roadmap/07-security/) done and self-check answered
- [ ] ✅ Done when: your local cluster runs a pod as non-root, with a network policy that blocks traffic it doesn't need, and an image that passed a scan.

### Layer 8: AI Infrastructure and Inference
- [ ] 8.1 The types of AI workloads (read)
- [ ] 8.2 The transformer, for infra people (watch)
- [ ] 8.3 See a transformer run, step by step (play)
- [ ] 8.4 Run a small model locally with Ollama (build)
- [ ] 8.5 Take it further: containers, Kubernetes and vLLM in one project (build)
- [ ] 8.6 Pick one inference codebase and follow its PRs (read)
- [ ] 🧪 [Lab 8](https://github.com/vishakhasadhwani/devops-ai-playbook/blob/main/roadmap/08-ai-inference/) done and self-check answered
- [ ] ✅ Done when: you can serve a model locally, send it a request with `curl`, and explain what happened during prefill and during decode.

### Layer 9: Observability

**Foundations**

- [ ] 9.1 Metrics, logs, traces (read)
- [ ] 9.2 Prometheus and Grafana (read)
- [ ] 9.3 Build a CPU and memory dashboard (build)

**The AI layer**

- [ ] 9.4 GPU monitoring (read)
- [ ] 9.5 Inference metrics (read)
- [ ] 9.6 Put it together: Prometheus and Grafana on a real microservices app (build)
- [ ] 🧪 [Lab 9](https://github.com/vishakhasadhwani/devops-ai-playbook/blob/main/roadmap/09-observability/) done and self-check answered
- [ ] ✅ Done when: you have a dashboard you built yourself, and you can explain the difference between TTFT and inter-token latency to someone who has never heard either.

---

### Habits to keep after the roadmap

- [ ] Following one open-source AI inference project weekly (vLLM, Dynamo, Triton or SGLang)
- [ ] Reading the code my AI agent writes before I run it
- [ ] Finished the [DevOps + AIOps project](https://github.com/vishakhasadhwani/devops-ai-playbook/blob/main/devops-aiops-project/), including the intentional issues

When you finish, share what you built and tag me so I can see it.
