# Lab 5: Infrastructure as Code, Cloud and GitOps

Previous: [Lab 4](../04-databases-and-storage/) · [Roadmap](../../README.md#layer-5-infrastructure-as-code-cloud-and-gitops) · Next: [Lab 6](../06-containers-kubernetes-cicd/)

**Goal.** Create real infrastructure from code, break it on purpose, and watch Terraform catch you.

> **Cost.** Use your provider's free tier, set a billing alert before you start, and run `terraform destroy` at the end of every session.

---

## Lab 5.1: Terraform with a local provider

A local provider lets you learn the workflow without a cloud account:

```hcl
# main.tf
terraform {
  required_providers {
    local = { source = "hashicorp/local" }
  }
}

variable "greeting" {
  default = "hello from terraform"
}

resource "local_file" "note" {
  filename = "${path.module}/note.txt"
  content  = var.greeting
}
```

```bash
terraform init
terraform plan
terraform apply
cat note.txt
```

## Lab 5.2: Create drift

```bash
echo "someone edited this by hand" > note.txt
terraform plan        # Terraform notices the real thing no longer matches the code
terraform apply       # and puts it back
terraform destroy
```

Now open `terraform.tfstate`. That file is how Terraform remembers what it created. Answer: why should state never live on one person's laptop in a team?

## Lab 5.3: Your first real cloud resource

In the cloud you picked, write Terraform for one small VM (or a storage bucket if you want zero compute cost). Then:

1. `apply` it.
2. Change a tag or label **in the web console**.
3. `plan` again and read the drift.
4. `destroy` it.

[60DaysToCloud](https://github.com/vishakhasadhwani/60DaysToCloud) walks through the cloud basics week by week.

## Lab 5.4: Make it a module

Move your VM code into `modules/vm/` with `variables.tf` and `outputs.tf`, and call it twice from `main.tf` with different names. This is how platform teams package reusable infrastructure.

## Lab 5.5: Find the GPUs

In your cloud's console or CLI, list the GPU instance types available in your region. Note:
- The GPU model and how many per instance.
- The hourly price.
- Whether your account has GPU quota at all (most new accounts have zero by default).

## Lab 5.6: GitOps (do this after Layer 6)

On your kind cluster from Layer 6:

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Point an Argo CD Application at a folder of manifests in your fork. Change the replica count in Git, push, and watch the cluster follow. Then change it with `kubectl` and watch Argo CD flag it as out of sync.

---

## Self-check

1. What is Terraform state, and where should it live in a team?
2. What is drift, and how do you detect it?
3. Module vs resource: what's the difference?
4. Name your cloud's service for: VMs, object storage, managed Kubernetes, managed Postgres.
5. How does your cloud offer GPUs, and what is GPU quota?
6. CI/CD vs GitOps: who pushes changes to the cluster in each?
