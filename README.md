# DevOps + AI Infrastructure Roadmap [2027]

A layer-by-layer study plan for engineers who want to work in DevOps today and in AI infrastructure tomorrow.

Nine layers, from how your laptop runs a process all the way to how a GPU cluster serves a model. Every layer gives you something to **watch**, something to **read**, something to **play**, and something to **build**, plus a checklist so you always know where you are.

> 📺 **Video walkthrough:** _link coming soon_
> 🛠️ **Hands-on project:** [End-to-end DevOps + AIOps project](devops-aiops-project/) (microservices → Terraform → EKS → CI/CD → GitOps → Prometheus → AI agent)
> ✅ **Track your progress:** [PROGRESS.md](PROGRESS.md)

---

## Contents

- [Who this is for](#who-this-is-for)
- [How to use this repo](#how-to-use-this-repo)
- [How the roadmap is ordered](#how-the-roadmap-is-ordered)
- [The map](#the-map)
- [Layer 1: Systems and Hardware](#layer-1-systems-and-hardware)
- [Layer 2: Programming Languages](#layer-2-programming-languages)
- [Layer 3: Networking and the GPU Networking Stack](#layer-3-networking-and-the-gpu-networking-stack)
- [Layer 4: Databases and Storage](#layer-4-databases-and-storage)
- [Layer 5: Infrastructure as Code, Cloud and GitOps](#layer-5-infrastructure-as-code-cloud-and-gitops)
- [Layer 6: Containers, Kubernetes, Slurm and CI/CD](#layer-6-containers-kubernetes-slurm-and-cicd)
- [Layer 7: Security](#layer-7-security)
- [Layer 8: AI Infrastructure and Inference](#layer-8-ai-infrastructure-and-inference)
- [Layer 9: Observability](#layer-9-observability)
- [The Arcade: learn by playing](#the-arcade-learn-by-playing)
- [The DevOps + AIOps project](#the-devops--aiops-project)
- [Decision points](#decision-points)

---

## Who this is for

**You're in college or just starting out.** You want a DevOps job now and you want to grow into AI infrastructure. Go layer by layer. Do the **Foundations** of each layer properly. Treat the **AI layer** as an awareness pass: watch it, get the vocabulary, and don't panic when something goes over your head. Being aware of it is enough for now.

**You're already working in DevOps, cloud or SRE.** Skim the Foundations using each layer's self-check questions in the [lab folders](roadmap/). If you can answer them, move on. Spend your real time on the **AI layer** rows. That's the part that changes your career.

Either way, you don't need a GPU to start. Layers 1–7 run on a normal laptop. Layer 8 runs a small model on your laptop too.

---

## How to use this repo

Each layer in this README has the same shape:

- **Focus.** What this layer is really about, in one line.
- **Foundations.** The fundamentals. These haven't changed with AI.
- **The AI layer.** Where the same fundamentals meet GPUs, models and AI workloads.
- **Play.** Games and interactive challenges for the same topics.
- **You're done when.** One concrete thing you can do or explain.

Every row is tagged:

| Tag | Meaning |
|---|---|
| 📺 **watch** | A video. Most are free and under an hour. |
| 📖 **read** | Docs, a course or an article. |
| 🎮 **play** | A game or interactive challenge. Learn by breaking things. |
| 🛠️ **build** | You produce something: a script, a cluster, a dashboard. Don't skip these. |

Each layer also has a **lab folder** in [`roadmap/`](roadmap/) with laptop exercises (actual commands to run) and self-check questions.

**Time.** Plan for 1–2 hours a day. From scratch, the full roadmap is roughly 5–6 months. If you're already in DevOps and focusing on the AI layer, expect 2–3 months. These are rough guides, not deadlines.

---

## How the roadmap is ordered

**GPUs show up on day one.** Most roadmaps treat AI as the last chapter. Here, the GPU comes in at Layer 1 next to the CPU, and GPU networking sits right next to TCP/IP. You don't need to master any of it early, but you should never be surprised by it.

**Your laptop is your first lab.** Before you rent anything, dissect what you already have. Open Activity Monitor, run `top`, `ping`, `traceroute` and `dig`. You'll hit a lot of unknowns, and that's the point.

**Networking is the most important layer.** Every AI cluster runs on the same fundamentals: IP, DNS, TCP, load balancers. The GPU networking stack is built on top of them, not instead of them.

**Foundations haven't changed.** Processes, memory, subnets, SQL, containers. None of this is different with AI. What changed is what runs on top.

**Read the code, don't just write it.** AI coding agents will write a lot of your YAML and scripts. What makes you stand out is understanding what they generated, testing it, and knowing when it breaks. That's why Layer 2 asks you to compare your script with an agent's, and Layer 8 asks you to read a real inference codebase instead of research papers.

---

## The map

| # | Layer | Focus | Rough time | Lab |
|---|---|---|---|---|
| 1 | [Systems and Hardware](#layer-1-systems-and-hardware) | How an OS runs a process, and what CPUs, GPUs and memory actually do | 1–2 weeks | [lab](roadmap/01-systems-and-hardware/) |
| 2 | [Programming Languages](#layer-2-programming-languages) | Python for automation, C for how code meets hardware, CUDA as the bridge to GPUs | 2–3 weeks | [lab](roadmap/02-programming-languages/) |
| 3 | [Networking and the GPU Networking Stack](#layer-3-networking-and-the-gpu-networking-stack) | TCP/IP to RDMA and InfiniBand | 2–3 weeks | [lab](roadmap/03-networking/) |
| 4 | [Databases and Storage](#layer-4-databases-and-storage) | SQL basics, RAG and vector search, and why storage speed matters for AI | 1–2 weeks | [lab](roadmap/04-databases-and-storage/) |
| 5 | [IaC, Cloud and GitOps](#layer-5-infrastructure-as-code-cloud-and-gitops) | Terraform, one cloud provider, GPU instances, Git as the source of truth | 2–3 weeks | [lab](roadmap/05-iac-cloud-gitops/) |
| 6 | [Containers, Kubernetes, Slurm and CI/CD](#layer-6-containers-kubernetes-slurm-and-cicd) | From a container to a GPU pod, and the pipeline that ships it | 3–4 weeks | [lab](roadmap/06-containers-kubernetes-cicd/) |
| 7 | [Security](#layer-7-security) | Least privilege, container and Kubernetes security, GPU tenant isolation | 1–2 weeks | [lab](roadmap/07-security/) |
| 8 | [AI Infrastructure and Inference](#layer-8-ai-infrastructure-and-inference) | Workload types, prefill vs decode, KV cache, inference engines | 3–4 weeks | [lab](roadmap/08-ai-inference/) |
| 9 | [Observability](#layer-9-observability) | Metrics, logs, traces, GPU metrics, and inference metrics like TTFT | 1–2 weeks | [lab](roadmap/09-observability/) |

---

## Layer 1: Systems and Hardware

**Focus.** How a process starts, gets scheduled, runs out of memory, and where the hardware underneath it comes in.

### Foundations

| # | Step | Type | Resource |
|---|---|---|---|
| 1.1 | **Pick an OS.** Ideally one on the Linux kernel, like Ubuntu. Windows works too, with WSL. | 📖 read | [Install Ubuntu Desktop](https://ubuntu.com/tutorials/install-ubuntu-desktop) · [Install WSL on Windows](https://learn.microsoft.com/en-us/windows/wsl/install) |
| 1.2 | **How an OS works.** How a process starts, how it gets scheduled on a CPU, what happens when memory or disk runs out, and how user and file permissions work. | 📺 watch | [Operating System playlist (Neso Academy)](https://www.youtube.com/playlist?list=PLBlnK6fEyqRiVhbXDGLXDk_OQAeuVcp2O) |
| 1.3 | Hands-on Linux: processes, permissions, the filesystem. | 📖 read | [Linux Journey](https://labex.io/linuxjourney) |
| 1.4 | **Dissect your own laptop.** Open lots of Chrome tabs, watch Activity Monitor or Task Manager, run `top` and see what's eating what. | 🛠️ build | [Lab 1](roadmap/01-systems-and-hardware/) |

### The AI layer

| # | Step | Type | Resource |
|---|---|---|---|
| 1.5 | **Compute accelerators.** CPU = a few powerful cores for general logic. GPU = thousands of small cores running the same math in parallel, which is exactly what AI needs. TPUs and LPUs are built for even more specific AI work. Just know the difference. | 📺 watch | [CPU vs GPU, Simply Explained (TechPrep)](https://www.youtube.com/watch?v=Axd50ew4pco) |
| 1.6 | **Memory hierarchy.** Registers, cache, RAM, GPU memory, disk. A lot of AI performance comes down to how fast data moves between these layers. If you're in college, this is your computer architecture course. Pay attention this time. | 📺 watch | [Memory Hierarchy in Computer Architecture (Gate Smashers)](https://www.youtube.com/watch?v=zwovvWfkuSg) |
| 1.7 | Get a feel for the speed gap between cache, RAM, disk and network. | 🎮 play | [Latency Numbers Every Programmer Should Know (interactive)](https://colin-scott.github.io/personal_website/research/interactive_latency.html) |

**🎮 Play.** [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) (the classic Linux wargame) · [Linux Survival](https://linuxsurvival.com/) · [Terminus](https://web.mit.edu/mprat/Public/web/Terminus/Web/main.html) · [Command Challenge](https://cmdchallenge.com/) · [SadServers](https://sadservers.com/) (fix broken Linux servers)

**✅ You're done when** you can explain, in your own words, what happens between double-clicking an app and it running on a CPU core, and why a GPU would be the wrong tool for that same app.

---

## Layer 2: Programming Languages

**Focus.** You're not here to build big apps. You're here to automate, to deploy what others write, and to read what an AI agent writes for you.

### Foundations

| # | Step | Type | Resource |
|---|---|---|---|
| 2.1 | **Python for automation.** How a Python service is structured, what `requirements.txt` does, how virtual environments work, how dependencies are managed. A big part of your job is deploying it. | 📖 read | [Virtual environments and packages (Python docs)](https://docs.python.org/3/tutorial/venv.html) · [Automate the Boring Stuff with Python (free book)](https://automatetheboringstuff.com/) |
| 2.2 | **Automate a task you do by hand every week.** Rename files, check if a website is up, or remind yourself to drink water every 2 hours. | 🛠️ build | [Lab 2](roadmap/02-programming-languages/) |
| 2.3 | **Now ask an AI coding agent to write the same script, and compare the two.** What did it do better? What did it get wrong? | 🛠️ build | [AI Coding Agents Explained in 6 Minutes](https://www.youtube.com/watch?v=_jxReW52wwM) |
| 2.4 | **C, for how code runs on hardware.** Memory, pointers, how a program actually sits in RAM. You don't need to build apps here. | 📺 watch | [CS50: Introduction to Computer Science (Harvard, free)](https://pll.harvard.edu/course/cs50-introduction-computer-science) |

### The AI layer

| # | Step | Type | Resource |
|---|---|---|---|
| 2.5 | **CUDA.** The programming model for NVIDIA GPUs. You don't need to write production kernels. Knowing the basics explains why one model serves faster than another. C and Python are your entry point. | 📖 read | [CUDA Programming Guide (NVIDIA)](https://docs.nvidia.com/cuda/cuda-programming-guide/index.html) · [An Even Easier Introduction to CUDA](https://developer.nvidia.com/blog/even-easier-introduction-cuda/) |

### Optional: the platform side

Python and C/C++ dominate data processing, training and inference. If you want to stay on the backend and platform side, add one of these.

| # | Step | Type | Resource |
|---|---|---|---|
| 2.6 | **Go.** The language of the cloud-native world. Docker, Kubernetes and Terraform are all written in it. | 🎮 play | [A Tour of Go](https://go.dev/tour/) · [Go by Example](https://gobyexample.com/) |
| 2.7 | **Rust.** Getting attention for performance and memory safety. | 📖 read | [The Rust Book](https://doc.rust-lang.org/book/) · [Rustlings](https://github.com/rust-lang/rustlings) |
| 2.8 | Which language for which role. | 📺 watch | [Top 5 Programming Languages for High-Paying Jobs](https://www.youtube.com/watch?v=ClVSfU_b2UE) |

**🎮 Play.** [Exercism](https://exercism.org/) (free practice tracks for Python, Go, Rust, C) · [CheckiO](https://py.checkio.org/) (Python as a game) · [GPU Puzzles](https://github.com/srush/GPU-Puzzles) (learn CUDA thinking through puzzles, runs in Colab) · [LeetGPU](https://leetgpu.com/) (GPU programming challenges in your browser)

**✅ You're done when** one script of yours runs on a schedule, and you can point to a line in the agent's version and explain exactly what it does.

---

## Layer 3: Networking and the GPU Networking Stack

**Focus.** The most crucial layer. Nothing here changed with AI. Every AI cluster runs on these same fundamentals, plus a high-speed stack on top.

### Foundations

| # | Step | Type | Resource |
|---|---|---|---|
| 3.1 | **The basics.** TCP/IP model, IP addressing and subnets, how DNS works, TCP vs UDP, load balancers, nginx as a proxy, latency vs bandwidth, and what MTU means. | 📺 watch | [Learn Networking in 25 Minutes](https://www.youtube.com/watch?v=bEFAFHIahXk) · [What is MTU? (Cloudflare)](https://www.cloudflare.com/learning/network-layer/what-is-mtu/) |
| 3.2 | **Protocols.** HTTP and HTTPS with TLS, API styles (REST, gRPC, WebSockets), and SSH. | 📺 watch | [Complete APIs Crash Course in 14 Minutes](https://www.youtube.com/watch?v=UXA8MJUWUqU) · [What happens in a TLS handshake? (Cloudflare)](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/) |
| 3.3 | **BGP.** How routes are shared across networks, and inside a data center. | 📖 read | [What is BGP? (Cloudflare)](https://www.cloudflare.com/learning/security/glossary/what-is-bgp/) |
| 3.4 | **Use your laptop again.** `ping` and `traceroute` to see the hops, `dig` to watch DNS resolve, `curl` an API. Then open Wireshark and watch the packets when you load a page. | 🛠️ build | [Lab 3](roadmap/03-networking/) · [Wireshark](https://www.wireshark.org/) |

### The AI layer: the GPU networking stack

| # | Step | Type | Resource |
|---|---|---|---|
| 3.5 | **RDMA** (Remote Direct Memory Access). Moves data between servers with minimal CPU involvement. This one learning path gives you the full picture of the AI networking stack. | 📖 read | [NVIDIA AI Networking learning path](https://www.nvidia.com/en-us/learn/learning-paths/ai-networking/) (start with the free fundamentals courses) |
| 3.6 | **NVLink.** Connects GPUs to each other, inside a server and across many servers. | 📖 read | [NVLink and NVLink Switch (NVIDIA)](https://www.nvidia.com/en-us/data-center/nvlink/) |
| 3.7 | **RoCE and InfiniBand.** The high-speed interconnects AI supercomputers rely on. RoCE = RDMA over Converged Ethernet. | 📖 read | [RoCE explained (NVIDIA docs)](https://docs.nvidia.com/networking/display/ofed/rdma+over+converged+ethernet+(roce)) · InfiniBand Essentials, free in the [NVIDIA AI Networking path](https://www.nvidia.com/en-us/learn/learning-paths/ai-networking/) |

**🎮 Play.** [Mess With DNS](https://messwithdns.net/) (a real DNS playground) · [How DNS Works](https://dnsimple.com/comics/how-dns-works/) (a comic) · [Subnetting Practice](https://subnettingpractice.com/) · [iximiuz Labs](https://labs.iximiuz.com/) (hands-on networking and container challenges in the browser)

**✅ You're done when** you can follow one request from your browser to a server and name every hop and protocol on the way, and explain why GPU-to-GPU traffic wants to skip the CPU.

---

## Layer 4: Databases and Storage

**Focus.** You don't need to be a database admin. You need to deploy, scale, secure and back up the systems that AI apps read from.

### Foundations

| # | Step | Type | Resource |
|---|---|---|---|
| 4.1 | **Relational vs non-relational.** Basic SQL queries, indexes, primary and foreign keys, where SQL databases fit and where NoSQL shines. | 📺 watch | [CS50's Introduction to Databases with SQL (Harvard, free)](https://cs50.harvard.edu/sql/) |
| 4.2 | Practice queries in the browser. | 🎮 play | [SQLBolt](https://sqlbolt.com/) |

### The AI layer

| # | Step | Type | Resource |
|---|---|---|---|
| 4.3 | **RAG and vector search.** How AI retrieves documents and queries databases. For an infra engineer this means: deploy and scale it, manage access, monitor query performance, back it up. | 📖 read | [What is RAG? (AWS)](https://aws.amazon.com/what-is/retrieval-augmented-generation/) · [pgvector](https://github.com/pgvector/pgvector) (vector search inside Postgres) |
| 4.4 | **Text-to-SQL agents.** An agent that turns a question into a SQL query. Understand what it needs access to, and what it should never have access to. | 📖 read | [Lab 4](roadmap/04-databases-and-storage/) |
| 4.5 | **Storage layers: object, block, file.** These feed your AI workloads, and speed matters. Model loading time, training checkpoints and cache layers all depend on them. Pay extra attention here. | 📖 read | [Block vs file vs object storage (AWS)](https://aws.amazon.com/compare/the-difference-between-block-file-object-storage/) · [Cloud Storage Concepts (Intel, free with sign-up)](https://builders.intel.com/university/course/cloud-storage-concepts) |
| 4.6 | **Feel storage speed yourself.** Time how long a model takes to load cold vs warm. | 🛠️ build | [Lab 4](roadmap/04-databases-and-storage/) |

**🎮 Play.** [SQL Murder Mystery](https://mystery.knightlab.com/) (solve a crime with SQL) · [Lost at SQL](https://lost-at-sql.therobinlord.com/) · [SQLBolt](https://sqlbolt.com/)

**✅ You're done when** you can write a query with a `JOIN` and a `WHERE`, explain what an index costs you, and explain why a model takes longer to start the first time.

---

## Layer 5: Infrastructure as Code, Cloud and GitOps

**Focus.** The DevOps favorite. Infrastructure you can version, review and rebuild.

### Foundations

| # | Step | Type | Resource |
|---|---|---|---|
| 5.1 | **Terraform, properly.** State, modules, variables, and what happens when real infrastructure drifts away from your code. | 📺 watch | [Terraform Crash Course in 15 Minutes](https://www.youtube.com/watch?v=-MI00PM6m5Y) · [Terraform tutorials (HashiCorp)](https://developer.hashicorp.com/terraform/tutorials) |
| 5.2 | **Pick ONE cloud provider** (AWS, GCP, Azure or OCI) and learn the core services: compute, storage, databases, AI/ML, data analytics, DevOps. Do a practitioner-level course. The mental model carries across providers, so an interview at a company on a different cloud is fine. | 📺 watch | [AWS](https://www.youtube.com/watch?v=Kuy-pGuz02M) · [Google Cloud](https://www.youtube.com/watch?v=CTIJWijru9E) · [Azure](https://www.youtube.com/watch?v=liRgZeF6mbk) |
| 5.3 | Step-by-step cloud guidance, week by week. | 📖 read | [60DaysToCloud](https://github.com/vishakhasadhwani/60DaysToCloud) |
| 5.4 | Practitioner-level certification paths (the modules are worth it even if you skip the exam). | 📖 read | [AWS Cloud Practitioner](https://aws.amazon.com/certification/certified-cloud-practitioner/) · [Google Cloud Digital Leader](https://cloud.google.com/learn/certification/cloud-digital-leader) · [Azure Fundamentals (AZ-900)](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/) |

### The AI layer

| # | Step | Type | Resource |
|---|---|---|---|
| 5.5 | **GPU instances and managed Kubernetes.** How your cloud offers GPUs, and how its managed Kubernetes runs them. That's where a lot of AI workloads live. | 📖 read | [AWS accelerated computing instances](https://aws.amazon.com/ec2/instance-types/#Accelerated_Computing) · [GPUs in GKE](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/gpus) · [GPUs on AKS](https://learn.microsoft.com/en-us/azure/aks/use-nvidia-gpu) |
| 5.6 | **GitOps.** Git is the single source of truth, and tools like Argo CD and Flux CD keep your Kubernetes cluster in sync with the repo. Watch it now for the idea. Build it after Layer 6, since it needs Kubernetes and a CI pipeline. | 📺 watch | [GitOps Crash Course (Argo CD and Flux CD)](https://www.youtube.com/watch?v=xRIre6L_gAo) · [Argo CD docs](https://argo-cd.readthedocs.io/en/stable/) · [Flux docs](https://fluxcd.io/flux/) |

**🎮 Play.** [Learn Git Branching](https://learngitbranching.js.org/) (GitOps starts with Git) · [Oh My Git!](https://ohmygit.org/) (a Git card game)

**✅ You're done when** you've run `terraform plan`, `apply` and `destroy` on a real resource, changed it by hand in the console, and watched `plan` catch the drift.

---

## Layer 6: Containers, Kubernetes, Slurm and CI/CD

**Focus.** From one container on your laptop to a GPU pod on a cluster, and the pipeline that gets it there.

### Foundations

| # | Step | Type | Resource |
|---|---|---|---|
| 6.1 | **Containers.** Images and layers, multi-stage builds, and how Linux namespaces and cgroups isolate a process. This connects straight back to Layer 1. | 📺 watch | [Docker Crash Course for Beginners](https://www.youtube.com/watch?v=N0EUVY6EPcA) |
| 6.2 | Build a complete Docker project end to end. | 🛠️ build | [Complete Docker Project in One Shot (Part 2)](https://www.youtube.com/watch?v=M2fOJA6U5PE) |
| 6.3 | **Kubernetes basics.** Pods, namespaces, RBAC, services, controllers. Set up a local cluster with kind or minikube and practice everything there. | 📺 watch | [The Only Kubernetes Course You'll Ever Need (Part 1)](https://www.youtube.com/watch?v=H_a5DTKSEjY) · [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/) |
| 6.4 | **CI/CD.** Use GitHub Actions or GitLab CI to test your code, build and scan your image, and push it to a registry. Do this before you build GitOps (Layer 5). | 📺 watch | [CI/CD Crash Course (Jenkins, GitHub Actions, GitLab)](https://www.youtube.com/watch?v=ixNNyLcWXX8) · [GitHub Actions docs](https://docs.github.com/en/actions) |
| 6.5 | See the whole flow, from code to production. | 🛠️ build | [The DevOps + AIOps project](devops-aiops-project/) |

### The AI layer

| # | Step | Type | Resource |
|---|---|---|---|
| 6.6 | **GPUs in Kubernetes.** How GPUs are exposed to pods through device plugins, what the GPU Operator does, and how the scheduler decides where a GPU pod lands. | 📺 watch | [Kubernetes for AI: Zero to Hero (Part 2)](https://www.youtube.com/watch?v=N9utcNfbCPM) · [Schedule GPUs (Kubernetes docs)](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/) · [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html) |
| 6.7 | **Custom operators.** An operator is an extra controller Kubernetes doesn't know about by default. You create a custom resource, write a controller for it, and register it with the control plane. This extensibility is why Kubernetes runs so much AI infrastructure. | 📖 read | [Operator pattern (Kubernetes docs)](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) · [The Kubebuilder Book](https://book.kubebuilder.io/) |
| 6.8 | **Slurm (optional).** Schedules batch jobs on HPC and GPU clusters, common for large training jobs. Many organizations run both Slurm and Kubernetes, so know the difference. | 📖 read | [Slurm quick start](https://slurm.schedmd.com/quickstart.html) |

**🎮 Play.** [iximiuz Labs](https://labs.iximiuz.com/) (container and Kubernetes challenges) · [Killercoda](https://killercoda.com/) (free Kubernetes playgrounds in the browser) · [SadServers](https://sadservers.com/) (has broken Docker and Kubernetes scenarios too)

**✅ You're done when** a push to your repo builds an image, scans it, pushes it to a registry, and that image runs on your local kind cluster.

---

## Layer 7: Security

**Focus.** Security is a core part of an infra role. There are 60+ topics in this bucket. Focus on the ones you'll touch every day.

### Foundations

| # | Step | Type | Resource |
|---|---|---|---|
| 7.1 | **If you're in college, start here.** An introduction to information security. | 📺 watch | [CS50's Introduction to Cybersecurity (Harvard, free)](https://cs50.harvard.edu/cybersecurity/) |
| 7.2 | **The basics.** IAM and least privilege, secrets management, infrastructure and network segmentation. | 🎮 play | [The Big IAM Challenge](https://bigiamchallenge.com/) |
| 7.3 | **Container and Kubernetes security.** Scan images, don't run containers as root, RBAC, network policies, OPA admission controllers. Practice all of it on your local cluster. | 📺 watch | [Kubernetes Security Best Practices in 12 Minutes](https://www.youtube.com/watch?v=eJh6K_ntasU) · [Kubernetes security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/) · [Trivy](https://trivy.dev/) · [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/docs/) |
| 7.4 | **Already working?** The CKS (Certified Kubernetes Security Specialist) curriculum is a structured path. You don't need to take the exam. The modules are great on their own. | 📖 read | [CNCF exam curriculum (see CKS)](https://github.com/cncf/curriculum) |

### The AI layer

| # | Step | Type | Resource |
|---|---|---|---|
| 7.5 | **GPU sharing and tenant isolation.** Time-slicing and MIG (Multi-Instance GPU), and how to run multiple workloads on the same servers safely. | 📖 read | [Time-slicing GPUs in Kubernetes (NVIDIA)](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html) · [MIG user guide (NVIDIA)](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/) |

**🎮 Play.** [The Big IAM Challenge](https://bigiamchallenge.com/) · [EKS Cluster Games](https://eksclustergames.com/) · [K8s LAN Party](https://www.k8slanparty.com/) · [Kubernetes Goat](https://madhuakula.com/kubernetes-goat/) (an intentionally vulnerable cluster) · [flAWS](http://flaws.cloud/) (AWS security mistakes, as levels) · [picoCTF](https://picoctf.org/)

**✅ You're done when** your local cluster runs a pod as non-root, with a network policy that blocks traffic it doesn't need, and an image that passed a scan.

---

## Layer 8: AI Infrastructure and Inference

**Focus.** One of the forefront roles in AI. Inference is serving a frozen model: it was built during training, and now you're serving it to internal and external users.

| # | Step | Type | Resource |
|---|---|---|---|
| 8.1 | **The types of AI workloads.** Data processing, training, inference, reinforcement learning. What actually happens in each? This decides whether you go into training, data processing or inference. | 📖 read | [Training vs inference (NVIDIA blog)](https://blogs.nvidia.com/blog/difference-deep-learning-training-inference-ai/) |
| 8.2 | **The transformer, for infra people.** Prefill vs decode, what attention is, where the KV cache comes in and why it's needed. Engines like vLLM, SGLang and TensorRT-LLM, and who does what. Plus model and workload optimization strategies. | 📺 watch | [AI Inference Crash Course](https://www.youtube.com/watch?v=m9D__rxPOl4) |
| 8.3 | See a transformer run, step by step. | 🎮 play | [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) · [LLM Visualization (3D)](https://bbycroft.net/llm) |
| 8.4 | **Build a project.** Run a small model locally with Ollama. This shows you the whole workflow on your own laptop. | 🛠️ build | [Ollama quickstart](https://docs.ollama.com/quickstart) · [Lab 8](roadmap/08-ai-inference/) |
| 8.5 | Take it further: containers, Kubernetes and vLLM in one project. | 🛠️ build | [DevOps + LLM + AI Project with Docker, Kubernetes, vLLM](https://www.youtube.com/watch?v=cm2tZm8lGSg) · [5 AI Infrastructure Projects to Build](https://www.youtube.com/watch?v=CRYLJH-myKE) |
| 8.6 | **Read a codebase instead of research papers.** Codebases refresh more often than papers. Pick one, read it, and follow its pull requests every week. | 📖 read | [vLLM](https://github.com/vllm-project/vllm) · [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) · [Triton Inference Server](https://github.com/triton-inference-server/server) · [SGLang](https://github.com/sgl-project/sglang) · [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) |

**Want to go deeper on serving?** After this layer, [Time to First Token](https://github.com/patchy631/time-to-first-token) is a 10-week roadmap that takes one inference service all the way to a published benchmark.

**✅ You're done when** you can serve a model locally, send it a request with `curl`, and explain what happened during prefill and during decode.

---

## Layer 9: Observability

**Focus.** If you can't see it, you can't run it. Start with the basics, then learn what to watch on GPUs and on inference servers.

### Foundations

| # | Step | Type | Resource |
|---|---|---|---|
| 9.1 | **Metrics, logs, traces.** What each one is and what it looks like. | 📖 read | [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/) |
| 9.2 | **Prometheus and Grafana.** The default open-source stack. | 📖 read | [Prometheus: getting started](https://prometheus.io/docs/prometheus/latest/getting_started/) · [Grafana Play](https://play.grafana.org/) (live demo dashboards) |
| 9.3 | **The simplest project.** Launch a cloud instance, deploy a Prometheus server, and build a CPU and memory dashboard. | 🛠️ build | [Lab 9](roadmap/09-observability/) |

### The AI layer

| # | Step | Type | Resource |
|---|---|---|---|
| 9.4 | **GPU monitoring.** How GPU metrics are captured, what DCGM (Data Center GPU Manager) is, and how a Prometheus exporter works. | 📖 read | [DCGM Exporter (NVIDIA)](https://github.com/NVIDIA/dcgm-exporter) |
| 9.5 | **Inference metrics.** Time to first token (TTFT), time per output token, inter-token latency, throughput, requests per second. | 📖 read | [LLM inference benchmarking: fundamental concepts (NVIDIA)](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts/) |
| 9.6 | Put it together: Prometheus and Grafana on a real microservices app. | 🛠️ build | [The DevOps + AIOps project](devops-aiops-project/) |

**🎮 Play.** [Grafana Play](https://play.grafana.org/) · [SadServers](https://sadservers.com/) (debugging is half of observability)

**✅ You're done when** you have a dashboard you built yourself, and you can explain the difference between TTFT and inter-token latency to someone who has never heard either.

---

## The Arcade: learn by playing

Every game in this roadmap, in one place.

| Game | Layer | What you'll learn |
|---|---|---|
| [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | 1 | Linux commands, files and permissions, level by level |
| [Linux Survival](https://linuxsurvival.com/) | 1 | Linux basics in the browser |
| [Terminus](https://web.mit.edu/mprat/Public/web/Terminus/Web/main.html) | 1 | Moving around a terminal, as a text adventure |
| [Command Challenge](https://cmdchallenge.com/) | 1 | One-line shell challenges |
| [SadServers](https://sadservers.com/) | 1, 6, 9 | Fixing broken Linux, Docker and Kubernetes setups |
| [Latency Numbers (interactive)](https://colin-scott.github.io/personal_website/research/interactive_latency.html) | 1 | The speed gap between cache, RAM, disk and network |
| [Exercism](https://exercism.org/) | 2 | Python, Go, Rust and C practice with feedback |
| [CheckiO](https://py.checkio.org/) | 2 | Python as a game |
| [A Tour of Go](https://go.dev/tour/) | 2 | Go, interactively |
| [GPU Puzzles](https://github.com/srush/GPU-Puzzles) | 2 | Thinking in CUDA, through puzzles |
| [LeetGPU](https://leetgpu.com/) | 2 | GPU programming challenges in the browser |
| [Mess With DNS](https://messwithdns.net/) | 3 | Real DNS records, real lookups |
| [How DNS Works](https://dnsimple.com/comics/how-dns-works/) | 3 | DNS, as a comic |
| [Subnetting Practice](https://subnettingpractice.com/) | 3 | Subnets until they're boring |
| [iximiuz Labs](https://labs.iximiuz.com/) | 3, 6 | Networking, containers and Kubernetes challenges |
| [SQLBolt](https://sqlbolt.com/) | 4 | Interactive SQL lessons |
| [SQL Murder Mystery](https://mystery.knightlab.com/) | 4 | Solve a crime with SQL |
| [Lost at SQL](https://lost-at-sql.therobinlord.com/) | 4 | SQL as an adventure game |
| [Learn Git Branching](https://learngitbranching.js.org/) | 5 | Git, visually |
| [Oh My Git!](https://ohmygit.org/) | 5 | Git as a card game |
| [Killercoda](https://killercoda.com/) | 6 | Kubernetes playgrounds in the browser |
| [The Big IAM Challenge](https://bigiamchallenge.com/) | 7 | Cloud IAM misconfigurations |
| [EKS Cluster Games](https://eksclustergames.com/) | 7 | Kubernetes and EKS security |
| [K8s LAN Party](https://www.k8slanparty.com/) | 7 | Kubernetes network security |
| [Kubernetes Goat](https://madhuakula.com/kubernetes-goat/) | 7 | An intentionally vulnerable cluster to attack |
| [flAWS](http://flaws.cloud/) | 7 | Common AWS security mistakes |
| [picoCTF](https://picoctf.org/) | 7 | Beginner-friendly capture the flag |
| [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) | 8 | A transformer running in your browser |
| [LLM Visualization](https://bbycroft.net/llm) | 8 | An LLM in 3D, layer by layer |
| [Grafana Play](https://play.grafana.org/) | 9 | Real dashboards to click through |

---

## The DevOps + AIOps project

[`devops-aiops-project/`](devops-aiops-project/) is a full end-to-end project that touches most of this roadmap in one place: microservices on Docker, Terraform on AWS, Kubernetes on EKS, CI/CD with GitHub Actions, GitOps with Argo CD, Prometheus and Grafana, and an AIOps agent on AWS Bedrock.

It also includes **intentional issues**. AI makes building easier, but you grow by breaking systems, debugging them and fixing them.

| Part | Video |
|---|---|
| Introduction | [COMPLETE DevOps + AIOps End-To-End Project](https://www.youtube.com/watch?v=UBzYwNbFCKs) |
| Part 1 | [System Design Concepts Crash Course](https://www.youtube.com/watch?v=ihQQJuKHY7A) |
| Part 2 | [End-To-End Project Walkthrough](https://www.youtube.com/watch?v=GD4mVxHWwzM) |
| Part 3 | [COMPLETE DevOps Project Hands-On Demo](https://www.youtube.com/watch?v=abkv1MSk1lU) |
| Part 4 | [FULL AIOps Project, Step by Step](https://www.youtube.com/watch?v=WyLWj5MjzCE) |

---

## Decision points

Moments where following the order blindly is the wrong move.

| If | Then |
|---|---|
| Something in an AI layer goes over your head. | That's fine. Note the term, move on, and come back when it shows up again. Being aware of it is enough for now. |
| You already pass a layer's self-check questions. | Skip to its AI layer rows. Don't redo fundamentals for the sake of completeness. |
| You're stuck choosing a cloud provider. | Pick the one used by the job posts you want, or the one with the free tier you can access. The mental model transfers. |
| You hit GitOps in Layer 5 before you know Kubernetes. | Watch it for the concept, then build it after Layer 6. |
| You're tempted to read research papers in Layer 8. | Read a codebase and its pull requests first. It's more current and more practical. |
| An AI agent writes the code for you. | Good. Now read it, run it, break it, and fix it. That's the skill. |

---

## Track your progress

Fork this repo and tick the boxes in [PROGRESS.md](PROGRESS.md), or open a new issue in your fork using the **Roadmap progress** template so GitHub saves your checkboxes across devices.

Pick your starting point this weekend.

---

## More from the channel

- [DevOps + AI Complete Roadmap: Master DevOps and AI Infrastructure in 60 Days](https://www.youtube.com/watch?v=eew2ePnl5JI)
- [All DevOps Concepts Explained in 25 Minutes](https://www.youtube.com/watch?v=C4IAGERO3o8)
- [8 Cloud Infrastructure Layers Every Engineer Must Know](https://www.youtube.com/watch?v=PdOW4tV0UzI)
- [20+ Free Courses to Master Cloud, DevOps and AI](https://www.youtube.com/watch?v=SG1Lv12YUjU)

## Contributing

Found a broken link, a better free resource, or a great learning game? Open an issue or a pull request.

## Credits

Roadmap format inspired by [Time to First Token](https://github.com/patchy631/time-to-first-token). Every external course, game and doc linked here belongs to its creators.
