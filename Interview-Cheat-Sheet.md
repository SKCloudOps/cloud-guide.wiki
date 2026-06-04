## ☁️ Advanced AWS & Networking Scenarios

* **1. How do you allow an app in one AWS account to access an S3 bucket in another account?**
* **Step 1:** Create a **Resource-based Bucket Policy** on the destination S3 bucket that explicitly grants `Allow` permissions to the source (Application) account ID or its specific IAM entities.
* **Step 2:** Create an **IAM Role** or Policy in the Application account allowing the application's compute resource to access the external bucket.
* **Step 3:** The application uses the AWS Security Token Service (**STS**) to assume the cross-account role and securely interact with the bucket.


* **4. How can an EC2 instance in a private subnet access the internet or AWS services without a NAT Gateway?**
* **For AWS Services:** Provision **VPC Endpoints** (Gateway Endpoints for S3/DynamoDB; Interface Endpoints/PrivateLink for other services). Traffic stays entirely within the AWS network.
* **For Open Internet:** Route traffic through a custom forward proxy (like Squid) or a bastion host situated in a public subnet of the same VPC.


> ⚠️ **Production Note:** Never assign public IPs directly to private production instances.


* **16. How do you route AWS traffic based on user geography?**
* Use **Route 53 Geolocation Routing** to route internet traffic to specific regional endpoints based on the geographic location your DNS queries originate from.
* Alternatively, use **Amazon CloudFront** paired with **CloudFront Functions** or **Lambda@Edge** to inspect the `CloudFront-Viewer-Country` header and dynamically rewrite or redirect the request.



---

## 🐳 Docker & Containerization

* **2. Can you write a real-world multi-stage Dockerfile for a Node.js app?**
```dockerfile
# Stage 1: Build environment
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production runtime environment
FROM node:18-slim
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY package*.json ./
RUN npm ci --only=production

CMD ["node", "dist/index.js"]

```


* *Why do this?* This drastically reduces the final production image size and security attack surface by excluding compiler tools, source code, and development node modules.


* **9. In a Dockerfile, when would you use `COPY` vs `ADD`?**
* Use **`COPY`** by default for almost all standard file/directory transfers. It is explicit, predictable, and simple.
* Use **`ADD`** only for its two specific extra features: auto-extracting local tarballs into the container image or pulling files from a remote URL.


* **11. How should a PHP app in Docker get MySQL credentials securely?**
* Pass them at container runtime using **Environment Variables** (e.g., injected via Docker Compose, ECS task definitions, or Kubernetes Secrets).
* For higher security, have the application code or an init script pull the credentials directly from a secret broker like **AWS Secrets Manager** or **HashiCorp Vault** using an SDK.



---

## 🛠️ Terraform & Infrastructure as Code (IaC)

* **3. What if your Terraform state file gets corrupted or out of sync?**
1. Run `terraform state pull` to safely inspect the current remote state manually.
2. If corrupted, roll back to an automated backup of your state file (e.g., leveraging S3 bucket versioning on your remote backend).
3. If resources are physically out of sync with actual cloud realities, run a targeted `terraform refresh` or use `terraform import` to realign the state.


* **6. You have an existing AWS VPC created manually. How do you bring it under Terraform management?**
* **Step 1:** Write the matching HCL code blocks (`resource "aws_vpc" "main" {...}`) manually inside your Terraform configuration.
* **Step 2:** Execute `terraform import aws_vpc.main vpc-xxxxxx` to bind the real-world resource ID to your state.
* **Alternative:** Use an automated reverse-engineering tool like **Terraformer** to generate both the HCL and state files simultaneously.


* **8. How do you manage secrets in Terraform?**
* Define input variables and mark them explicitly as **`sensitive = true`** to prevent them from printing out in standard CLI logs.
* Inject the values via environment variables prefixed with `TF_VAR_`, or via local `.tfvars` files that are strictly added to your `.gitignore`.
* **Best Practice:** Keep secrets out of state files entirely by referencing them dynamically inside resources via data sources from external managers (like AWS Secrets Manager or Vault data lookups).


* **10. How do you create resources in two different AWS accounts with Terraform?**
Utilize provider configuration **aliases** to define distinct execution contexts:
```hcl
provider "aws" {
  region  = "us-east-1"
  profile = "prod-account"
}

provider "aws" {
  alias   = "shared_services"
  region  = "us-east-1"
  profile = "shared-account"
}

resource "aws_vpc" "corporate" {
  # Uses the default provider (prod-account)
  cidr_block = "10.0.0.0/16"
}

resource "aws_vpc" "tooling" {
  # Explicitly routes to the shared-account provider
  provider   = aws.shared_services
  cidr_block = "192.168.0.0/16"
}

```


* **12. Someone edited an S3 bucket policy outside of Terraform. What now?**
* Execute `terraform plan` to trigger a state assessment; Terraform will highlight the structural configuration **drift**.
* **To undo the manual change:** Execute `terraform apply` to overwrite the manual change with your source configuration code.
* **To keep the manual change:** Manually update your local `.tf` code to mirror the change, then run `terraform apply` to update the state.


> 💡 **Tip:** Use the resource lifecycle block `lifecycle { prevent_destroy = true }` to protect critical infrastructure from accidental deletions during drift corrections.


* **18. What’s the difference between `count` and `for_each` in Terraform?**
* **`count`:** Operates on integers/lists. It creates resources identified by an array index (`[0]`, `[1]`). Removing an item from the middle of the list causes shifting, forcing Terraform to destructively recreate subsequent resources.
* **`for_each`:** Operates on maps or sets. It builds resources identified by custom, static string keys (`["web_server"]`). Removing an item affects *only* that specific key, leaving other resources untouched.


* **19. What is `terraform taint`, and when would you use it?**
* **Note:** In modern Terraform versions, this has been superseded by the `terraform apply -replace="resource.name"` flag.
* It manually marks an infrastructure resource as degraded, broken, or out-of-sync, forcing Terraform to completely destroy and recreate it on the subsequent deployment cycle.


* **20. How do you resolve circular dependencies in Terraform?**
* A circular dependency occurs when Resource A depends on Resource B, and Resource B depends on Resource A.
* **Resolution:** Break the loop by introducing a third intermediary resource (like an independent association/attachment resource) or separate configuration modules to decouple their creation processes.



---

## ☸️ Kubernetes & Container Orchestration

* **7. How would you handle Blue-Green deployments in Kubernetes?**
* Maintain two identical production environments simultaneously: **Blue** (Current Active Live) and **Green** (New Release Version).
* Deploy the green version alongside the blue version. Switch active production traffic instantly by updating the target selector labels on your overarching Kubernetes **Service** or by reconfiguring routing targets in your **Ingress** controller.
* For advanced canary or automated control, implement progressive delivery engines like **Argo Rollouts** or a service mesh like **Istio**.


* **13. How do you control pod-to-pod communication in Kubernetes?**
* Deploy **NetworkPolicies**, which behave like firewall rules for your pods. They allow you to explicitly restrict ingress and egress traffic boundaries using pod labels, namespace selectors, or CIDR blocks.
* ⚠️ **Requirement:** Your cluster must run a Container Network Interface (CNI) plugin that actively supports network rule enforcement, such as **Calico** or **Cilium**.



---

## 🔍 Incident Response & Troubleshooting

* **5. A container crashed. How do you figure out what went wrong?**
* **Docker CLI:**
* Run `docker logs <container_id>` to view stdout/stderr logs.
* Execute `docker inspect <container_id>` and analyze the `State` block for the exact `ExitCode` (e.g., `137` usually signifies an Out-Of-Memory / OOMKilled event).


* **Kubernetes:**
* Run `kubectl logs <pod_name> --previous` to read logs from the failed container iteration.
* Run `kubectl describe pod <pod_name>` to audit cluster lifecycle events, storage attachment failures, or readiness/liveness probe misfires.




* **15. Cloud costs are spiking. How do you troubleshoot?**
1. Log into **AWS Cost Explorer** (or cloud billing equivalents) and break down granular costs by service, usage type, and region.
2. Group spending metrics by resource cost **tags** to pinpoint the exact engineering squad or environment responsible.
3. Look for typical architectural waste: idle or unattached EBS volumes, orphan Elastic IPs, forgotten NAT Gateways, or missing lifecycle policies on S3 buckets.


* **17. A production Kubernetes cluster is unstable—pods aren’t pulling images, and some are evicted. What is your approach?**
* **Image Pull Issues:** Run `kubectl describe pod` to check for `ErrImagePull` or `ImagePullBackOff`. Check for typos in the tag, image registry outages, or missing image pull secrets (`imagePullSecrets`).
* **Pod Evictions:** Run `kubectl describe node` to check for **DiskPressure** or **MemoryPressure**. The control plane evicts pods when nodes run out of physical disk or RAM.
* **Prevention:** Enforce mandatory resource `requests` and `limits` across your manifests, deploy cluster autoscaling, and implement `PodDisruptionBudgets` to guarantee service availability.



---

## 🐍 Automation Scripting

* **14. Can you write a Python script to back up files older than 30 days?**
```python
import os
import shutil
import time

src = "/path/to/source"
dst = "/path/to/backup"
seconds_in_30_days = 30 * 86400
now = time.time()

# Ensure backup directory exists
os.makedirs(dst, exist_ok=True)

for file in os.listdir(src):
    path = os.path.join(src, file)
    # Check if it's a file and if its modification time is older than 30 days
    if os.path.isfile(path) and (now - os.path.getmtime(path)) > seconds_in_30_days:
        shutil.copy2(path, dst)
        print(f"Backed up: {file}")

```