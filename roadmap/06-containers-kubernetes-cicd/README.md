# Lab 6: Containers, Kubernetes, Slurm and CI/CD

← [Lab 5](../05-iac-cloud-gitops/) · [Back to the roadmap](../../README.md#layer-6-containers-kubernetes-slurm-and-cicd) · Next: [Lab 7 →](../07-security/)

**Goal.** Containerize your Layer 2 script, run it on a local Kubernetes cluster, and ship it with a pipeline.

---

## Lab 6.1: Containerize your Layer 2 script

```dockerfile
# Dockerfile, multi-stage
FROM python:3.12 AS build
WORKDIR /app
COPY requirements.txt .
RUN pip install --prefix=/install -r requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=build /install /usr/local
COPY . .
USER 1000
CMD ["python", "check.py"]
```

```bash
docker build -t uptime-checker:v1 .
docker images uptime-checker      # note the size
docker history uptime-checker:v1  # every layer, and what made it
docker run --rm uptime-checker:v1
```

Try a single-stage build with `python:3.12` and compare the image size.

## Lab 6.2: A container is just a process

```bash
docker run -d --name sleeper alpine sleep 1000
docker top sleeper                 # the process, from the host's view
docker exec sleeper ps             # the same process, from inside: it thinks it's PID 1
docker run --rm --memory=50m alpine sh -c 'cat /sys/fs/cgroup/memory.max'   # a cgroup limit
docker rm -f sleeper
```

This is Layer 1 again: namespaces decide what a process can **see**, cgroups decide what it can **use**.

## Lab 6.3: A local cluster

```bash
kind create cluster --name lab
kubectl get nodes
kind load docker-image uptime-checker:v1 --name lab
kubectl create deployment checker --image=uptime-checker:v1
kubectl get pods -w
kubectl logs deploy/checker
```

If your script runs once and exits, you'll see `CrashLoopBackOff`. That's your first Kubernetes lesson: a Deployment expects a process that keeps running. Either add a loop (`while True: check(); time.sleep(300)`) and rebuild, or run it as a `CronJob` instead (`kubectl create cronjob checker --image=uptime-checker:v1 --schedule="*/5 * * * *"`).

```bash
kubectl scale deploy/checker --replicas=3
kubectl delete pod -l app=checker --wait=false && kubectl get pods -w   # watch the controller recreate them
```

## Lab 6.4: Namespaces, services and RBAC

```bash
kubectl create namespace team-a
kubectl create deployment web --image=nginx -n team-a
kubectl expose deployment web --port=80 -n team-a
kubectl run tmp --rm -it --image=busybox -n team-a -- wget -qO- web     # service discovery by name
kubectl create serviceaccount viewer -n team-a
kubectl create rolebinding viewer-bind --clusterrole=view --serviceaccount=team-a:viewer -n team-a
kubectl auth can-i delete pods -n team-a --as=system:serviceaccount:team-a:viewer   # no
kubectl auth can-i get pods   -n team-a --as=system:serviceaccount:team-a:viewer   # yes
```

## Lab 6.5: A pipeline

In your fork, add `.github/workflows/build.yml` that, on every push:

1. Builds your image.
2. Scans it with [Trivy](https://trivy.dev/) and fails on critical vulnerabilities.
3. Pushes it to GitHub Container Registry (`ghcr.io`).

Then pull that image into your kind cluster. For a complete real-world version, see the pipeline in [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) used by the [DevOps + AIOps project](../../devops-aiops-project/).

## Lab 6.6: GPUs in Kubernetes, without a GPU

You can't schedule a real GPU on kind, but you can read exactly how it would work:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-test
spec:
  containers:
  - name: cuda
    image: nvidia/cuda:12.4.1-base-ubuntu22.04
    command: ["nvidia-smi"]
    resources:
      limits:
        nvidia.com/gpu: 1
```

```bash
kubectl apply -f gpu-test.yaml
kubectl describe pod gpu-test     # read the scheduling event
```

It stays `Pending`. Answer: why? Which component would add `nvidia.com/gpu` to a node? (Device plugin, usually installed by the GPU Operator.)

## Lab 6.7: Slurm vs Kubernetes, on paper

| | Kubernetes | Slurm |
|---|---|---|
| Built for | | |
| Unit of work | | |
| Typical AI workload | | |
| Scheduling style | | |

---

## Self-check

1. What's in an image layer, and why does instruction order in a Dockerfile matter?
2. Why use a multi-stage build?
3. Namespaces vs cgroups?
4. Pod vs Deployment vs Service?
5. What does a controller do?
6. How does a pod get a GPU?
7. What is an operator, and what's a custom resource?
8. When would you pick Slurm over Kubernetes?
9. What are the stages of a CI pipeline for a container?
