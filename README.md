# DevOps and AI Infrastructure Roadmap 2027

A layer-by-layer study plan for engineers who want to work in DevOps now and move into AI infrastructure next.

Nine layers, from how an operating system runs a process to how a GPU cluster serves a model. Each layer pairs the fundamentals that have not changed with the part that AI workloads added on top, and each one ends in something you build and can explain.

Most roadmaps put AI in the last chapter. This one introduces GPUs, GPU networking and model serving alongside the fundamentals they depend on, so that by the time you reach inference, nothing in the stack underneath it is new.

The companion video walks through the same nine layers. Link to be added on release.

---

## Who this is for

**If you are in college or early in your career**, work through the layers in order. Do the foundations properly. Treat the AI rows in each layer as an awareness pass: learn the vocabulary, note what you do not understand yet, and move on. Most of it will make sense the second time it comes up.

**If you already work in DevOps, cloud or SRE**, use the self-check questions in each [lab folder](roadmap/) to test the foundations quickly. Where you can answer them, skip ahead to the AI rows, which is where most of your time should go.

No GPU is needed. Layers 1 through 7 run on a normal laptop, and Layer 8 serves a small model on the same laptop.

## What you will have at the end

- A working understanding of how processes, memory, networks and storage behave, tested on your own machine
- A Python automation running on a schedule, and the habit of reviewing an AI agent's version of the same code
- Terraform-managed infrastructure on one cloud provider, with drift detection you have seen work
- A container image built, scanned and pushed by a CI pipeline, running on a local Kubernetes cluster
- A hardened version of that cluster: non-root pods, RBAC, network policies and admission control
- A model served locally, called over HTTP, with prefill and decode timings you measured yourself
- A Prometheus and Grafana dashboard you built, and the vocabulary for GPU and inference metrics
- One open-source inference project you follow every week

## Time commitment

| | |
|---|---|
| Session length | 1 to 2 hours |
| Starting from scratch | Roughly 5 to 6 months |
| Already working in DevOps, focusing on the AI rows | Roughly 2 to 3 months |
| Cost | Free resources throughout. Cloud work fits in free tiers if you destroy resources after each session |

These are estimates. The [checklist](PROGRESS.md) matters more than the calendar.

---

## How the roadmap is ordered

Five decisions shape the order.

**GPUs appear in Layer 1.** A CPU has a few powerful cores built for general logic. A GPU has thousands of small cores that run the same operation in parallel, which is what AI workloads need. Learning that distinction next to processes and memory, rather than months later, means every later topic has somewhere to attach.

**The laptop comes before the cloud.** Activity Monitor, `top`, `ping`, `traceroute` and `dig` show real processes and real packets for free. The cloud is introduced in Layer 5, once there is something worth running on it.

**Networking gets the most weight.** Every AI cluster still runs on IP, DNS, TCP and load balancers. The GPU networking stack (RDMA, NVLink, RoCE, InfiniBand) is built on top of those fundamentals, so it is placed directly after them rather than in a separate track.

**The fundamentals are unchanged.** Processes, subnets, SQL, containers and IAM work the same way they did before AI. What changed is the workload running on top. Each layer separates the two so you know which part is new.

**Reading code matters more than writing it.** AI coding agents now produce much of the YAML and scripting in this field. The durable skill is reading what they generate, testing it and knowing where it fails. Layer 2 compares your script with an agent's version, and Layer 8 replaces research papers with a production inference codebase.

---

## The roadmap

Each layer has a **focus**, a **deliverable**, a table of sessions split into foundations and the AI layer, a list of games and interactive practice, and a [lab folder](roadmap/) with commands to run and self-check questions.

Legend: *watch* is a video, *read* is documentation, a course or an article, *play* is a game or interactive challenge, and *build* produces something you keep.

| Layer | Topic | Lab |
|---|---|---|
| 1 | [Systems and hardware](#layer-1-systems-and-hardware) | [lab](roadmap/01-systems-and-hardware/) |
| 2 | [Programming languages](#layer-2-programming-languages) | [lab](roadmap/02-programming-languages/) |
| 3 | [Networking and the GPU networking stack](#layer-3-networking-and-the-gpu-networking-stack) | [lab](roadmap/03-networking/) |
| 4 | [Databases and storage](#layer-4-databases-and-storage) | [lab](roadmap/04-databases-and-storage/) |
| 5 | [Infrastructure as code, cloud and GitOps](#layer-5-infrastructure-as-code-cloud-and-gitops) | [lab](roadmap/05-iac-cloud-gitops/) |
| 6 | [Containers, Kubernetes, Slurm and CI/CD](#layer-6-containers-kubernetes-slurm-and-cicd) | [lab](roadmap/06-containers-kubernetes-cicd/) |
| 7 | [Security](#layer-7-security) | [lab](roadmap/07-security/) |
| 8 | [AI infrastructure and inference](#layer-8-ai-infrastructure-and-inference) | [lab](roadmap/08-ai-inference/) |
| 9 | [Observability](#layer-9-observability) | [lab](roadmap/09-observability/) |

---

### Layer 1: Systems and hardware

**Focus.** How a process starts, gets scheduled on a CPU, and behaves when memory or disk runs out, then the hardware underneath: CPUs, GPUs and the memory hierarchy.

**Deliverable.** A written explanation, in your own words, of what happens between launching an application and it running on a CPU core, and why a GPU would be the wrong processor for that same application.

**Foundations**

| Step | Session |
|---|---|
| 1.1 | *read* · Pick an operating system. One built on the Linux kernel, such as Ubuntu, is the most useful. Windows works through WSL. [Install Ubuntu Desktop](https://ubuntu.com/tutorials/install-ubuntu-desktop) or [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install). |
| 1.2 | *watch* · [Operating System playlist](https://www.youtube.com/playlist?list=PLBlnK6fEyqRiVhbXDGLXDk_OQAeuVcp2O) (Neso Academy). Process creation, CPU scheduling, memory management and what happens when resources run out. |
| 1.3 | *read* · [Linux Journey](https://labex.io/linuxjourney). Processes, file permissions and user permissions, hands-on. |
| 1.4 | *build* · Inspect your own laptop. Open many browser tabs, watch Activity Monitor or Task Manager, and run `top` to see what consumes CPU and memory. [Lab 1](roadmap/01-systems-and-hardware/). |

**AI layer**

| Step | Session |
|---|---|
| 1.5 | *watch* · [CPU vs GPU, Simply Explained](https://www.youtube.com/watch?v=Axd50ew4pco) (TechPrep). The difference between general-purpose cores and parallel cores, and where TPUs and LPUs fit. Understanding the distinction is enough at this stage. |
| 1.6 | *watch* · [Memory Hierarchy in Computer Architecture](https://www.youtube.com/watch?v=zwovvWfkuSg) (Gate Smashers). Registers, cache, RAM, GPU memory and disk. Much of AI performance depends on how quickly data moves between these levels. |
| 1.7 | *play* · [Latency Numbers Every Programmer Should Know](https://colin-scott.github.io/personal_website/research/interactive_latency.html). The gap between cache, RAM, disk and network, on an interactive timeline. |

**Practice.** [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/), [Linux Survival](https://linuxsurvival.com/), [Terminus](https://web.mit.edu/mprat/Public/web/Terminus/Web/main.html), [Command Challenge](https://cmdchallenge.com/), [SadServers](https://sadservers.com/).

---

### Layer 2: Programming languages

**Focus.** Python for automation and for understanding the services you deploy, C for how code meets memory, and CUDA as the bridge to GPUs. The goal is to read and run code confidently, not to build large applications.

**Deliverable.** A script of yours running on a schedule, and a written comparison with an AI agent's version of the same script.

**Foundations**

| Step | Session |
|---|---|
| 2.1 | *read* · [Virtual Environments and Packages](https://docs.python.org/3/tutorial/venv.html) (Python docs). How a Python service is laid out, what `requirements.txt` does and how dependencies are pinned, since deploying these services is much of the job. |
| 2.2 | *read* · [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/), free online. Use it alongside the next step. |
| 2.3 | *build* · Automate a task you do by hand every week: renaming files, checking whether a site is up, or a reminder every two hours. [Lab 2](roadmap/02-programming-languages/). |
| 2.4 | *build* · Ask an AI coding agent to write the same script, then compare the two line by line. [AI Coding Agents Explained in 6 Minutes](https://www.youtube.com/watch?v=_jxReW52wwM). |
| 2.5 | *watch* · [CS50: Introduction to Computer Science](https://pll.harvard.edu/course/cs50-introduction-computer-science) (Harvard, free). The C weeks cover memory, pointers and how a program sits in RAM. |

**AI layer**

| Step | Session |
|---|---|
| 2.6 | *read* · [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/index.html) (NVIDIA), starting with the programming model. [An Even Easier Introduction to CUDA](https://developer.nvidia.com/blog/even-easier-introduction-cuda/) is a shorter entry point. Writing kernels is not the goal. Knowing the model explains why one deployment serves faster than another. |

**Platform languages, optional**

| Step | Session |
|---|---|
| 2.7 | *play* · Go, the language Docker, Kubernetes and Terraform are written in. [A Tour of Go](https://go.dev/tour/), then [Go by Example](https://gobyexample.com/). |
| 2.8 | *read* · Rust, increasingly used where performance and memory safety matter. [The Rust Book](https://doc.rust-lang.org/book/) and [Rustlings](https://github.com/rust-lang/rustlings). |
| 2.9 | *watch* · [Top 5 Programming Languages for High-Paying Jobs](https://www.youtube.com/watch?v=ClVSfU_b2UE). Which language fits which role. |

**Practice.** [Exercism](https://exercism.org/), [CheckiO](https://py.checkio.org/), [GPU Puzzles](https://github.com/srush/GPU-Puzzles) (CUDA concepts as puzzles, runs in Colab), [LeetGPU](https://leetgpu.com/).

---

### Layer 3: Networking and the GPU networking stack

**Focus.** The most important layer. Every AI cluster runs on the same networking fundamentals as any other system, with a high-speed interconnect stack added on top.

**Deliverable.** A traced request from your browser to a server with every hop and protocol named, and an explanation of why GPU-to-GPU traffic is designed to bypass the CPU.

**Foundations**

| Step | Session |
|---|---|
| 3.1 | *watch* · [Learn Networking in 25 Minutes](https://www.youtube.com/watch?v=bEFAFHIahXk). The TCP/IP model, IP addressing and subnets, DNS, TCP vs UDP, load balancers, nginx as a proxy, and latency vs bandwidth. |
| 3.2 | *read* · [What is MTU?](https://www.cloudflare.com/learning/network-layer/what-is-mtu/) (Cloudflare). |
| 3.3 | *watch* · [Complete APIs Crash Course in 14 Minutes](https://www.youtube.com/watch?v=UXA8MJUWUqU). HTTP, REST, gRPC and WebSockets. |
| 3.4 | *read* · [What happens in a TLS handshake?](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/) and [What is BGP?](https://www.cloudflare.com/learning/security/glossary/what-is-bgp/) (Cloudflare). How HTTPS is secured, and how routes are shared between networks and inside a data center. |
| 3.5 | *build* · Use `ping` and `traceroute` to see the hops, `dig` to watch DNS resolve and `curl` to call an API, then capture the traffic in [Wireshark](https://www.wireshark.org/). [Lab 3](roadmap/03-networking/). |

**AI layer**

| Step | Session |
|---|---|
| 3.6 | *read* · [NVIDIA AI Networking learning path](https://www.nvidia.com/en-us/learn/learning-paths/ai-networking/), starting with the free fundamentals courses. RDMA (Remote Direct Memory Access) moves data between servers with minimal CPU involvement. |
| 3.7 | *read* · [NVLink and NVLink Switch](https://www.nvidia.com/en-us/data-center/nvlink/) (NVIDIA). How GPUs connect to each other within a server and across servers. |
| 3.8 | *read* · [RDMA over Converged Ethernet (RoCE)](https://docs.nvidia.com/networking/display/ofed/rdma+over+converged+ethernet+%28roce%29) (NVIDIA docs), then InfiniBand Essentials from the learning path above. The two interconnects AI supercomputers rely on. |

**Practice.** [Mess With DNS](https://messwithdns.net/), [How DNS Works](https://dnsimple.com/comics/how-dns-works/) (a comic), [Subnetting Practice](https://subnettingpractice.com/), [iximiuz Labs](https://labs.iximiuz.com/).

---

### Layer 4: Databases and storage

**Focus.** Enough database knowledge to deploy, scale, secure and back up the systems AI applications read from, and enough storage knowledge to understand why model loading and checkpoints are often limited by disk speed.

**Deliverable.** A query using `JOIN` and `WHERE`, a measured before-and-after for an index, and a timed cold vs warm model load.

**Foundations**

| Step | Session |
|---|---|
| 4.1 | *watch* · [CS50's Introduction to Databases with SQL](https://cs50.harvard.edu/sql/) (Harvard, free). Relational vs non-relational databases, SQL queries, indexes, primary and foreign keys. |
| 4.2 | *play* · [SQLBolt](https://sqlbolt.com/). Interactive SQL lessons to run alongside the course. |

**AI layer**

| Step | Session |
|---|---|
| 4.3 | *read* · [What is RAG?](https://aws.amazon.com/what-is/retrieval-augmented-generation/) (AWS) and [pgvector](https://github.com/pgvector/pgvector). How AI applications retrieve documents and query databases. For an infrastructure engineer, the work is deploying and scaling these systems, managing access, monitoring query performance and handling backups. |
| 4.4 | *build* · Text-to-SQL agents turn a question into a query. Work through what database access such an agent needs and what it must not have. [Lab 4](roadmap/04-databases-and-storage/). |
| 4.5 | *read* · [Block vs File vs Object Storage](https://aws.amazon.com/compare/the-difference-between-block-file-object-storage/) (AWS), then [Cloud Storage Concepts](https://builders.intel.com/university/course/cloud-storage-concepts) (Intel, free with sign-up). These layers determine model loading time, checkpoint speed and cache behavior, so this step deserves extra time. |
| 4.6 | *build* · Time a model load from disk, then again from memory. [Lab 4](roadmap/04-databases-and-storage/). |

**Practice.** [SQL Murder Mystery](https://mystery.knightlab.com/), [Lost at SQL](https://lost-at-sql.therobinlord.com/), [SQLBolt](https://sqlbolt.com/).

---

### Layer 5: Infrastructure as code, cloud and GitOps

**Focus.** Infrastructure that can be versioned, reviewed and rebuilt, on one cloud provider, with Git as the source of truth.

**Deliverable.** A real cloud resource created with Terraform, changed by hand in the console, and the drift caught by `terraform plan`.

**Foundations**

| Step | Session |
|---|---|
| 5.1 | *watch* · [Terraform Crash Course in 15 Minutes](https://www.youtube.com/watch?v=-MI00PM6m5Y), then the [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials) (HashiCorp). State, modules, variables, and what happens when real infrastructure drifts from the code. |
| 5.2 | *watch* · Pick one cloud provider and learn its core services: compute, storage, databases, AI/ML, data analytics and DevOps. [AWS](https://www.youtube.com/watch?v=Kuy-pGuz02M), [Google Cloud](https://www.youtube.com/watch?v=CTIJWijru9E) or [Azure](https://www.youtube.com/watch?v=liRgZeF6mbk). The mental model transfers between providers, so the choice matters less than finishing it. |
| 5.3 | *read* · [60DaysToCloud](https://github.com/vishakhasadhwani/60DaysToCloud). A week-by-week guide to the cloud fundamentals. |
| 5.4 | *read* · A practitioner-level course for your provider: [AWS Cloud Practitioner](https://aws.amazon.com/certification/certified-cloud-practitioner/), [Google Cloud Digital Leader](https://cloud.google.com/learn/certification/cloud-digital-leader) or [Azure Fundamentals](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/). The modules are useful without taking the exam. |

**AI layer**

| Step | Session |
|---|---|
| 5.5 | *read* · How your provider offers GPUs, and how its managed Kubernetes runs them, since that is where most AI workloads operate. [AWS accelerated computing instances](https://aws.amazon.com/ec2/instance-types/#Accelerated_Computing), [GPUs in GKE](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/gpus), [GPUs on AKS](https://learn.microsoft.com/en-us/azure/aks/use-nvidia-gpu). |
| 5.6 | *watch* · [GitOps Crash Course](https://www.youtube.com/watch?v=xRIre6L_gAo), with the [Argo CD](https://argo-cd.readthedocs.io/en/stable/) and [Flux](https://fluxcd.io/flux/) docs. Git becomes the single source of truth and the cluster syncs to it. Watch now for the concept. Build it after Layer 6, because it needs Kubernetes and a CI pipeline. |

**Practice.** [Learn Git Branching](https://learngitbranching.js.org/), [Oh My Git!](https://ohmygit.org/).

---

### Layer 6: Containers, Kubernetes, Slurm and CI/CD

**Focus.** From a single container to a GPU-scheduled pod, and the pipeline that builds and ships it.

**Deliverable.** A push to your repository that builds an image, scans it, pushes it to a registry, and runs on a local kind cluster.

**Foundations**

| Step | Session |
|---|---|
| 6.1 | *watch* · [Docker Crash Course for Beginners](https://www.youtube.com/watch?v=N0EUVY6EPcA). Images and layers, multi-stage builds, and how Linux namespaces and cgroups isolate a process, which connects back to Layer 1. |
| 6.2 | *build* · [Complete Docker Project in One Shot](https://www.youtube.com/watch?v=M2fOJA6U5PE). The container lifecycle end to end. |
| 6.3 | *watch* · [Kubernetes for DevOps and AI, Part 1](https://www.youtube.com/watch?v=H_a5DTKSEjY), with a local cluster from the [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/). Pods, namespaces, RBAC, services and controllers, practiced on your laptop. |
| 6.4 | *watch* · [CI/CD Crash Course](https://www.youtube.com/watch?v=ixNNyLcWXX8) and the [GitHub Actions docs](https://docs.github.com/en/actions). Test the code, build and scan the image, push it to a registry. This comes before building GitOps from Layer 5. |
| 6.5 | *build* · The [DevOps and AIOps project](devops-aiops-project/) in this repository, for the full flow from code to production. |

**AI layer**

| Step | Session |
|---|---|
| 6.6 | *watch* · [Kubernetes for AI, Part 2](https://www.youtube.com/watch?v=N9utcNfbCPM), then [Schedule GPUs](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/) (Kubernetes docs) and the [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html). How device plugins expose GPUs to pods, what the GPU Operator installs, and how the scheduler places a GPU pod. |
| 6.7 | *read* · [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) (Kubernetes docs) and [The Kubebuilder Book](https://book.kubebuilder.io/). An operator is a controller for a custom resource that Kubernetes does not know about by default. This extensibility is a large part of why Kubernetes runs so much AI infrastructure. |
| 6.8 | *read, optional* · [Slurm quick start](https://slurm.schedmd.com/quickstart.html). Slurm schedules batch jobs on HPC and GPU clusters and is common for large training runs. Many organizations run both Slurm and Kubernetes. |

**Practice.** [iximiuz Labs](https://labs.iximiuz.com/), [Killercoda](https://killercoda.com/), [SadServers](https://sadservers.com/) (includes Docker and Kubernetes scenarios).

---

### Layer 7: Security

**Focus.** The security work an infrastructure engineer does every day. The field has more than sixty topics. This layer covers the ones that come up in practice.

**Deliverable.** A pod on your local cluster running as non-root, behind a network policy that blocks traffic it does not need, from an image that passed a scan.

**Foundations**

| Step | Session |
|---|---|
| 7.1 | *watch* · [CS50's Introduction to Cybersecurity](https://cs50.harvard.edu/cybersecurity/) (Harvard, free). The starting point if you are in college. |
| 7.2 | *play* · [The Big IAM Challenge](https://bigiamchallenge.com/). IAM, least privilege and secrets, learned by exploiting misconfigured policies. |
| 7.3 | *watch* · [Kubernetes Security Best Practices in 12 Minutes](https://www.youtube.com/watch?v=eJh6K_ntasU), then the [Kubernetes security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/), [Trivy](https://trivy.dev/) and [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/docs/). Image scanning, non-root containers, RBAC, network policies and admission control, all practiced on the local cluster. |
| 7.4 | *read* · [CNCF exam curriculum](https://github.com/cncf/curriculum), CKS section. The Certified Kubernetes Security Specialist outline is a structured path. The modules are useful without taking the exam. |

**AI layer**

| Step | Session |
|---|---|
| 7.5 | *read* · [Time-slicing GPUs in Kubernetes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html) and the [MIG user guide](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/) (NVIDIA). How multiple workloads share one GPU, and which method actually isolates tenants from each other. |

**Practice.** [The Big IAM Challenge](https://bigiamchallenge.com/), [EKS Cluster Games](https://eksclustergames.com/), [K8s LAN Party](https://www.k8slanparty.com/), [Kubernetes Goat](https://madhuakula.com/kubernetes-goat/), [flAWS](http://flaws.cloud/), [picoCTF](https://picoctf.org/).

---

### Layer 8: AI infrastructure and inference

**Focus.** What AI workloads are, and how inference serves a trained model to users. The model's weights are fixed after training. Inference is the part that runs on every request.

**Deliverable.** A model served on your laptop, called with `curl`, with prefill and decode timings measured and explained.

| Step | Session |
|---|---|
| 8.1 | *read* · [What's the Difference Between Deep Learning Training and Inference?](https://blogs.nvidia.com/blog/difference-deep-learning-training-inference-ai/) (NVIDIA). Data processing, training, inference and reinforcement learning, and what happens in each. This decides which path you pursue. |
| 8.2 | *watch* · [AI Inference Crash Course](https://www.youtube.com/watch?v=m9D__rxPOl4). The transformer from an infrastructure view: prefill and decode, attention, the KV cache and why it exists, the roles of vLLM, SGLang and TensorRT-LLM, and model and workload optimization strategies. |
| 8.3 | *play* · [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) and [LLM Visualization](https://bbycroft.net/llm). A transformer running step by step in the browser. |
| 8.4 | *build* · Serve a small model locally with the [Ollama quickstart](https://docs.ollama.com/quickstart), call it over HTTP and time each phase. [Lab 8](roadmap/08-ai-inference/). |
| 8.5 | *build* · [DevOps, LLM and AI Project with Docker, Kubernetes and vLLM](https://www.youtube.com/watch?v=cm2tZm8lGSg), then [5 AI Infrastructure Projects to Build](https://www.youtube.com/watch?v=CRYLJH-myKE). |
| 8.6 | *read* · Choose one production inference codebase and follow its merged pull requests every week: [vLLM](https://github.com/vllm-project/vllm), [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo), [Triton Inference Server](https://github.com/triton-inference-server/server), [SGLang](https://github.com/sgl-project/sglang) or [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM). Codebases change faster than papers and show what is actually deployed. |

After this layer, [Time to First Token](https://github.com/patchy631/time-to-first-token) is a 10-week roadmap that takes a single inference service through deployment, load testing, optimization and a published benchmark.

---

### Layer 9: Observability

**Focus.** Metrics, logs and traces for any service, then the specific signals for GPUs and inference servers.

**Deliverable.** A CPU and memory dashboard you built, and a clear explanation of the difference between time to first token and inter-token latency.

**Foundations**

| Step | Session |
|---|---|
| 9.1 | *read* · [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/). What metrics, logs and traces are and what each one looks like. |
| 9.2 | *read* · [Prometheus: getting started](https://prometheus.io/docs/prometheus/latest/getting_started/), with [Grafana Play](https://play.grafana.org/) for live example dashboards. |
| 9.3 | *build* · Launch a small cloud instance, run Prometheus and node exporter, and build a CPU and memory dashboard. [Lab 9](roadmap/09-observability/). |

**AI layer**

| Step | Session |
|---|---|
| 9.4 | *read* · [DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter) (NVIDIA). How GPU metrics are collected by Data Center GPU Manager and exposed to Prometheus. |
| 9.5 | *read* · [LLM Inference Benchmarking: Fundamental Concepts](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts/) (NVIDIA). Time to first token, time per output token, inter-token latency, throughput and requests per second. |
| 9.6 | *build* · The monitoring stage of the [DevOps and AIOps project](devops-aiops-project/): Prometheus, a ServiceMonitor and a Grafana dashboard for microservices on Kubernetes. |

**Practice.** [Grafana Play](https://play.grafana.org/), [SadServers](https://sadservers.com/).

---

## The DevOps and AIOps project

[`devops-aiops-project/`](devops-aiops-project/) is an end-to-end project that covers much of this roadmap in one system: microservices on Docker, Terraform on AWS, Kubernetes on EKS, CI/CD with GitHub Actions, GitOps with Argo CD, Prometheus and Grafana, and an AIOps agent on AWS Bedrock.

The repository includes intentional issues. Finding and fixing them is part of the exercise.

| Part | Video |
|---|---|
| Introduction | [Complete DevOps and AIOps End-to-End Project](https://www.youtube.com/watch?v=UBzYwNbFCKs) |
| Part 1 | [System Design Concepts Crash Course](https://www.youtube.com/watch?v=ihQQJuKHY7A) |
| Part 2 | [End-to-End Project Walkthrough](https://www.youtube.com/watch?v=GD4mVxHWwzM) |
| Part 3 | [Hands-On Project Demo](https://www.youtube.com/watch?v=abkv1MSk1lU) |
| Part 4 | [AIOps Project, Step by Step](https://www.youtube.com/watch?v=WyLWj5MjzCE) |

---

## Tracking your progress

**A checklist file.** Fork the repository and tick the boxes in [PROGRESS.md](PROGRESS.md). Your commit history becomes the record.

**A GitHub issue.** In your fork, open a new issue from the **Roadmap progress** template. GitHub stores checkbox state on your account, so it works across devices and keeps a dated history of when you finished each layer.

## Decision points

Moments where following the order strictly is the wrong move.

| If | Then |
|---|---|
| An AI row goes over your head on the first pass. | Note the term and continue. It will come up again in a later layer with more context. |
| You can answer a layer's self-check questions already. | Skip to that layer's AI rows. |
| You cannot decide on a cloud provider. | Choose the one that appears most in the job postings you want, or the one whose free tier you can access. The concepts transfer. |
| You reach GitOps in Layer 5 without Kubernetes. | Watch it for the concept and build it after Layer 6. |
| Layer 8 tempts you toward research papers. | Read a production codebase and its pull requests first. Papers make more sense once you have seen the implementation. |
| An AI agent writes the code for you. | Read it, run it, change one input and see what breaks before you rely on it. |

---

## Games and interactive practice

Every game and interactive tool in the roadmap, by layer.

| Resource | Layer | What it covers |
|---|---|---|
| [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | 1 | Linux commands, files and permissions, one level at a time |
| [Linux Survival](https://linuxsurvival.com/) | 1 | Linux basics in the browser |
| [Terminus](https://web.mit.edu/mprat/Public/web/Terminus/Web/main.html) | 1 | Terminal navigation as a text adventure |
| [Command Challenge](https://cmdchallenge.com/) | 1 | One-line shell problems |
| [SadServers](https://sadservers.com/) | 1, 6, 9 | Troubleshooting broken Linux, Docker and Kubernetes setups |
| [Latency Numbers](https://colin-scott.github.io/personal_website/research/interactive_latency.html) | 1 | Relative speed of cache, RAM, disk and network |
| [Exercism](https://exercism.org/) | 2 | Python, Go, Rust and C exercises with feedback |
| [CheckiO](https://py.checkio.org/) | 2 | Python puzzles |
| [A Tour of Go](https://go.dev/tour/) | 2 | Interactive Go introduction |
| [GPU Puzzles](https://github.com/srush/GPU-Puzzles) | 2 | CUDA programming concepts as puzzles |
| [LeetGPU](https://leetgpu.com/) | 2 | GPU programming problems in the browser |
| [Mess With DNS](https://messwithdns.net/) | 3 | Creating and resolving real DNS records |
| [How DNS Works](https://dnsimple.com/comics/how-dns-works/) | 3 | DNS resolution as a comic |
| [Subnetting Practice](https://subnettingpractice.com/) | 3 | Subnet calculation drills |
| [iximiuz Labs](https://labs.iximiuz.com/) | 3, 6 | Networking, container and Kubernetes challenges |
| [SQLBolt](https://sqlbolt.com/) | 4 | Interactive SQL lessons |
| [SQL Murder Mystery](https://mystery.knightlab.com/) | 4 | SQL queries to solve a case |
| [Lost at SQL](https://lost-at-sql.therobinlord.com/) | 4 | SQL as an adventure game |
| [Learn Git Branching](https://learngitbranching.js.org/) | 5 | Visual Git branching and rebasing |
| [Oh My Git!](https://ohmygit.org/) | 5 | Git as a card game |
| [Killercoda](https://killercoda.com/) | 6 | Kubernetes playgrounds in the browser |
| [The Big IAM Challenge](https://bigiamchallenge.com/) | 7 | AWS IAM misconfigurations |
| [EKS Cluster Games](https://eksclustergames.com/) | 7 | Kubernetes and EKS security scenarios |
| [K8s LAN Party](https://www.k8slanparty.com/) | 7 | Kubernetes network security scenarios |
| [Kubernetes Goat](https://madhuakula.com/kubernetes-goat/) | 7 | An intentionally vulnerable cluster |
| [flAWS](http://flaws.cloud/) | 7 | Common AWS security mistakes, in levels |
| [picoCTF](https://picoctf.org/) | 7 | Beginner capture-the-flag challenges |
| [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) | 8 | A transformer running in the browser |
| [LLM Visualization](https://bbycroft.net/llm) | 8 | A 3D walkthrough of an LLM's layers |
| [Grafana Play](https://play.grafana.org/) | 9 | Live example dashboards |

---

## Reference

### Crash courses from this channel

| Topic | Video |
|---|---|
| Networking | [Learn Networking in 25 Minutes](https://www.youtube.com/watch?v=bEFAFHIahXk) |
| APIs | [Complete APIs Crash Course](https://www.youtube.com/watch?v=UXA8MJUWUqU) |
| Terraform | [Terraform Crash Course](https://www.youtube.com/watch?v=-MI00PM6m5Y) |
| Docker | [Docker Crash Course](https://www.youtube.com/watch?v=N0EUVY6EPcA) and [Docker Project](https://www.youtube.com/watch?v=M2fOJA6U5PE) |
| Kubernetes | [Part 1](https://www.youtube.com/watch?v=H_a5DTKSEjY) and [Part 2, for AI](https://www.youtube.com/watch?v=N9utcNfbCPM) |
| CI/CD | [CI/CD Crash Course](https://www.youtube.com/watch?v=ixNNyLcWXX8) |
| GitOps | [GitOps Crash Course](https://www.youtube.com/watch?v=xRIre6L_gAo) |
| Kubernetes security | [Kubernetes Security Best Practices](https://www.youtube.com/watch?v=eJh6K_ntasU) |
| AI inference | [AI Inference Crash Course](https://www.youtube.com/watch?v=m9D__rxPOl4) |
| DevOps overview | [All DevOps Concepts Explained in 25 Minutes](https://www.youtube.com/watch?v=C4IAGERO3o8) |
| Cloud layers | [8 Cloud Infrastructure Layers](https://www.youtube.com/watch?v=PdOW4tV0UzI) |
| Free courses | [20+ Free Courses for Cloud, DevOps and AI](https://www.youtube.com/watch?v=SG1Lv12YUjU) |
| 60-day plan | [DevOps and AI Roadmap in 60 Days](https://www.youtube.com/watch?v=eew2ePnl5JI) |

### Free courses

- [CS50: Introduction to Computer Science](https://pll.harvard.edu/course/cs50-introduction-computer-science), Harvard. C, memory and the fundamentals behind Layers 1 and 2.
- [CS50's Introduction to Databases with SQL](https://cs50.harvard.edu/sql/), Harvard. Layer 4.
- [CS50's Introduction to Cybersecurity](https://cs50.harvard.edu/cybersecurity/), Harvard. Layer 7.
- [NVIDIA AI Networking learning path](https://www.nvidia.com/en-us/learn/learning-paths/ai-networking/). Layer 3.

### Inference projects to follow

| Project | Focus |
|---|---|
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput serving engine |
| [SGLang](https://github.com/sgl-project/sglang) | Serving engine with prefix reuse |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | Optimized inference on NVIDIA GPUs |
| [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) | Distributed inference serving |
| [Triton Inference Server](https://github.com/triton-inference-server/server) | Multi-framework model serving |

---

## Notes on the sources

Every resource here is free, apart from optional certification exams. Where a course needs an account, the entry says so.

A few things to keep in mind:

- Videos from this channel are paired with official documentation for the same topic, so you can read instead of watch.
- Cloud consoles, GPU instance names and prices change often. Learn the method from the material and confirm details in your provider's current docs.
- Inference engines release frequently. If a documentation link has moved, search the exact page title rather than editing the URL.
- The games and challenges are run by third parties. A few require a free account, and availability can change.

## Contributing

Corrections and additions are welcome, particularly:

- Broken or moved links
- Free resources that cover a step better than the current one
- Games or interactive tools for layers that have few of them

Open an issue or a pull request.

## Credits

The format of this roadmap is inspired by [Time to First Token](https://github.com/patchy631/time-to-first-token). Every external course, game and document linked here belongs to its creators.
