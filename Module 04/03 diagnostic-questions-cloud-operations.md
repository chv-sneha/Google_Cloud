# Google Cloud Diagnostic Questions – Study Notes

These are notes from the **Google Cloud Engineering Certificate – Diagnostic Questions**.

---

# 1. View Available Snapshots using CLI

**Question**

You want to view a description of your available snapshots using the command line interface (CLI). What `gcloud` command should you use?

**Options**

- gcloud compute snapshots get  
- gcloud compute list snapshots  
- gcloud snapshots list  
- gcloud compute snapshots list  

**Correct Answer**

```bash
gcloud compute snapshots list
```

**Explanation**

`gcloud` commands follow this structure:

```
gcloud <group> <subgroup> <command>
```

Example:

| Part | Value |
|-----|------|
| Group | compute |
| Subgroup | snapshots |
| Command | list |

---

# 2. GKE Internal Application Load Balancer

**Question**

Cymbal Superstore’s GKE cluster requires an **internal Application Load Balancer**.  
You are creating configuration files for this resource.

**Options**

- Annotate your ingress object with an `ingress.class` of “gce.”
- Annotate your service object with a **NEG reference**
- Implement custom static routes in your VPC
- Configure your service object with `type: LoadBalancer`

**Correct Answer**

```
Annotate your service object with a "neg" reference
```

**Explanation**

Internal load balancing requires:

- **VPC-native clusters**
- **Alias IP ranges**
- **Network Endpoint Groups (NEG)**

---

# 3. Monitoring CPU Usage with Alerting Policy

**Scenario**

Cymbal Superstore’s supply chain management system needs monitoring.

Requirements:

- Monitor **CPU usage**
- Region: **us-central1**
- Trigger alert if CPU **> 60%**
- Duration: **5 minutes**

**Correct Configuration**

| Setting | Value |
|------|------|
| Resource Type | VM instance |
| Metric | CPU utilization |
| Trigger | If any time series violates |
| Condition | Above |
| Threshold | 0.60 |
| Duration | 5 minutes |

---

# 4. Lifecycle Rule for Storage Class Change

**Question**

You want to implement a lifecycle rule that changes storage type:

```
Standard → Nearline
```

after a **specific date**.

Pick **two conditions**.

**Options**

- IsLive  
- Age  
- NumberofNewerVersions  
- MatchesStorageClass  
- CreatedBefore  

**Correct Answers**

```
MatchesStorageClass
CreatedBefore
```

**Explanation**

| Condition | Purpose |
|------|------|
| MatchesStorageClass | Selects objects with Standard storage |
| CreatedBefore | Specifies a date condition |

---

# 5. Expanding Subnet IP Range

**Scenario**

Subnet:

```
mysubnet
IP range: 10.1.2.0/24
```

Requirement:

Support **up to 2000 devices**.

**Correct Command**

```bash
gcloud compute networks subnets expand-ip-range mysubnet \
--region us-central1 \
--prefix-length 21
```

**Explanation**

| Prefix | Available IPs |
|------|------|
| /24 | 256 |
| /21 | 2046 |

Thus `/21` supports ~2000 devices.

---

# 6. Declarative Kubernetes Object Management

**Question**

What is the declarative way to initialize and update Kubernetes objects?

**Options**

- kubectl run  
- kubectl replace  
- kubectl create  
- kubectl apply  

**Correct Answer**

```bash
kubectl apply
```

**Explanation**

`kubectl apply`:

- Creates objects
- Updates existing objects
- Uses **manifest YAML files**

---

# 7. Kubernetes Object for Cluster Access

**Question**

What Kubernetes object provides access to logic running in your cluster via endpoints you define?

**Options**

- Deployments  
- Services  
- Pods  
- Pod templates  

**Correct Answer**

```
Services
```

**Explanation**

Services:

- Expose pods
- Use **labels/selectors**
- Provide **stable network endpoints**

Example:

```yaml
selector:
  app: backend
```

---

# 8. Limiting Database Connections in Cloud Run

**Scenario**

You have a **Cloud Run service with a database backend**.

Goal:

Limit the number of connections to the database.

**Options**

- Set Max instances  
- Set CPU Utilization  
- Set Min instances  
- Set Concurrency settings  

**Correct Answer**

```
Set Max instances
```

**Explanation**

`Max instances` limits:

- Number of Cloud Run containers
- Number of database connections
- Infrastructure cost

---

# 9. Deleting Scheduled Snapshots

**Scenario**

You try to delete a **scheduled snapshot**, but it fails.

**Options**

- Restore snapshot to persistent disk first
- Delete object snapshot was created from
- Detach snapshot schedule before deleting it
- Delete downstream incremental snapshots

**Correct Answer**

```
Detach the snapshot schedule before deleting it
```

**Explanation**

You **cannot delete a snapshot schedule** if it is still attached to a persistent disk.

Steps:

1. Detach schedule from disk
2. Delete schedule

---

# Quick Revision Summary

| Topic | Key Command / Concept |
|------|------|
| Snapshot listing | `gcloud compute snapshots list` |
| GKE internal LB | Service NEG annotation |
| CPU monitoring | Alert if CPU > 0.60 for 5 min |
| Storage lifecycle | MatchesStorageClass + CreatedBefore |
| Subnet expansion | `/21` prefix |
| Kubernetes declarative | `kubectl apply` |
| Pod exposure | Services |
| Cloud Run DB protection | Max instances |
| Snapshot deletion | Detach schedule first |

---

**Author:** Sneha  
**Purpose:** Quick revision for **Google Cloud Associate Cloud Engineer preparation** 🚀