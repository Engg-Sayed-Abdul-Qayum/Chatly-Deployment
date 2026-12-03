<div align="center">

# 🚀 Chatly Deployment — Jenkins, Amazon ECR & Kubernetes

**Automated image validation, health-tested rolling deployments and Kubernetes release verification.**

![Kubernetes](https://img.shields.io/badge/Kubernetes-kind-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white) ![Amazon ECR](https://img.shields.io/badge/Registry-Amazon%20ECR-FF9900?style=flat-square&logo=amazonaws&logoColor=white) ![Docker](https://img.shields.io/badge/Containers-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

![Chatly Deployment banner](docs/assets/chatly-deployment-hero-4k.jpg)

**[CI Jenkinsfile](Jenkins/CI/Jenkinsfile) · [CD Jenkinsfile](Jenkins/CD/Jenkinsfile) · [Kubernetes manifests](Kubernetes) · [kind configuration](Cluster/kind-cluster.yml)**

</div>

## 🧭 Project overview

- **Purpose:** Deploy the Chatly messaging application from **private Amazon ECR** into **Kubernetes-in-Docker (kind)** on an EC2 host.
- **CI:** Validate the Jenkins agent, authenticate with AWS, identify an ECR image digest, and pull and inspect the image.
- **CD:** Test the container, check its health, update the Kubernetes Deployment and verify the rollout, service and external access.
- **Recovery:** Attempt rollback to the previous healthy, digest-pinned image when eligible and deployment fails.
- **Scope:** This repository contains **deployment automation**; application source code and Docker image publishing are maintained separately.

## 🏗️ Architecture

![Chatly Kubernetes deployment architecture](docs/assets/deployment-architecture-4k.png)

- **Cluster:** `kind-chatly` context; 1 control-plane node + 2 worker nodes (configured in `Cluster/kind-cluster.yml`).
- **Namespace:** `chatly-development` isolates the application's Kubernetes resources.
- **Deployment:** `chatly-deployment` runs **3 replicas** using **RollingUpdate** (`maxSurge: 1`, `maxUnavailable: 0`).
- **Service:** `chatly-service` routes **port 80 → pod port 4000** using **NodePort 30090**.
- **Host mapping:** kind maps **EC2 host port 9090 → control-plane container port 30090**.
- **Health:** `/health` is checked by startup, readiness and liveness probes.

## 🔄 Animated CI → CD → Kubernetes workflow

![Animated Chatly deployment workflow](docs/assets/deployment-workflow.gif)

- **CI:** Environment diagnostics → Docker check → AWS/ECR login → newest pushed image digest → Docker pull.
- **CI success → CD:** Configure the downstream trigger **in Jenkins**; neither file explicitly defines the handoff.
- **CD:** Inspect image → run temporary test container → call `/health` → validate cluster → refresh `ecr-secret`.
- **Deploy:** Capture previous image → patch Kubernetes Deployment with digest-pinned image → wait for rollout.
- **Verify:** Ready EndpointSlices → internal `/health` → host `http://localhost:9090/health` → summary.
- **On failure:** Conditional rollback; check the Jenkins console for the actual outcome.

### ✅ Jenkins CI — ECR image preparation

**Source:** [`Jenkins/CI/Jenkinsfile`](Jenkins/CI/Jenkinsfile) · **Agent:** `Jenkins-Slave-k8s`

1. **Server Basic Information:** Host, operating system, network, CPU, memory, disk.
2. **Docker Validation:** Confirm Docker CLI and daemon availability.
3. **AWS CLI and ECR Login:** Verify AWS identity and authenticate Docker to ECR.
4. **Check Latest ECR Image:** Select the **most recently pushed** ECR image digest.
5. **Pull Latest AWS ECR Image:** Download digest-specific image and inspect it.

**Result:** Verified local Docker image on the Jenkins agent; this CI file does **not** build an image from application source.

### 🚢 Jenkins CD — Kubernetes delivery

**Source:** [`Jenkins/CD/Jenkinsfile`](Jenkins/CD/Jenkinsfile) · **Agent:** `Jenkins-Slave-k8s`

- **1–4 | Prepare:** Initialize variables, verify tools, resolve the digest associated with the **`latest` tag**, inspect local Docker image.
- **5–6 | Smoke test:** Start temporary container and verify its `/health` endpoint.
- **7–9 | Check cluster:** Validate Kubernetes resources, create/update `ecr-secret`, capture previous image.
- **10–11 | Deploy:** Patch image and pull secret; wait for rolling update completion.
- **12–14 | Verify:** Check service endpoints, internal service health and host port `9090`.
- **15 | Report:** Print deployed image, namespace, service and resource status.
- **Failure handler:** Roll back only when a different, previously healthy digest-pinned image is available.

> **Image-selection note:** CI chooses the **newest pushed image**, while CD chooses the digest behind **`:latest`**. These may differ; the CD image must already be available locally on the agent.

## 🧱 Kubernetes manifests

| File | Role |
|---|---|
| [`Cluster/kind-cluster.yml`](Cluster/kind-cluster.yml) | Defines the 3-node kind cluster and `9090:30090` mapping. |
| [`Kubernetes/name-space.yml`](Kubernetes/name-space.yml) | Creates `chatly-development`. |
| [`Kubernetes/deployment.yml`](Kubernetes/deployment.yml) | Three replicas, resource limits, probes, image pull secret and rolling updates. |
| [`Kubernetes/service.yml`](Kubernetes/service.yml) | NodePort service forwarding traffic to container port 4000. |
| [`Slave/cmd.txt`](Slave/cmd.txt) | Jenkins controller-to-agent SSH and tool setup notes. |
| [`kubectl-cmd.txt`](kubectl-cmd.txt) | Operational commands for cluster, pods, ECR authentication and rollout checks. |

## ⚡ Getting started

```bash
# 1. Create the kind cluster (Docker and kind required)
kind create cluster --config Cluster/kind-cluster.yml

# 2. Create namespace
kubectl --context kind-chatly apply -f Kubernetes/name-space.yml

# 3. Configure private ECR credentials (requires AWS CLI permissions)
kubectl --context kind-chatly create secret docker-registry ecr-secret \
  --docker-server=533220666977.dkr.ecr.us-east-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region us-east-1)" \
  -n chatly-development

# 4. Deploy application and service
kubectl --context kind-chatly apply -f Kubernetes/deployment.yml
kubectl --context kind-chatly apply -f Kubernetes/service.yml

# 5. Verify rollout and local access
kubectl --context kind-chatly rollout status deployment/chatly-deployment -n chatly-development
curl http://localhost:9090/health
```

- **Requirements:** Docker, kind, kubectl, AWS CLI permissions, network access to ECR and a running cluster.
- **Access:** Port `9090` is the EC2 **host** port; public access additionally depends on firewall/security-group rules.
- **Jenkins:** Configure the `Jenkins-Slave-k8s` agent with Docker, AWS CLI, kubectl and access to the kind cluster.

## ⚠️ Important implementation notes

- **Cluster naming:** The kind manifest specifies `name: Chatly`, while CD expects `kind-chatly` and Docker container `chatly-control-plane`; confirm the actual created cluster/context naming before running.
- **Existing resources:** CD expects the namespace, Deployment and Service to exist. It does **not** create them from YAML.
- **ECR secret:** CD renews `ecr-secret` each deployment; credentials need permissions to retrieve the ECR token.
- **Rollback:** It is conditional, **not guaranteed**; failures before deployment do not roll back.
- **Validation:** These notes describe checked-in code, not proof of a live deployment; validate configuration on your EC2 host.

## 📁 Repository structure

```text
Chatly-Deployment/
├── Cluster/
│   └── kind-cluster.yml            # Control-plane, 2 workers and host port mapping
├── Jenkins/
│   ├── CI/
│   │   └── Jenkinsfile             # ECR authentication, latest image pull/inspect
│   └── CD/
│       └── Jenkinsfile             # Image test, rolling deployment and verification
├── Kubernetes/
│   ├── deployment.yml              # 3 Chatly replicas and health probes
│   ├── name-space.yml              # chatly-development namespace
│   └── service.yml                 # NodePort 30090 to app port 4000
├── Slave/
│   └── cmd.txt                     # Jenkins SSH agent setup checklist
├── kubectl-cmd.txt                 # Kubernetes operations reference
├── README.md                       # This documentation (add to repository)
└── docs/
    └── assets/
        ├── chatly-deployment-hero-4k.jpg
        ├── deployment-architecture-4k.png
        ├── deployment-workflow.gif
        └── workflow-preview.png
```

---

**Engg. Sayed Abdul Qayum** · DevOps | CI/CD | Cloud Infrastructure | Kubernetes

<p align="left"><a href="https://www.linkedin.com/in/sayed-abdul-qayum/"><img src="https://cdn-icons-png.flaticon.com/512/145/145807.png" alt="LinkedIn" width="38" height="38"/></a>&nbsp;&nbsp;<a href="https://github.com/Engg-Sayed-Abdul-Qayum"><img src="https://cdn-icons-png.flaticon.com/512/733/733553.png" alt="GitHub" width="38" height="38"/></a>&nbsp;&nbsp;<a href="https://mail.google.com/mail/?view=cm&fs=1&to=Engg.syedabdulqayum@gmail.com"><img src="https://cdn-icons-png.flaticon.com/512/5968/5968534.png" alt="Gmail" width="38" height="38"/></a></p>

**Learn. Automate. Deploy. Improve. 🚀**


---

## 👨‍💻 Author

### Engg. Sayed Abdul Qayum

**DevOps Engineer | Cloud Infrastructure | CI/CD Automation**

Focused on DevOps, CI/CD, Cloud Infrastructure, and Automation for scalable and reliable software delivery.

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Bash](https://img.shields.io/badge/Shell_Scripting-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

<p align="left">
  <a href="https://www.linkedin.com/in/sayed-abdul-qayum/"><img src="https://cdn-icons-png.flaticon.com/512/145/145807.png" alt="LinkedIn" width="45" height="45"/></a>
  &nbsp;&nbsp;
  <a href="https://github.com/Engg-Sayed-Abdul-Qayum"><img src="https://cdn-icons-png.flaticon.com/512/733/733553.png" alt="GitHub" width="45" height="45"/></a>
  &nbsp;&nbsp;
  <a href="https://mail.google.com/mail/?view=cm&fs=1&to=Engg.syedabdulqayum@gmail.com"><img src="https://cdn-icons-png.flaticon.com/512/5968/5968534.png" alt="Gmail" width="45" height="45"/></a>
</p>

---

## 📌 Repository Status

![Status](https://img.shields.io/badge/Status-Active_Development-2ea44f?style=flat-square)

- Focus: CI automation and reproducible builds.
- Next: Testing, security scanning and deployment verification.
- ⭐ Stars, feedback and contributions are welcome.

---
---

## ⭐ Support & Feedback

If you find this repository useful, consider giving it a star. Suggestions, technical feedback and ideas for improvement are welcome.

<div align="center">

**Learn. Automate. Improve. Repeat. 🚀**

*Building reliable software delivery workflows, one pipeline at a time.*

</div>
