# Deploying and Implementing Cymbal Superstore’s Cloud Recommended Solutions
## Associate Cloud Engineer – Section 3 Notes

---

# 1. Context

- Cymbal Superstore’s cloud architecture has already been **planned and configured**.
- Resource entities and policies have already been **set up correctly**.
- Appropriate **Google Cloud products** have been selected for applications that will migrate to the cloud.

Next step:
**Deploy and implement the required cloud resources.**

Deployment converts the **planned architecture into real working infrastructure**.

---

# 2. Role of an Associate Cloud Engineer in Deployment

An Associate Cloud Engineer must know how to implement compute solutions such as:

- Compute Engine
- Google Kubernetes Engine (GKE)
- Cloud Run
- Cloud Run Functions

While deploying these services, engineers must understand:

### Availability
Ensuring services remain accessible and reliable.

### Concurrency
Number of requests a service can process at the same time.

### Connectivity
How services communicate with each other.

### Access Options
How users or systems access the services.

These factors determine how effectively the deployed infrastructure supports application needs.

---

# 3. Data Storage Requirements

Applications deployed in Google Cloud require **data storage systems**.

Google Cloud provides data solutions that support both:

### Relational Data Structures
- Structured schema
- Used for transactional workloads

### NoSQL Data Structures
- Flexible schema
- Designed for scalability

These systems support different types of workloads:

| Workload Type | Purpose |
|---|---|
| Transactional | Handles application operations |
| Analytical | Supports data analysis and reporting |

Some data solutions are optimized for:

- Low latency
- Global availability

---

# 4. Networking in Cloud Deployments

Correct implementation of **software-defined networking (SDN)** ensures:

### Application Frontends
Applications are accessible to users.

### Application Backends
Internal services remain secure and protected.

Networking enables:

- Communication between services
- Secure access to internal systems

---

# 5. DevOps Practice: Infrastructure as Code (IaC)

A common DevOps practice is deploying infrastructure **declaratively**.

Infrastructure is defined using **configuration files instead of manual setup**.

Key characteristics:

- Configuration stored in **source control**
- Infrastructure defined as code

Benefits:

- Reduces human errors
- Speeds up resource provisioning
- Enables repeatable deployments

Infrastructure as Code is an important tool for an Associate Cloud Engineer.

---

# 6. Cymbal Superstore Proposed Cloud Solutions

The case study includes **three main cloud solutions**.

---

# 6.1 Ecommerce Solution

### Compute
Google Kubernetes Engine (GKE)

Purpose:
- Container orchestration
- Running ecommerce services

### Database
Cloud Spanner

Characteristics:
- Globally available
- Horizontally scalable

### User Access
External Application Load Balancer

Purpose:
Routes user traffic to application services.

### Analytics
BigQuery

Purpose:
Analyze **historical sales data**.

---

# 6.2 Transportation Management System

Purpose:
Process **incoming transportation sensor data**.

Workflow:

1. Sensor data arrives.
2. Data is sent to a **Pub/Sub topic**.
3. Pub/Sub triggers a **Cloud Run Function**.
4. The function starts a **Dataflow job**.
5. Dataflow transforms the data.
6. Processed data is stored in **Bigtable**.

Components involved:

| Component | Purpose |
|---|---|
| Pub/Sub | Messaging system |
| Cloud Run Functions | Event-driven processing |
| Dataflow | Data transformation |
| Bigtable | Storage of processed data |

---

# 6.3 Supply Chain Application

### Compute Layer
Compute Engine

Uses:
**Managed Instance Groups**

Purpose:
Automatically manage and scale VM instances.

### Database Layer
Cloud SQL

Purpose:
Backend relational database for the application.

### Internal Connectivity

Connection between:

- Compute Engine instances
- Cloud SQL database

Communication method:

**TCP connection inside the VPC**

This ensures secure internal communication.

### External Access

Users access the application through:

**Regional HTTPS Load Balancer**

Purpose:
Route secure external traffic to the application.

---

# 7. Ways to Interact with Google Cloud

There are **three methods to deploy and manage resources**.

| Method | Description |
|---|---|
| Cloud Console | Web-based graphical interface |
| Command Line | gcloud CLI |
| Programmatic | APIs and SDKs |

---

# 8. Deploying Resources Using Cloud Console

Example:
Creating a **Compute Engine VM instance**.

Configuration settings required:

- Instance name
- Region
- Zone
- Machine configuration
- Boot disk
- Network settings
- Persistent disks

These parameters define the VM environment.

---

# 9. Deploying Resources Using CLI

Resources can also be deployed using the **gcloud command-line tool**.

Example:
Creating a **Cloud SQL instance**.

Required parameters:

- Instance name
- Resource configuration
- Region

Ways to access CLI:

### Local Machine
Install **Google Cloud SDK**.

### Cloud Shell
Browser-based terminal with **gcloud CLI preinstalled**.

---

# 10. Deploying Cloud Run Functions

Cloud Run Functions can be deployed from a **local directory containing function code**.

Example deployment configuration:

### Function Name
trans_mg_function

### Runtime
Defines programming language runtime.

Example:
--runtime python

### Trigger
Defines event source.

Example:
--trigger-topic <Pub/Sub topic>

---

# 11. Data Received by Cloud Run Function

When triggered by Pub/Sub, the function receives:

- Pub/Sub event data
- Message metadata

This enables the function to process incoming events.

---

# Quick Architecture Summary

| System | Compute | Database | Additional Services |
|---|---|---|---|
| Ecommerce | GKE | Spanner | External Load Balancer, BigQuery |
| Transportation | Cloud Run Functions | Bigtable | Pub/Sub, Dataflow |
| Supply Chain | Compute Engine (MIG) | Cloud SQL | HTTPS Load Balancer |

---