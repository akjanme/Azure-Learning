# TaskFlow in A Cloud Guru / Pluralsight Labs

A companion to `TaskFlow_Steps-01-06.md` and `TaskFlow_Steps-07-11.md`.

Those two files teach the steps. **This file tells you what changes when you run them inside a Cloud Playground sandbox instead of a real Azure subscription.**

Read sections 1 to 4 before you start your first sandbox. They will save you a wasted session.

---

## 1. What a sandbox actually is

A Cloud Guru's Cloud Playground gives you a **temporary, restricted Azure subscription**. You log in with credentials they provide, not your own account.

Four facts shape everything else:

| Fact | What it means for you |
|------|----------------------|
| It expires, usually after about 4 hours | Everything you built is deleted. Nothing carries over to the next session |
| You get a resource group already created | You usually cannot create your own |
| You are not an Owner of the subscription | Some commands fail with authorization errors, not quota errors |
| Quotas are small | Big VM sizes and premium tiers are often blocked |

The expiry one catches everyone. You are not building something permanent. You are rehearsing, and the stage gets cleared every night.

**Keep every file on your own laptop or in git.** Write YAML, Dockerfiles and notes locally. The sandbox is where you *run* things, never where you *store* things.

---

## 2. The key insight: which steps the sandbox affects

This is the single most useful thing in this file.

The 11 steps split into two groups, and only one group gives trouble.

```mermaid
flowchart TB
    subgraph CP["Steps that talk to the Azure control plane"]
        S2["Step 2<br/>App Services"]
        S3["Step 3<br/>Deployment slot"]
        S6["Step 6<br/>Container Registry"]
        S7["Step 7<br/>Create AKS"]
    end

    subgraph K8["Steps that happen inside Kubernetes"]
        S8["Step 8<br/>2 pods + Service"]
        S9["Step 9<br/>Self-healing"]
        S10["Step 10<br/>2 containers in 1 pod"]
        S11["Step 11<br/>Container to container"]
    end

    subgraph LOCAL["Steps on your own laptop"]
        S1["Step 1<br/>Build the app"]
        S4["Step 4<br/>Custom path"]
        S5["Step 5<br/>Docker build"]
    end

    CP --> R1["Sandbox limits bite here:<br/>permissions, quotas, naming"]
    K8 --> R2["Behaves identically to real Azure.<br/>Once the cluster exists,<br/>Kubernetes does not know<br/>it is in a sandbox"]
    LOCAL --> R3["No sandbox involved at all"]
```

**Why this is good news:** Steps 8 through 11 are the hardest concepts in the whole course, and they are the ones a sandbox reproduces perfectly. Kubernetes has no idea it is running on a restricted subscription. A pod, a Service, a label selector and a sidecar all behave exactly as they would in production.

The steps that need care are the ones where you ask Azure itself to create or permit something.

---

## 3. Run this recon before anything else

Paste this into Cloud Shell at the start of **every** session. It takes two minutes and tells you what your specific sandbox allows.

Do not skip it. Sandbox rules change, and they differ between labs.

```bash
echo "=== 1. Who am I ==="
az account show --query "{subscription:name, id:id, user:user.name}" -o yaml

echo "=== 2. Resource groups I have (use these, do not create new ones) ==="
az group list --query "[].{name:name, location:location}" -o table

echo "=== 3. Can I create a resource group? ==="
az group create --name zz-permission-test --location eastus -o none 2>&1 | head -3 \
  && az group delete --name zz-permission-test --yes --no-wait 2>/dev/null \
  && echo "YES, I can create resource groups" \
  || echo "NO, I must use the provided resource group"

echo "=== 4. My vCPU quota in this region ==="
az vm list-usage --location eastus \
  --query "[?contains(name.value,'cores')].{name:localName, used:currentValue, max:limit}" -o table

echo "=== 5. Is AKS available to me? ==="
az provider show --namespace Microsoft.ContainerService --query registrationState -o tsv 2>&1

echo "=== 6. Is ACR available to me? ==="
az provider show --namespace Microsoft.ContainerRegistry --query registrationState -o tsv 2>&1

echo "=== 7. Can I assign roles? (this decides Step 7) ==="
az role assignment list --query "[0].roleDefinitionName" -o tsv 2>&1 | head -2
```

### How to read the results

| Result | What to do |
|--------|-----------|
| Question 3 says NO | Normal. Use the resource group from question 2 everywhere. Skip `az group create` in every step |
| Question 2 shows a region that is not eastus | Use that region. Change `LOCATION` in every command |
| Question 4 shows a low core limit, like 4 or 8 | You can run a 1-node AKS cluster, but not 3 nodes. Keep `--node-count 1` |
| Question 5 or 6 says `NotRegistered` | Try `az provider register --namespace Microsoft.ContainerService`. If that fails, that service is off-limits in this sandbox |
| Question 7 errors or returns nothing | You probably cannot do role assignments. **This affects Step 7.** See section 8.3 for the workaround |

Write the answers down. You will need them again next session, because the sandbox will be gone.

---

## 4. Plan your sessions around the clock

You cannot do all 11 steps in one 4-hour sandbox. And because nothing persists, each new session starts from an empty subscription.

So group the steps into sessions that each stand alone.

```mermaid
flowchart TB
    A["SESSION A - your laptop, no sandbox<br/>Steps 1, 4, 5<br/>no time limit"]
    B["SESSION B - sandbox, about 2 hours<br/>Steps 2, 3<br/>App Service and slots"]
    C["SESSION C - sandbox, about 3 hours<br/>Steps 6, 7, 8, 9, 10, 11<br/>ACR plus all of Kubernetes"]

    A --> B
    B --> C
```

**Why Session C bundles so much:** AKS needs images in ACR. If you build ACR in one session and AKS in another, the ACR is gone by the time you need it. So registry and cluster have to live in the same session.

Session C time budget:

| Task | Time |
|------|------|
| Recon script, set variables | 5 min |
| Create ACR, build and push both images | 20 min |
| Create AKS cluster | 10 to 15 min, mostly waiting |
| Connect kubectl, fix image pull permissions | 10 min |
| Steps 8, 9, 10, 11 | 60 to 90 min |
| **Total** | **about 2 to 2.5 hours** |

That leaves headroom in a 4-hour sandbox. It does not fit in a 1-hour one.

**While AKS is creating, do not sit and watch it.** Start the create command, then read the Step 8 and Step 10 YAML files and get them ready. The wait is 10 minutes of free study time.

---

## 5. Differences table — sandbox vs real Azure

The headline reference. Details are in the per-step sections below.

| Topic | In a sandbox | In real Azure |
|-------|-------------|--------------|
| Resource group | Provided. Usually cannot create your own | You create as many as you want, named as you like |
| Region | Often forced to one or two regions | Any region you choose |
| Login | Credentials they give you | Your own account or a service principal |
| Lifetime | Deleted after a few hours | Lives until you delete it |
| Cost | Free, included in your subscription | You pay per hour for the Plan, cluster and registry |
| vCPU quota | Small, often 4 to 10 cores | Request increases as needed |
| Role assignments | Often blocked | Allowed if you are Owner or User Access Administrator |
| Premium SKUs | Often blocked | Available |
| Deleting at the end | Automatic | **Your responsibility.** Forgetting costs real money |

That last row deserves attention. A sandbox trains a bad habit: it cleans up for you. In real Azure, an AKS cluster you forget about bills every hour, day and night. Practise the cleanup command anyway, so the habit exists before you need it.

---

## 6. Where you run the commands

You have three choices. They are not equivalent.

| Where | Docker works? | kubectl? | Files persist? | Good for |
|-------|--------------|----------|---------------|---------|
| **Azure Cloud Shell**, the browser terminal | **No** | Yes, pre-installed | No, gone with the sandbox | Steps 2, 3, 6, 7 to 11 |
| **Your own laptop**, with Azure CLI | Yes, if Docker Desktop is installed | Yes, after install | Yes | Steps 1, 4, 5, and everything else too |
| **Azure Portal**, clicking | n/a | Through the Portal's shell | n/a | Seeing what a resource looks like |

### The Cloud Shell trap

**Azure Cloud Shell has no Docker daemon.** `docker build` will fail there with "Cannot connect to the Docker daemon".

This is not a sandbox restriction. Cloud Shell has never had Docker, in any subscription. People hit this and assume the lab is broken.

Two ways around it:

1. **Build on your laptop** with Docker Desktop, then push. Best, because you learn real Docker commands and can test the image before it leaves your machine.
2. **Use `az acr build`**, which builds the image inside Azure. No local Docker needed at all. See section 7.5.

My recommendation: do Step 5 on your laptop so you genuinely learn Docker, then use `az acr build` inside the sandbox when you just need an image to exist quickly.

---

## 7. Step-by-step adaptations

### 7.1 Step 1 — Build the application

**Do this on your laptop, not in a sandbox.** It needs no Azure resources at all.

**Difference from real Azure:** none. There is no Azure involved.

**Why it matters:** sandbox time is scarce. Spending 40 minutes of a 4-hour clock on `ng new` is waste. Arrive at the sandbox with the app already working.

---

### 7.2 Step 2 — Two App Services

This is where sandbox life begins. Three changes.

**Change 1: do not create a resource group.**

The guide says:

```bash
az group create --name rg-taskflow --location eastus
```

In a sandbox this usually fails with an authorization error. Instead, find the group you were given:

```bash
az group list --query "[].name" -o tsv
```

Then use it:

```bash
RG=$(az group list --query "[0].name" -o tsv)
LOCATION=$(az group list --query "[0].location" -o tsv)
echo "Using resource group: $RG in $LOCATION"
```

That snippet picks up whatever the sandbox gave you, so you do not have to retype a random name.

**Change 2: make your names unique.**

App Service names are unique across all of Azure. Thousands of students follow the same courses, so `app-taskflow-api-01` is very likely taken.

```bash
SUFFIX=$RANDOM
API1=app-taskflow-api-01-$SUFFIX
API2=app-taskflow-api-02-$SUFFIX
echo "Write these down: $API1 and $API2"
```

**Change 3: watch the region.**

If your sandbox group is in `westus2`, creating a Plan in `eastus` may be refused. The snippet in Change 1 already handles this by reading the real location.

**Difference from real Azure:**

| | Sandbox | Real Azure |
|---|---|---|
| Resource group | Given to you | `az group create`, your choice of name |
| Region | Usually fixed | Any region |
| Names | Collisions likely, many students | Collisions possible but less common |

**Everything else in Step 2 works normally.** The Plan, the two App Services, the zip deploy, Oryx running `npm install`, `az webapp log tail` — all identical to production Azure.

---

### 7.3 Step 3 — Deployment slot

**Check this before you try.** Slots need the Standard tier or higher. Basic (B1) does not support them.

```bash
az appservice plan update --name $PLAN --resource-group $RG --sku S1
```

If that fails with a quota or policy error, your sandbox will not give you Standard, and **Step 3 cannot be done there.**

**If it is blocked, here is the honest situation.** There is no real substitute. You could create a second App Service and call it "staging", but that is not a slot: it has its own Plan allocation, it does not share configuration, and critically **it cannot be swapped**. The swap is the whole point of a slot.

So if S1 is blocked, do this instead:
- Read Step 3 and understand the concept and the commands
- Watch an ACG video lesson that demonstrates a slot swap
- Practise it later on a free-trial Azure account, which includes credit and allows S1

Do not pretend two App Services taught you slots. The interview question is about the swap.

**Difference from real Azure:**

| | Sandbox | Real Azure |
|---|---|---|
| Standard tier | May be blocked | Available, you just pay for it |
| Slot creation | Depends on the above | Works |
| Cost of S1 | Free if allowed | Roughly the price of a small VM, per hour, until deleted |

---

### 7.4 Step 4 — Custom path `/myapp`

**No sandbox difference whatsoever.** This is a change to your Express code. Azure is not involved in the routing decision.

The Linux versus Windows point in the main guide still applies and is still worth seeing for yourself: open Configuration, then Path mappings, and confirm only storage mounts appear.

**One sandbox note:** if your sandbox blocked Step 3, you can still do Step 4 on either App Service. It needs nothing beyond B1.

---

### 7.5 Step 5 — Docker

**Build on your laptop.** Cloud Shell cannot do this, as explained in section 6.

If you have no Docker on your machine and want to proceed anyway, Azure can build for you:

```bash
az acr build --registry $ACR --image taskflow-api:v1 ./backend
az acr build --registry $ACR --image taskflow-web:v1 ./frontend
```

This uploads your source folder to ACR, builds the image **on Azure's build servers**, and leaves the result in your registry. No local Docker daemon, no `docker tag`, no `docker push`.

**But understand the tradeoff.** `az acr build` skips three things you wanted to learn:

| You skip | Why that matters |
|----------|-----------------|
| `docker build` locally | You never see layer caching happen |
| `docker run` before pushing | You cannot test the image before it ships |
| `docker tag` and `docker push` | You miss why the registry name is part of the image name |

So: use your laptop for learning Step 5 properly. Use `az acr build` when you are in a sandbox and just need the image to exist.

**Difference from real Azure:** none. `az acr build` and Cloud Shell's lack of Docker are the same in any subscription. This is not a sandbox restriction, which is exactly why it confuses people.

---

### 7.6 Step 6 — Azure Container Registry

**Change 1: the name must be globally unique, lowercase letters and numbers only.**

```bash
ACR=acrtaskflow$RANDOM
az acr create --resource-group $RG --name $ACR --sku Basic
echo "Write this down: $ACR"
```

**Change 2: Basic SKU is right.** Premium is often blocked, and you do not need it.

**Change 3: read this before you decide about Admin user.**

The main guide tells you to leave **Admin user disabled**, and in real Azure that is correct advice.

In a sandbox you may be forced to enable it, because of Step 7. Read section 8.3 now, before you create the registry, so you know which path you are on.

**Difference from real Azure:**

| | Sandbox | Real Azure |
|---|---|---|
| `az acr login` | Works, using your sandbox credentials | Works, using your identity |
| Admin user | You may need it on, see 8.3 | Leave it off |
| Basic SKU | Fine | Fine for most teams |
| Images survive the session? | **No** | Yes |

---

## 8. Step 7 — AKS, and the one command most likely to fail

Step 7 is the hardest step to run in a sandbox. Three things can go wrong. Check all three before you start.

### 8.1 Can you create AKS at all?

```bash
az provider show --namespace Microsoft.ContainerService --query registrationState -o tsv
```

If it says `NotRegistered`, try:

```bash
az provider register --namespace Microsoft.ContainerService
```

If that fails, AKS is not available in your sandbox. See section 10 for alternatives.

### 8.2 Do you have enough vCPU quota?

A default AKS node is `Standard_DS2_v2`, which is 2 vCPU. One node needs 2 cores free.

```bash
az vm list-usage --location $LOCATION \
  --query "[?contains(name.value,'cores')].{name:localName, used:currentValue, max:limit}" -o table
```

Keep `--node-count 1`. Do not raise it in a sandbox.

```bash
AKS=aks-taskflow

az aks create \
  --resource-group $RG \
  --name $AKS \
  --node-count 1 \
  --node-vm-size Standard_B2s \
  --generate-ssh-keys
```

`Standard_B2s` is smaller and cheaper than the default, and more likely to fit a tight quota. If `B2s` is unavailable, drop the flag and let Azure choose.

**Expect 10 to 15 minutes.** Use the wait to prepare your Step 8 and Step 10 YAML.

### 8.3 The `--attach-acr` problem

This is the big one.

```bash
az aks update --resource-group $RG --name $AKS --attach-acr $ACR
```

This command creates a **role assignment**: it grants the cluster's managed identity the `AcrPull` role on your registry. Creating a role assignment requires Owner or User Access Administrator permission.

**Sandboxes commonly do not give you that.** You will see an authorization error mentioning `Microsoft.Authorization/roleAssignments/write`.

```mermaid
flowchart TB
    T["Try: az aks update --attach-acr"]
    Q{"Did it succeed?"}
    OK["Good. You are using<br/>the production-correct method.<br/>Continue with Step 7 as written"]
    FB["Blocked by permissions.<br/>Use the fallback below"]

    T --> Q
    Q -->|"yes"| OK
    Q -->|"authorization error"| FB
```

**The fallback: ACR admin user plus an imagePullSecret.**

```bash
# 1. Turn on the registry's built-in admin account
az acr update --name $ACR --admin-enabled true

# 2. Read its credentials
ACR_USER=$(az acr credential show --name $ACR --query username -o tsv)
ACR_PASS=$(az acr credential show --name $ACR --query "passwords[0].value" -o tsv)

# 3. Store them in the cluster as a secret
kubectl create secret docker-registry acr-secret \
  --docker-server=$ACR.azurecr.io \
  --docker-username=$ACR_USER \
  --docker-password=$ACR_PASS

# 4. Confirm it exists
kubectl get secret acr-secret
```

Then add this to **every** pod spec, at the same indentation level as `containers:`:

```yaml
spec:
  imagePullSecrets:
    - name: acr-secret
  containers:
    - name: api
      image: myacr.azurecr.io/taskflow-api:v2
```

**Be clear with yourself about what just happened.** You have done the exact thing the main guide said not to do, for the exact reasons it said not to:

- A real password now sits inside the cluster as a Kubernetes Secret
- Anyone who can read secrets in that namespace can read it
- If it leaks, it works from anywhere, and the logs cannot tell you who used it

You did it because the sandbox left you no choice, which is a legitimate reason. But in a real environment, `--attach-acr` is the right answer, and this fallback is the thing you would push back on in a code review.

**This is worth remembering for interviews.** "I used an imagePullSecret in my lab because role assignments were blocked, and managed identity with AcrPull is what I would use in production, because no credential is stored in the cluster" is a much stronger answer than only knowing one of the two.

**Difference from real Azure:**

| | Sandbox | Real Azure |
|---|---|---|
| `--attach-acr` | Often blocked | Works |
| How images are pulled | imagePullSecret with a password | Managed identity, no password |
| Cluster creation time | 10 to 15 min | Same |
| Node count | Keep at 1 | 3 or more for production |
| Cluster cost | Free | Charged per node per hour, plus load balancer |

---

## 9. Steps 8 to 11 — the good news

**These behave identically to real Azure.** Once the cluster exists, Kubernetes does not know or care that it is running on a restricted subscription.

| Step | Sandbox difference |
|------|-------------------|
| 8 — 2 pods and a Service | None. `ClusterIP` needs no public IP and no special permission |
| 9 — Self-healing | None. The ReplicaSet controller behaves exactly the same |
| 10 — 1 pod, 2 containers | None. ConfigMap and multi-container pods are pure Kubernetes |
| 11 — Container to container | None. `kubectl exec` and the shared network namespace are identical |

Two small notes:

**On Step 8, remember your imagePullSecret.** If you used the 8.3 fallback, every YAML file in Steps 8 and 10 needs `imagePullSecrets:` added. A pod that worked in Step 7 and fails in Step 8 with `ImagePullBackOff` is almost always this.

**If you want to try `type: LoadBalancer`**, which the main guide mentions but does not use: this provisions a real Azure public IP. Sandboxes sometimes allow it, sometimes not. Try it as a bonus, but do not let it block you. `ClusterIP` with `kubectl port-forward` teaches the same Service concepts.

**Spend your remaining lab time here.** These four steps are the most valuable concepts in the course and the most faithfully reproduced. If you are running short, cut time from Steps 2 and 3, not from 8 to 11.

---

## 10. If AKS is completely unavailable

Some sandbox tiers do not offer AKS. You have three good options, and Steps 8 to 11 are too important to skip.

| Option | Setup | Faithfulness |
|--------|-------|-------------|
| **Docker Desktop's built-in Kubernetes** | Settings, Kubernetes, Enable. One checkbox | High. Real Kubernetes. All of Steps 8 to 11 work |
| **kind** or **minikube** on your laptop | One install command | High. Same as above |
| **Azure free account** | Sign up, includes credit | Perfect. It is real Azure |

With a local cluster, the only changes are:

```bash
# Build locally and load straight into the cluster.
# No registry needed at all, so no ACR and no imagePullSecret.
docker build -t taskflow-api:v2 ./backend

# For kind:
kind load docker-image taskflow-api:v2

# In your YAML, use the plain local name and tell Kubernetes not to pull:
#   image: taskflow-api:v2
#   imagePullPolicy: Never
```

Then Steps 8 through 11 run exactly as written.

**What a local cluster cannot teach you:** the ACR integration, managed identity, and the `--attach-acr` story. Those are genuinely Azure-specific, so learn them by reading Step 7 and section 8.3 even if you cannot run them.

---

## 11. Things a sandbox cannot teach you

Worth knowing, so you do not mistake lab competence for production competence.

| Not in a sandbox | Why it matters |
|-----------------|---------------|
| **Cost awareness** | The sandbox is free and self-deleting. Production bills hourly and forgets nothing. An idle AKS cluster is a real monthly line item |
| **Cleanup discipline** | Automatic here. In production, forgetting to delete is how teams discover surprise invoices |
| **Role and permission design** | You are handed a fixed role. Real work means deciding who gets what, and the `--attach-acr` blocker is a symptom of that |
| **Anything over hours** | Certificate renewal, node image upgrades, scaling under real traffic, log retention |
| **Networking at scale** | VNets, private endpoints, peering. Mostly out of reach in a small sandbox |
| **Blast radius** | Nothing you break here matters. That is excellent for learning and a poor rehearsal for the real thing |

**Practise the cleanup command anyway**, even though the sandbox will do it for you:

```bash
# In a sandbox: harmless practice. In real Azure: essential.
az group delete --name $RG --yes --no-wait
```

Build the habit before the habit costs money.

---

## 12. Session checklist

Print this. Run it at the top of every sandbox session.

**First five minutes**
- [ ] Start the sandbox, note the expiry time, set a phone timer for 30 minutes before it ends
- [ ] Open Cloud Shell
- [ ] Run the recon script from section 3
- [ ] Set `RG`, `LOCATION`, `SUFFIX` from the real values it reports
- [ ] Write your generated names somewhere outside the sandbox

**During the session**
- [ ] Keep all YAML and Dockerfiles on your laptop or in git, never only in Cloud Shell
- [ ] Start long commands, like `az aks create`, then read ahead while they run
- [ ] When something fails, read the error and ask: permission, quota, or my typo?

**Last fifteen minutes**
- [ ] Note which verification boxes you actually ticked
- [ ] Note anything that failed and why
- [ ] Commit any YAML you wrote to git
- [ ] Practise `az group delete`, even though the sandbox will clean up anyway

---

## 13. Quick reference: the four commands most likely to fail

| Command | Likely error | What to do |
|---------|-------------|-----------|
| `az group create` | Authorization failed | Use the provided group. See 7.2 |
| `az appservice plan update --sku S1` | Quota or policy | Step 3 may not be possible. See 7.3 |
| `docker build` in Cloud Shell | Cannot connect to the Docker daemon | Build on your laptop, or use `az acr build`. See 6 and 7.5 |
| `az aks update --attach-acr` | `roleAssignments/write` denied | Use the imagePullSecret fallback. See 8.3 |

If a command fails and it is not one of these four, read the error text properly before assuming the sandbox is at fault. Most failures in these labs are typos in resource names, not restrictions.
