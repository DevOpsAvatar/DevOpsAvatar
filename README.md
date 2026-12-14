# Hi, I'm Dennis Chigozirim 👋

**Cloud/DevOps Engineer.** I'm teaching myself the craft through hands-on projects, and I write up every one of them: what I built, what broke, and what I learned.

[🌐 Portfolio](https://devopsavatar.github.io) · [📖 Chatbot platform docs](https://devopsavatar.github.io/chatbot-ai-docs/) · [🆕 Version 2 notes](https://devopsavatar.github.io/chatbot-ai-docs/v2.html) · [💼 LinkedIn](https://www.linkedin.com/in/chigozirim-dennis-243ba237b/) · [📁 Cloud projects](https://github.com/DevOpsAvatar/cloud-architecture-projects-AWS-Azure-GCP) · [🧪 Lab](https://github.com/DevOpsAvatar/lab)

> ### 🆕 Latest: AI chatbot platform, **version 2** (December 2026)
> I rebuilt my AWS chatbot platform to fix what version 1 could not prove, then retried the drills with pass criteria written down in advance. **Ada** now has sign-in, per-user memory and a live model; the pipeline has a health gate with automatic rollback; Kyverno refuses unsigned images; staging has its own database. Nine drills: seven passed (one only after a fix), two are partly proven, and the reports say what was not proven.
> [Read the version 2 notes](https://devopsavatar.github.io/chatbot-ai-docs/v2.html) · [Drills and pass criteria](https://github.com/DevOpsAvatar/chatbot-ai-project/blob/main/docs/09-v2-build-day.md) · [Version 1 notes](https://devopsavatar.github.io/chatbot-ai-docs/)

---

## 🛠️ What I've built so far

| Project | What it shows | Tools |
| --- | --- | --- |
| [AI chatbot platform, version 2: retry the drills and fix the gaps](https://github.com/DevOpsAvatar/chatbot-ai-project) | **Featured, newest.** Rebuilt the platform on AWS after version 1 left drills unproven. Ada, the chatbot, got sign-in, per-user memory and a free live model. The pipeline got a post-deploy health gate with automatic rollback, Kyverno now refuses images not signed by my pipeline, the app uses a rows-only database login, and staging has its own database and cache. Nine drills with pass criteria fixed in advance found real defects: an audit-log alarm that matched nothing and a rollback step that could never have run. | Terraform, Amazon EKS, ArgoCD, Kyverno, Cluster Autoscaler, GitHub Actions, cosign, RDS, CloudWatch, k6, FastAPI |
| [AI chatbot platform on AWS: build, secure, break and fix (version 1)](https://github.com/DevOpsAvatar/chatbot-ai-project) | Built a production-style platform for an AI chatbot with Terraform: a VPC with public, private and data subnets, EKS, CloudFront and WAF in front of an ALB, Multi-AZ PostgreSQL and a Valkey cache. A GitHub Actions pipeline scans, tests, signs and promotes one image through dev, staging and prod with ArgoCD GitOps. I then ran five break/fix drills and wrote up each one, including where the evidence did not prove my claim. | Terraform, AWS (EKS, VPC, RDS, CloudFront, WAF, Secrets Manager), Kubernetes, ArgoCD, GitHub Actions, Trivy, Gitleaks, cosign, Prometheus, Grafana, k6 |
| [VPC with public and private subnets using Terraform](https://github.com/DevOpsAvatar/cloud-architecture-projects-AWS-Azure-GCP/tree/main/vpc-with-public-and-private-subnets) | Defined a VPC with an internet gateway, public and private subnets, route tables, network ACLs and a security group in Terraform, applied it, then destroyed all 11 resources with one command. | Terraform, HCL, AWS VPC, AWS CLI |
| [Deploy a backend with Kubernetes](https://github.com/DevOpsAvatar/cloud-architecture-projects-AWS-Azure-GCP/tree/main/deploy-backend-with-kubernetes) | Applied Deployment and Service manifests with `kubectl` to run a Flask backend on EKS, then verified in the EKS console that the pods pulled the image from ECR and started cleanly. | Kubernetes, kubectl, Amazon EKS, ECR, Docker, IAM |
| [Create Kubernetes manifests](https://github.com/DevOpsAvatar/cloud-architecture-projects-AWS-Azure-GCP/tree/main/create-kubernetes-manifests) | Wrote Deployment and Service manifests that run a Flask backend from Amazon ECR on EKS and route traffic to its pods with a NodePort Service. | Kubernetes, YAML manifests, Amazon EKS, ECR, Docker |
| [Set up a Kubernetes deployment on EKS](https://github.com/DevOpsAvatar/cloud-architecture-projects-AWS-Azure-GCP/tree/main/set-up-kubernetes-deployment) | Created a three-node EKS cluster, built a Docker image of a Flask backend, and pushed it to Amazon ECR so the cluster can pull it. | Amazon EKS, ECR, Docker, Flask, eksctl, kubectl |
| [Launch a Kubernetes cluster on Amazon EKS](https://github.com/DevOpsAvatar/cloud-architecture-projects-AWS-Azure-GCP/tree/main/launch-a-kubernetes-cluster) | Created a managed cluster with `eksctl`, tracked it in CloudFormation, granted access with an IAM access entry, and watched the node group replace deleted nodes on its own. | Amazon EKS, eksctl, CloudFormation, IAM, EC2 |
| [Host a website on Amazon S3](https://github.com/DevOpsAvatar/cloud-architecture-projects-AWS-Azure-GCP/tree/main/aws-host-a-website-on-s3) | Hosted a static site on S3, diagnosed a 403 Forbidden error, and fixed it by changing access permissions. | Amazon S3, static website hosting, ACLs |

More are on the way. I add each one as soon as I finish it.

---

## 🧰 Tools and skills

| Area | What I work with |
| --- | --- |
| Cloud | AWS (EC2, S3, VPC, EKS, ECR, RDS, ElastiCache, IAM, Secrets Manager, CloudFront, WAF, ALB, SNS, EventBridge, CloudWatch, Budgets, CloudFormation), Azure and GCP basics |
| Containers and orchestration | Kubernetes (Kustomize, HPA, Cluster Autoscaler, PodDisruptionBudgets, NetworkPolicies, RBAC, Pod Security, Kyverno), Docker, kind, kubectl, eksctl, Kubebuilder |
| Scripting | Bash, Python |
| CI/CD and GitOps | GitHub Actions (OIDC to AWS, environment approvals), ArgoCD, External Secrets, Dependabot, Jenkins (learning) |
| Infrastructure as code | Terraform (modules, S3 remote state with locking), CloudFormation |
| DevSecOps | Gitleaks, Trivy, pip-audit, SBOM (CycloneDX), cosign image signing, AWS WAF, EKS audit-log alarms, least-privilege IAM, SonarQube and OWASP ZAP (wired in, still learning) |
| Observability and reliability | Prometheus, Grafana, Alertmanager, Slack and email alerts, k6 load testing, failure drills (node loss, RDS failover, OOMKilled pods) |
| Application and data | Python, FastAPI, PostgreSQL, Valkey (Redis-compatible) |
| Where I'm heading | Automated staging gates, service mesh, MLOps pipelines |

---

## 🏅 Badges

<a href="https://www.credly.com/badges/7b38863d-0ec8-4153-b35d-7744be24d97c/public_url"><img src="badges/lfs101-introduction-to-linux.png" alt="Introduction to Linux (LFS101) badge from The Linux Foundation" width="150" align="left"></a>

**Introduction to Linux (LFS101)**, The Linux Foundation. I completed this course to build my foundation in Linux system administration. [Verify the badge on Credly](https://www.credly.com/badges/7b38863d-0ec8-4153-b35d-7744be24d97c/public_url).

<br clear="left">

---

## 🎯 What I'm working on now

- Finishing the **version 2** write-ups for my AI chatbot platform on AWS (voiceover walkthrough next)
- Learning **GitHub Actions** CI/CD pipelines and **GitOps**
- Going deeper into **Kubernetes**, including operators and admission webhooks
- Going deeper with **Terraform**: modules and remote state with an S3 backend
- Building a Linux and Bash scripting foundation
- Working toward **MLOps**: packaging and deploying machine learning workflows

---

## 💡 How I work

- **Build it, break it, write it up.** Every project gets a README with the problems I hit and how I fixed them.
- **Clean up after myself.** I delete cloud resources when I'm done so I don't run up costs.
- **Show progress in public.** My repos and portfolio are the record of how I'm improving.

---

## 📫 Let's connect

I'm open to learning opportunities, collaboration and conversations with people working in DevOps and cloud. The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/chigozirim-dennis-243ba237b/).
