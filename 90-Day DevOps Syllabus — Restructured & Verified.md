# 90-Day DevOps Syllabus — Restructured & Verified

Dec 8, 2026 · @Anil Sharma

## Verdict

The topic coverage is strong and fits the target role, but the order of the modules does not work as written. Azure is taught on Days 62–73, yet Days 1–61 already need it. Networking, scripting, CI/CD, Terraform and AKS all build on Azure before you have learned it.

The restructured plan below keeps all 15 subject areas and the 90-day length. It changes five things:

1. **Azure core moves to Days 15–20.** Advanced Azure architecture stays later, at Days 64–70.
2. **Terraform comes before Kubernetes.** You then provision AKS with your own Terraform modules instead of clicking through the portal.
3. **One application runs through the whole course.** Your .NET + Angular + SQL app grows in each phase, so the capstone puts together work you have already done instead of starting from nothing.
4. **The capstone grows from 2 days to 5.** The original Day 89 list is about 2–3 weeks of work.
5. **Six items are updated to match the current state of the tools (December 2026).** Ingress NGINX, Promtail, Docker Content Trust, the OWASP Top 10, Azure DevOps pipelines and the certification exams have all changed since the material was written.

## Problems found in the original plan

I found 12 problems: 5 in the sequencing, 3 inconsistencies, 2 in the workload and 2 gaps in what the modules cover.

| # | Type | Problem | Where | Fix in the new plan |
| --- | --- | --- | --- | --- |
| 1 | Sequencing | Azure VNets, NSGs and private endpoints are taught on Days 1–10, before Azure exists in the plan | M03 vs M09 | Azure core moves to Days 15–20 |
| 2 | Sequencing | The Azure SDK and Azure PowerShell come up on Days 5–13 with no Azure subscription, RBAC or CLI basics | M04 | Scripting stays on the Linux server early on; Azure scripting moves into the Azure core phase |
| 3 | Sequencing | CI/CD deploys to App Service and uses deployment slots (Days 14–23), but App Service is taught on Day 62 | M05 vs M09 | Azure core comes before CI/CD |
| 4 | Sequencing | The Kubernetes assessment asks for production monitoring 24 days before the monitoring module | M07 vs M10 | Basic AKS monitoring (Container Insights) stays in Kubernetes; full observability comes later |
| 5 | Sequencing | AKS is built on Days 36–50, but Terraform does not start until Day 51, so the cluster is built by hand and then thrown away | M07 vs M08 | IaC moves before Kubernetes |
| 6 | Inconsistency | The header promises 8 major projects, but the modules list 15 practical assessments | Header | 8 named milestone projects; the other assessments become module checks |
| 7 | Inconsistency | Bicep and ARM templates sit inside “Terraform & Ansible” and are not counted as an area; GitHub Actions and Jenkins are hidden inside CI/CD | M05, M08 | Both are named in the phase titles |
| 8 | Inconsistency | Azure Functions appears twice in M09; distributed tracing appears twice in M10 | M09, M10 | Each topic appears once |
| 9 | Workload | Linux, Git and Networking are all at Advanced level in the same 10 days (about 35 hours); the Linux list alone is about 50 topics | Days 1–10 | Git is reduced to advanced and enterprise topics only, since 10 years of development covers the basics |
| 10 | Workload | The Day 89 capstone (build, containerise, Terraform, AKS, Helm, Argo CD, Key Vault, Prometheus, scans, rollback) cannot be done in one day | M15 | The app is built step by step from Day 21; the capstone gets 5 days |
| 11 | Repetition | Disaster recovery appears in 4 modules, secrets management in 5, landing zones in 2, and Policy as Code in 2, each with no clear depth | M07–M14 | Each topic has one main home; later modules only refer back to it |
| 12 | Gap | Linux covers only APT/DPKG although the plan compares Ubuntu with RHEL; LVM is missing; there are no rest or review days in 90 days in a row | M01 | DNF/RPM and LVM are added; every 7th day is a review day (see the weekly rhythm) |

## Content updates (checked December 2026)

Six items in the original syllabus point to tools or standards that have since been retired or replaced. Each update below is linked to the page where I checked it.

| Topic in original | What changed | Change to the syllabus |
| --- | --- | --- |
| Ingress / Ingress controllers (M07) | The community [Ingress NGINX controller](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) retired in March 2026, and Kubernetes recommends Gateway API to replace it. On AKS, [Azure support for the NGINX-based app routing add-on](https://learn.microsoft.com/azure/aks/app-routing-gateway-api) ended in November 2026. [Managed Gateway API reached GA on AKS](https://blog.aks.azure.com/authors/jaiveer-katariya) in April 2026. | Teach Ingress as the older API in half a day; make **Gateway API** the main topic, practised with the AKS app routing Gateway API add-on or Application Gateway for Containers |
| Loki log shipping (M10) | [Promtail reached end of life on 2 March 2026](https://grafana.com/docs/loki/latest/send-data/promtail/); Grafana Alloy replaces it | Use **Grafana Alloy** (or Fluent Bit) as the log collector |
| Image signing (M06, M11) | [Docker Content Trust and Notary v1 are retired](https://www.docker.com/blog/docker-content-trust-retirement-and-migration-guidance/); the notary.docker.io service shuts down on 8 December 2026. Sigstore/Cosign and Notation are the current tools | Teach **Cosign** (keyless, OIDC) or **Notation** with ACR, enforced by admission policy |
| OWASP Top 10 (M11) | The [2025 edition](https://owasp.org/Top10/2025/0x00_2025-Introduction/) adds Software Supply Chain Failures (A03) and Mishandling of Exceptional Conditions (A10) | Study the **2025** list; connect A03 to SBOM and signing work |
| Azure Pipelines (M05) | Classic pipelines still run, but [new organisations are YAML-only by default](https://learn.microsoft.com/en-us/azure/devops/pipelines/security/approach?view=azure-devops); [Managed DevOps Pools reached GA](https://learn.microsoft.com/en-us/azure/devops/release-notes/2025/pipelines/sprint-251-update) | YAML only; learn classic release pipelines to read existing setups, not to build new ones. Add **Managed DevOps Pools** and **workload identity federation** for service connections |
| Certification targets | [AZ-204 retired on 31 July 2026](https://learn.microsoft.com/answers/a/12779227). The [DevOps Engineer Expert](https://learn.microsoft.com/en-us/credentials/certifications/devops-engineer/) still needs AZ-104 or AZ-204 plus AZ-400. [Terraform Associate 004](https://developer.hashicorp.com/terraform/tutorials/certification/associate-review) replaced 003 in January 2026 | Use **AZ-104** as the prerequisite for AZ-400; study for **Terraform Associate 004** |

Two smaller changes use names that are already current: HCP Terraform (formerly Terraform Cloud) and Microsoft Entra ID (formerly Azure AD). Practise on a [supported Kubernetes version](https://kubernetes.io/releases/1.36/) (1.36 or later).

## Restructured plan at a glance

The plan has 10 phases and about 315 hours over 90 days, at an average of 3.5 hours a day. Each phase ends with a milestone that the next phase builds on.

| Phase | Days | Hours (approx.) | Modules covered | Ends with milestone |
| --- | --- | --- | --- | --- |
| 1. Foundations | 1–14 | 49 | Linux, Networking, Git (advanced), Bash/Python | M1 Hardened Linux host |
| 2. Azure core | 15–20 | 21 | Azure fundamentals, identity, core networking, PowerShell/Azure CLI | Landing sandbox (dev subscription baseline) |
| 3. CI/CD | 21–30 | 35 | Azure DevOps, YAML pipelines, GitHub Actions, Jenkins overview | M2 App on App Service via pipeline |
| 4. Containers | 31–40 | 35 | Docker, Compose, registries, container security | M3 Signed images in ACR |
| 5. Infrastructure as Code | 41–50 | 35 | Terraform, Bicep, Ansible | M4 Environments from Terraform modules |
| 6. Kubernetes & AKS | 51–63 | 45 | Kubernetes, Helm, Gateway API, AKS | M5 App on AKS via Helm |
| 7. Azure architecture | 64–70 | 25 | Hub-and-spoke, PaaS data, integration, DR, landing zones | M6 Enterprise architecture design |
| 8. Operate & secure | 71–80 | 35 | Observability (71–75), DevSecOps (76–78), SRE (79–80) | M7 Observable, gated pipeline with SLOs |
| 9. GitOps & platform | 81–85 | 18 | Argo CD/Flux (81–82), enterprise platform engineering (83–85) | GitOps-managed dev/stage/prod |
| 10. Capstone | 86–90 | 18 | Integration, game day, documentation, assessment | M8 Capstone demo |

## Phases 1–3: Foundations, Azure core, CI/CD

### Phase 1 — Foundations (Days 1–14)

Each day has three tracks: about 2 hours of Linux, then about 1 hour of networking, then about 30 minutes of Git or scripting. Linux and networking are mostly hands-on, done on one Ubuntu VM and one RHEL-family VM.

- **Linux (Days 1–14):** architecture, the boot process and systemd; filesystem hierarchy; grep/find/sed/awk; APT and **DNF/RPM**; users, sudoers, SSH keys; processes, signals, cron and systemd timers; **LVM**, mounts, df/du/lsblk; CPU, memory and I/O troubleshooting; ss/ip, UFW/nftables, SELinux and AppArmor; Nginx as a reverse proxy, logrotate, backups, CIS-style hardening.
- **Networking (Days 1–10):** OSI/TCP-IP, IPv4/IPv6, CIDR subnetting, DNS/DHCP, TCP vs UDP, HTTP/HTTPS and TLS certificates, NAT and routing, forward and reverse proxies, load balancing, VPN concepts, tcpdump and Wireshark. *Azure VNets, NSGs and private endpoints move to Phase 2.*
- **Git (Days 1–5, advanced only):** rebase and interactive rebase, cherry-pick, reset vs revert, bisect, hooks, submodules, signed commits; GitFlow vs trunk-based development; branch protection and PR governance; monorepo vs multirepo.
- **Bash and Python (Days 6–14):** exit codes, `set -euo pipefail`, logging, arguments; Python with subprocess, JSON/YAML handling and REST calls; health-check and backup scripts run on cron.
- **Module check:** build a hardened Nginx reverse-proxy host with SSH-key-only access, a firewall, log rotation and automated backups, plus a health-check script. This is **M1**.

### Phase 2 — Azure core (Days 15–20)

This phase covers the Azure you need before you automate anything.

- Subscriptions, management groups, resource groups, regions and availability zones, Azure Resource Manager, the shared responsibility model.
- Microsoft Entra ID, Azure RBAC, managed identities, Key Vault, resource locks, Azure Policy basics.
- VNets, subnets, NSGs, route tables, VNet peering, private endpoints and private DNS zones (moved here from the old Networking module).
- Core compute and data: VMs, App Service with deployment slots, Azure SQL, Storage accounts.
- Azure CLI and Azure PowerShell scripting, and the Python Azure SDK for resource reports (moved here from the old scripting module).
- **Module check:** set up a dev subscription baseline, with a resource group, a VNet with subnets and NSGs, Key Vault, a budget alert and a resource report script.

### Phase 3 — CI/CD with Azure DevOps (Days 21–30)

The running app enters the course here.

- **Days 21–22:** the DevOps lifecycle, CI vs continuous delivery vs continuous deployment, build vs release; Azure DevOps organisations, Repos, Boards and Artifacts.
- **Days 23–26:** YAML pipelines (triggers, stages, jobs, steps, variables, templates, parameters, conditions, dependencies, parallel jobs). Build and test the .NET and Angular apps; publish artifacts and NuGet packages.
- **Days 27–28:** service connections with **workload identity federation**; Microsoft-hosted agents, self-hosted agents and **Managed DevOps Pools**; environments, approvals and checks; secure variable groups linked to Key Vault; pipeline caching.
- **Day 29:** deployment slots and slot swaps, rollback, blue-green and canary releases on App Service.
- **Day 30:** the same pipeline in **GitHub Actions** (with OIDC to Azure) and an overview of Jenkins architecture. This is the comparison.
- **Module check:** a multi-stage YAML pipeline that builds and tests the app, then deploys dev → staging → prod on App Service with approvals and slot-swap rollback. This is **M2**.

## Phases 4–6: Containers, IaC, Kubernetes

### Phase 4 — Docker and containers (Days 31–40)

- **Days 31–32:** VMs vs containers, Docker Engine and the daemon, containerd and OCI standards, images vs containers, the core CLI (run, exec, logs, inspect, prune).
- **Days 33–35:** Dockerfiles (CMD vs ENTRYPOINT, ARG vs ENV, layer caching), **multi-stage builds** for .NET and Angular, BuildKit, slim base images (chiseled or distroless).
- **Days 36–37:** bridge, host and overlay networks, volumes and bind mounts; Compose v2 (`docker compose`, no `version:` key) with health checks, profiles and a SQL Server container.
- **Days 38–40:** running as non-root, read-only filesystems, resource limits; scanning images with Trivy; **signing with Cosign or Notation** (not Docker Content Trust); ACR authentication, tagging, versioning and retention.
- **Module check:** the pipeline builds, scans and signs images, then pushes them to ACR. This is **M3**.

### Phase 5 — Infrastructure as Code (Days 41–50)

This phase now comes before Kubernetes, so the AKS cluster in Phase 6 is built from code.

- **Day 41:** IaC principles, declarative vs imperative, provisioning vs configuration management, desired state and drift.
- **Days 42–46, Terraform:** providers, resources, data sources, variables, outputs, locals, expressions and functions, `count`/`for_each`, dynamic blocks, lifecycle rules. State: remote backend in Azure Storage, locking, `import` blocks, `moved` blocks, drift detection. Modules: versioned, reusable modules and environment separation. `terraform test`, Checkov in the pipeline, and an overview of HCP Terraform. Note that OpenTofu exists as an open-source fork.
- **Days 47–48, Bicep:** parameters, modules, deployment scopes, how Bicep relates to ARM templates, and when to choose Terraform vs Bicep.
- **Days 49–50, Ansible:** inventory (including dynamic Azure inventory), playbooks, handlers, Jinja2 templates, roles, Vault, idempotency. Apply your Phase 1 hardening as a role.
- **Module check:** Terraform modules create dev, staging and prod (VNet, ACR, Key Vault, App Service, SQL), the pipeline runs plan → approve → apply, and Ansible configures a VM. This is **M4**.

### Phase 6 — Kubernetes, Helm and AKS (Days 51–63)

- **Days 51–52:** architecture (API server, etcd, scheduler, controller manager, kubelet, kube-proxy, container runtime); Pods, ReplicaSets, Deployments, namespaces; Services (ClusterIP, NodePort, LoadBalancer).
- **Day 53, traffic:** **Gateway API** (GatewayClass, Gateway, HTTPRoute) as the main model; Ingress as the older API. ingress-nginx is retired, so it is covered only so you can read and migrate existing setups.
- **Days 54–55:** ConfigMaps and Secrets, PV/PVC, StorageClasses, CSI drivers, StatefulSets.
- **Days 56–57:** requests and limits, liveness/readiness/startup probes, HPA, VPA and in-place resize, cluster autoscaler, affinity, taints and tolerations, PodDisruptionBudgets.
- **Day 58, security:** RBAC, service accounts, NetworkPolicies, Pod Security Standards, security contexts, admission control (Kyverno or Azure Policy for AKS).
- **Day 59:** DaemonSets, Jobs and CronJobs, rolling updates and rollbacks, CNI choices, node and cluster upgrades.
- **Days 60–61, Helm:** charts, templates, values, dependencies, install/upgrade/rollback, OCI chart repositories in ACR.
- **Days 62–63, AKS:** provisioned with **your Terraform modules**, plus node pools, Azure CNI, ACR integration, **Workload Identity**, the app routing Gateway API add-on or Application Gateway for Containers, Container Insights, upgrades and cost controls.
- **Module check:** the app runs on AKS through Helm, with Gateway API routing, HPA, RBAC, persistent storage and basic Container Insights monitoring. This is **M5**.

## Phases 7–10: Architecture, operate & secure, platform, capstone

### Phase 7 — Azure architecture (Days 64–70)

Phase 2 taught the individual services. This phase covers how to design with them.

- **Day 64, networking at scale:** hub-and-spoke, Azure Firewall, VPN Gateway, an overview of ExpressRoute, Private Link everywhere; Load Balancer vs Application Gateway vs Front Door.
- **Day 65, compute choices:** VM Scale Sets, Container Apps, Azure Container Instances and Functions, compared with App Service and AKS.
- **Day 66, data:** Azure SQL vs SQL Managed Instance, PostgreSQL Flexible Server, Cosmos DB basics, HA and backup/restore, private connectivity; storage tiers, lifecycle policies and replication.
- **Day 67, integration:** Service Bus vs Event Grid vs Event Hubs, Logic Apps, API Management.
- **Days 68–69, enterprise patterns:** **Azure Landing Zones** (this is the main place they are taught), multi-subscription design, multi-region HA and DR (this is the main place DR is taught), Defender for Cloud, Conditional Access basics, cost management, the Well-Architected Framework.
- **Day 70, module check:** a written and diagrammed design for the app across dev, staging and prod, with a hub-and-spoke network, private endpoints, DR targets and a cost estimate. This is **M6**.

### Phase 8 — Operate and secure (Days 71–80)

- **Days 71–75, observability:** monitoring vs observability, metrics/logs/traces; Prometheus (scraping, exporters, PromQL, recording and alerting rules, Alertmanager) and Azure Managed Prometheus; Grafana dashboards as code; logs with **Grafana Alloy** or Fluent Bit sending to Loki, with an overview of ELK/OpenSearch; Azure Monitor, Log Analytics and **KQL**, Application Insights through the **OpenTelemetry** distro; trace context propagation and correlation IDs across .NET services.
- **Days 76–78, DevSecOps:** secure SDLC, **OWASP Top 10:2025**; SAST (SonarQube), SCA and dependency scanning, secret scanning, container scanning (Trivy), IaC scanning (Checkov), DAST (OWASP ZAP); SBOM generation, signature checks at admission; Key Vault vs an overview of HashiCorp Vault; Policy as Code (the main place it is taught); incident response basics.
- **Days 79–80, SRE:** SLIs, SLOs, SLAs and error budgets; incident management, on-call, runbooks, blameless postmortems; RTO/RPO; capacity planning and load testing (Azure Load Testing or k6); chaos experiments (Azure Chaos Studio).
- **Module check:** the pipeline blocks a release on critical findings; dashboards show metrics, logs and traces for the app; two SLOs have burn-rate alerts; one chaos experiment comes with a postmortem. This is **M7**.

### Phase 9 — GitOps and platform engineering (Days 81–85)

- **Days 81–82, GitOps:** reconciliation of desired state; Argo CD architecture (app-of-apps, ApplicationSets) and Flux (CNCF-graduated) for comparison; Helm with GitOps; drift detection and rollback; promotion across environments; secrets with External Secrets Operator or the Key Vault CSI driver; progressive delivery with Argo Rollouts or Flagger.
- **Days 83–85, enterprise platform:** a reference architecture, reusable pipeline templates as a product, Terraform module registries, internal developer platforms and self-service, FinOps, production readiness reviews, governance and architecture decision records.
- **Module check:** Argo CD manages dev, staging and prod on AKS from Git, with a promotion by pull request.

### Phase 10 — Capstone (Days 86–90)

All the parts already exist by now. These 5 days are for joining them up, testing them under pressure and explaining them.

- **Day 86:** run the full path end to end: commit → CI with security gates → signed image → GitOps promotion → AKS. Fix whatever breaks.
- **Day 87:** a game day. Simulate a failed deployment, a crashing pod, the loss of a node and a lost Terraform state lock. Recover from each and write down what happened.
- **Day 88:** a review of access and security policy, cost analysis with FinOps actions, and a DR restore test against your RTO/RPO.
- **Day 89:** documentation: an architecture diagram, ADRs, runbooks, an onboarding README.
- **Day 90:** the assessment. Present the architecture in 30 minutes, run CI/CD live, troubleshoot live and answer questions. This is **M8**.

## The running project and 8 milestones

One application, a .NET API with an Angular front end and SQL, is carried through every phase from Day 21. Keep it in a single Git repository from the start, with folders `app/`, `infra/`, `pipelines/`, `charts/` and `gitops/`.

| Milestone | Due | What exists at the end | Pass criteria |
| --- | --- | --- | --- |
| M1 Hardened Linux host | Day 14 | Nginx reverse proxy on a hardened VM, plus scripts | Only SSH keys accepted, firewall denies by default, backups restore successfully |
| M2 Pipeline to App Service | Day 30 | Multi-stage YAML pipeline for dev → staging → prod | Tests block bad builds; slot swap and rollback demonstrated; no secrets stored in the pipeline |
| M3 Signed images in ACR | Day 40 | Multi-stage images, Compose stack, scanning and signing in CI | Image under 200 MB, runs as non-root, no critical CVEs, signature verifies |
| M4 Environments from code | Day 50 | Terraform modules for 3 environments, Ansible role | Rebuilding from scratch needs no portal clicks; drift check passes |
| M5 App on AKS | Day 63 | AKS cluster from Terraform, Helm chart, Gateway API routes | Survives losing a pod and a node; HPA scales under load |
| M6 Architecture design | Day 70 | Diagram, ADRs, cost estimate | Every data path is private; RTO/RPO stated and justified |
| M7 Observable and gated | Day 80 | Dashboards, traces, SLO alerts, security gates | A critical finding blocks a release; one incident traced from alert to root cause |
| M8 Capstone | Day 90 | GitOps-managed platform with documentation | Live demo plus troubleshooting in a 60-minute session |

## Pluralsight resources by phase

Each phase is matched to one main Pluralsight path plus a few focused courses or labs. Pluralsight paths are larger than this plan's day budgets, so watch the sections that match that phase's topics and spend the rest of the time in your own labs. Some paths belong to specific Pluralsight libraries (Core Tech, Cloud+), so check that your plan includes them. Items marked ⚠ are partly out of date; the note says what to swap.

| Phase | Main path | Focused courses and labs | Notes |
| --- | --- | --- | --- |
| 1. Foundations — Linux | [Linux Foundation Certified System Administrator (LFCS)](https://www.pluralsight.com/paths/linux-foundation-certified-system-administrator-lfcs) | [Linux Administration Playbooks](https://www.pluralsight.com/paths/linux-expanded-topics) (sed/awk, performance tuning); [Linux Network and Host Security](https://www.pluralsight.com/courses/security-network-host-lfce) | The LFCS path uses Ubuntu; practise DNF/RPM on a RHEL-family VM yourself |
| 1. Foundations — Networking | [Networking Fundamentals](https://www.pluralsight.com/paths/networking-fundamentals) | [IP Addressing and Subnetting](https://www.pluralsight.com/courses/ip-addressing-subnetting) | Vendor-neutral path; skip the wireless content |
| 1. Foundations — Git | — | [Git Branching and Merging](https://www.pluralsight.com/courses/git-branching-merging); lab [Guided: Advanced Git Techniques](https://www.pluralsight.com/labs/codeLabs/guided-advanced-git-techniques) | Advanced topics only, as planned |
| 1. Foundations — Scripting | [Shell Scripting with Bash](https://www.pluralsight.com/paths/using-bash-and-z-shell) | [Python for IT Pros](https://www.pluralsight.com/paths/python-for-it-pros) (Python 3 Scripting for System Administrators) |  |
| 2. Azure core | [Azure Administrator Associate (AZ-104)](https://www.pluralsight.com/paths/az-104-microsoft-azure-administrator-certification-prep) | [AZ-104: Manage Azure Identities and Governance](https://www.pluralsight.com/courses/microsoft-certified-azure-administrator-associate-az-104-manage-azure-identities-and-governance) | Use this path through Day 50 too; it is your AZ-104 exam prep |
| 3. CI/CD | [DevOps Engineer Expert (AZ-400)](https://www.pluralsight.com/paths/az-400-designing-and-implementing-microsoft-devops-solutions) | [AZ-400: Build and Release Pipelines](https://www.pluralsight.com/courses/azure-az-400-devops-engineer-build-release-pipelines); [GitHub Actions](https://www.pluralsight.com/paths/github-actions) path; lab [Build and Push Secure Artifacts to ACR with GitHub Actions](https://www.pluralsight.com/labs/azure/build-and-push-secure-artifacts-to-azure-container-registry-with-github-actions) | The AZ-400 path is also your exam prep at Day 90 |
| 4. Containers | [Docker for Software Development](https://www.pluralsight.com/paths/docker-for-software-development) | [Docker Deep Dive](https://www.pluralsight.com/courses/docker-deep-dive-2023) | For image signing, use Cosign docs; the older courses may still show Docker Content Trust ⚠ |
| 5. IaC — Terraform | [HashiCorp Terraform Associate (004)](https://www.pluralsight.com/paths/hashicorp-terraform-associate-004) | [Terraform](https://www.pluralsight.com/paths/terraform) path (modules, CI/CD, state labs) | Matches the current 004 exam |
| 5. IaC — Bicep and Ansible | [Ansible](https://www.pluralsight.com/paths/ansible) | [Azure Infrastructure as Code with ARM and Bicep](https://www.pluralsight.com/courses/azure-arm-bicep-infrastructure-as-code) | Ansible: playbooks, roles and testing sections |
| 6. Kubernetes, Helm, AKS | [Certified Kubernetes Administrator (CKA)](https://www.pluralsight.com/paths/certified-kubernetes-administrator-cka) | [CKA: Services, DNS, and Ingress Networking](https://www.pluralsight.com/courses/cka-kubernetes-services-dns-ingress-networking) (includes Gateway API); [Packaging Applications with Helm for Kubernetes](https://www.pluralsight.com/courses/kubernetes-packaging-applications-helm); [Azure Kubernetes Service Operations](https://www.pluralsight.com/paths/azure-kubernetes-service-aks) path | Use the newer CKA path (aligned to v1.35), not the older 15-course one |
| 7. Azure architecture | [Azure Solutions Architect Expert (AZ-305)](https://www.pluralsight.com/paths/az-305-designing-microsoft-azure-infrastructure-solutions) | [AZ-305: Networking, File and Blob Storage Solutions](https://www.pluralsight.com/courses/microsoft-certified-azure-solutions-architect-expert-az-305-networking-file-and-blob-storage-solutions) | Also your post-course AZ-305 exam prep |
| 8. Observability | [Event Monitoring and Alerting with Prometheus](https://www.pluralsight.com/paths/event-monitoring-and-alerting-with-prometheus) | [Observability in .NET 10](https://www.pluralsight.com/courses/dot-net-10-observability) (OpenTelemetry); [Kusto Query Language (KQL) from Scratch](https://www.pluralsight.com/courses/kusto-query-language-kql-from-scratch); [Implementing the Kubernetes Observability Stack](https://www.pluralsight.com/courses/implementing-k8s-observability-stack) ⚠ | The last course uses Promtail; replace that step with Grafana Alloy |
| 8. DevSecOps | [Fundamentals of DevSecOps](https://www.pluralsight.com/paths/fundamentals-of-devsecops) | [Secure AKS Pipelines in Action](https://www.pluralsight.com/paths/secure-aks-pipelines-in-action) (lab-heavy) | Check the OWASP list against the 2025 edition |
| 8. SRE | [Site Reliability Engineering (SRE)](https://www.pluralsight.com/paths/site-reliability-engineering-sre) | [Measuring Reliability: SLIs, SLOs, and SLAs](https://www.pluralsight.com/courses/measuring-reliability-slis-slos-slas) | Skip “SRE: Measuring and Managing Reliability”; it is retired and will be removed |
| 9. GitOps | — | [Implementing GitOps for Kubernetes Applications](https://www.pluralsight.com/courses/implementing-gitops-kubernetes-apps); [Scaling GitOps for Enterprise Environments](https://www.pluralsight.com/courses/scaling-gitops-enterprise-environments); lab [Deliver AKS Workloads Securely with GitOps and Helm](https://www.pluralsight.com/labs/azure/deliver-aks-workloads-securely-with-gitops-and-helm) | “Getting Started with Argo CD” is from 2021; use it only for the concepts ⚠ |

I found no dedicated Pluralsight path for Phase 9's platform engineering or Phase 10's capstone. Those phases rely on your own project work.

## Weekly rhythm and certification path

### Daily and weekly rhythm

- **A study day (3–4 hours):** 30 minutes of concepts, 2 hours of hands-on lab work, then 30–60 minutes of “break-fix” (break something on purpose and fix it) and a short note in the repository's `docs/` folder.
- **Every 7th day is a review day,** on Days 7, 14, 21 and so on. Use it to catch up on unfinished labs and redo any weak lab without notes. These days count inside the phase budgets above, and they are what make 90 days in a row sustainable.
- **Keep cloud costs down:** run AKS, Firewall and Application Gateway only while you are using them. Destroy them with Terraform at the end of each day, and set a budget alert on Day 15.

### Certification path

No exam is built into the 90 days. Here is when each one becomes realistic:

| Exam | Book it after | Why then |
| --- | --- | --- |
| AZ-104 Azure Administrator | Day 50 | Covers Phases 2–5; it is the prerequisite for both expert certifications below |
| Terraform Associate (004) | Day 50 | Phase 5 covers the objectives |
| CKA or CKAD | Day 63 + 2 weeks of exam practice | Hands-on exams that need time-pressure practice |
| AZ-400 DevOps Engineer Expert | Day 90 | Combines CI/CD, IaC, security and monitoring; needs AZ-104 (or AZ-204, now retired) |
| AZ-305 Solutions Architect Expert | 4–6 weeks after Day 90 | Builds on Phase 7 and needs AZ-104; this is the step to the Cloud Architect role |

### Sources

- [Ingress NGINX retirement — Kubernetes blog](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
- [Application routing Gateway API implementation — Microsoft Learn](https://learn.microsoft.com/azure/aks/app-routing-gateway-api)
- [Managed Gateway API GA on AKS — AKS blog](https://blog.aks.azure.com/authors/jaiveer-katariya)
- [Promtail end of life — Grafana docs](https://grafana.com/docs/loki/latest/send-data/promtail/)
- [Docker Content Trust retirement — Docker blog](https://www.docker.com/blog/docker-content-trust-retirement-and-migration-guidance/)
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/0x00_2025-Introduction/)
- [Securing Azure Pipelines — Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/security/approach?view=azure-devops)
- [Managed DevOps Pools GA — Azure DevOps release notes](https://learn.microsoft.com/en-us/azure/devops/release-notes/2025/pipelines/sprint-251-update)
- [DevOps Engineer Expert certification — Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/devops-engineer/)
- [AZ-204 retirement and AZ-400 prerequisites — Microsoft Q&A](https://learn.microsoft.com/answers/a/12779227)
- [Terraform Associate 004 exam content — HashiCorp](https://developer.hashicorp.com/terraform/tutorials/certification/associate-review)
- [Kubernetes 1.36 release — kubernetes.io](https://kubernetes.io/releases/1.36/)
