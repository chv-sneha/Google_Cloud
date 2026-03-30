# Diagnostic Questions – Cymbal Superstore (Associate Cloud Engineer)

**Score:** 80%  
**Passing Score:** 80%  
**Result:** Passed

---

# 1. Updating OS in Managed Instance Groups

**Question**

The backend of Cymbal Superstore’s e-commerce system consists of managed instance groups.  
You need to update the operating system of the instances in an automated way using **minimal resources**. What do you do?

**Correct Answer**

Create a new instance template → Click **Update VMs** → Set update type to **PROACTIVE** → Click **Start**

**Explanation**

- Updating the instance template allows rolling updates.
- **Proactive update policy** automatically replaces instances with new configuration.
- Ensures automated OS updates without manual instance recreation.

---

# 2. Kubernetes Cluster for Pilot Project

**Question**

The development team needs a **small Kubernetes cluster for a pilot project**.

Requirements:
- Only available to team members
- Does not need high availability
- Developers must modify architecture easily

**Correct Answer**

Implement a **private standard zonal cluster in us-central1-a with a default pool and an Ubuntu image.**

**Explanation**

- **Zonal cluster** → simpler and cheaper (HA not required)
- **Private cluster** → restricted access
- **Standard mode** → allows customization
- **Ubuntu image** → supports custom packages

---

# 3. Loading Slowly Changing Data into BigQuery

**Question**

Marketing loads **hourly data into Cloud Storage** and needs to move it to BigQuery with **minimal cost and few steps**.

**Correct Answer**

Use **BigQuery Data Transfer Service** to schedule a transfer between Cloud Storage and BigQuery.

**Explanation**

- Simplest solution
- No custom code required
- Free service
- Automatically schedules transfers

---

# 4. Cloud SQL Automatic Failover

**Question**

You want to configure **automatic failover for Cloud SQL** during a zone outage.

Which `gcloud` argument should be used?

**Correct Answer**

`--availability-type`

**Explanation**

- Allows selecting **zonal or regional availability**
- **Regional availability** provides automatic failover to standby instance

---

# 5. Terraform Apply Command

**Question**

What does the `terraform apply` command do?

**Correct Answer**

Sets up resources requested in the Terraform configuration file.

**Explanation**

- Reads Terraform configuration
- Creates or updates infrastructure accordingly

---

# 6. VPC Network Type with Full IP Control

**Question**

Which VPC network type allows full control over **IP ranges and regional subnets**?

**Correct Answer**

Custom mode network

**Explanation**

Custom VPC networks allow:
- Manual subnet creation
- Control over subnet regions
- Custom IP ranges

---

# 7. Cloud Storage Bucket for US Users

**Question**

You need a bucket used by **New York and San Francisco users**, but **not London users**.

You do not plan to use ACLs.

**Correct Answer**

Run a `gcloud storage buckets create` command **without specifying `--location`.**

**Explanation**

- Default location becomes **US**
- Suitable for US-based users

---

# 8. Cloud Storage Trigger Event

**Question**

A Cloud Run function processes files added to a Cloud Storage bucket.  
Processing takes **less than 5 minutes**.

How should `--trigger-event` be configured?

**Correct Answer**

`--trigger-event google.storage.object.finalize`

**Explanation**

- Trigger fires when a **write to Cloud Storage is completed**
- Ensures the file upload is finished before processing

---

# 9. Deploying Containerized Web Application

**Question**

Requirements:

- Deploy containerized web app quickly
- No infrastructure management
- Pay only when requests occur
- Support custom packages

**Correct Answer**

Cloud Run

**Explanation**

Cloud Run:
- Fully serverless
- Runs containers
- Scales automatically
- Infrastructure abstracted

---

# 10. Migrating Medium MySQL Database

**Question**

Cymbal Superstore needs to migrate a **medium-sized MySQL database** with **user-defined functions**.

Goal:
- Fastest and most economical migration

**Correct Answer**

Configure a **Compute Engine VM with an N2 machine type**, install MySQL, and restore data.

**Explanation**

- N2 machine type is balanced
- Suitable for medium-large databases
- Provides required customization for user-defined functions

---

# Quick Concept Summary

| Topic | Key Service |
|------|-------------|
| VM scaling | Managed Instance Groups |
| Container orchestration | Kubernetes Engine |
| Serverless containers | Cloud Run |
| Data transfer | BigQuery Data Transfer Service |
| Database failover | Cloud SQL regional availability |
| Infrastructure automation | Terraform |
| Networking | Custom VPC |
| Event-driven storage triggers | Cloud Run Functions |
| Database migration | Compute Engine + MySQL |

---