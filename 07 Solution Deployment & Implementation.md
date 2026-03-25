# Google Cloud Associate Cloud Engineer Notes
## Solution Deployment & Implementation

These notes summarize how an **Associate Cloud Engineer (ACE)** deploys and implements cloud resources in Google Cloud.

---

# 1. Deployment Phase in Cloud Architecture

After designing the architecture and selecting services, the next step is **deploying and implementing the resources**.

In this stage, the engineer:

- Deploys compute services
- Configures networking
- Implements databases
- Connects services securely
- Ensures the system meets application requirements

The goal is to **translate architecture design into working cloud infrastructure**.

---

# 2. Responsibilities of an Associate Cloud Engineer

An ACE must know how to **deploy and manage core Google Cloud services**.

Main responsibilities include:

- Deploying compute infrastructure
- Implementing application services
- Managing databases
- Configuring networking
- Deploying solutions using automation tools
- Ensuring secure connectivity between services

---

# 3. Core Compute Services

An Associate Cloud Engineer should understand how to implement and deploy the following compute services.

---

## 3.1 Compute Engine

Compute Engine provides **virtual machines (VMs)** in Google Cloud.

It is used when applications require:

- Full control over the operating system
- Custom software environments
- Traditional server-based applications

### Key VM Configuration Settings

When creating a VM instance, the following parameters must be defined:

- **Instance name** – unique name for the VM
- **Region** – geographic location of the resource
- **Zone** – specific location within the region
- **Machine type** – CPU and memory configuration
- **Boot disk** – operating system and storage
- **Network settings** – VPC and subnet configuration
- **Additional disks** – persistent storage attached to the VM

---

## 3.2 Google Kubernetes Engine (GKE)

Google Kubernetes Engine is a **managed Kubernetes service** used to run containerized applications.

It handles:

- Container orchestration
- Automatic scaling
- Deployment management
- Cluster maintenance

### Typical Use Case
Applications packaged in **Docker containers** that require scalable orchestration.

---

## 3.3 Cloud Run

Cloud Run is a **serverless compute platform** used to run containerized applications.

Characteristics:

- Fully managed
- Automatically scales based on traffic
- No infrastructure management required
- Charges only when the service runs

It is useful for **stateless microservices or APIs**.

---

## 3.4 Cloud Run Functions

Cloud Run Functions are **event-driven serverless functions**.

They execute code automatically when a specific event occurs.

### Examples of triggers

- Pub/Sub messages
- HTTP requests
- Storage events

These functions allow developers to run small pieces of code **without managing servers**.

---

# 4. Key Concepts When Deploying Compute Services

When deploying compute resources, engineers must understand several critical concepts.

---

## 4.1 Availability

Availability ensures that an application remains accessible to users.

Techniques used to improve availability include:

- Deploying services across multiple zones
- Using load balancers
- Creating redundant resources

---

## 4.2 Concurrency

Concurrency refers to the ability of a service to **handle multiple requests at the same time**.

This is important for high-traffic applications.

---

## 4.3 Connectivity

Connectivity defines how services communicate with each other.

Examples include:

- Application servers connecting to databases
- Services communicating through APIs
- Internal communication within a VPC network

---

## 4.4 Access Options

Access options define how users and services interact with resources.

Examples include:

- IAM roles
- Service accounts
- Authentication mechanisms

---

# 5. Data Storage Solutions in Google Cloud

Most cloud applications require data storage systems.

Google Cloud provides multiple database solutions designed for different use cases.

These databases fall into two major categories:

- **Relational databases**
- **NoSQL databases**

---

## 5.1 Relational Databases

Relational databases store structured data in **tables with defined schemas**.

### Example

Cloud SQL

Use cases include:

- Transactional applications
- Traditional enterprise systems

---

## 5.2 NoSQL Databases

NoSQL databases support flexible data structures and large-scale workloads.

Examples include:

- Bigtable
- Firestore
- Cloud Spanner

They are optimized for:

- Large datasets
- High throughput
- Horizontal scalability

---

# 6. Transactional vs Analytical Databases

Different databases are optimized for different types of workloads.

---

## Transactional Databases (OLTP)

Used for **real-time operations and transactions**.

Examples:

- Cloud SQL
- Cloud Spanner

---

## Analytical Databases (OLAP)

Used for **analyzing large volumes of data**.

Example:

BigQuery

BigQuery is Google Cloud’s **modern data warehouse**, used for analytics and business intelligence.

---

# 7. Databases with Global Availability

Some Google Cloud databases provide:

- Global distribution
- Low latency
- Horizontal scalability

Example:

Cloud Spanner

Cloud Spanner is designed for applications requiring **global consistency and scalability**.

---

# 8. Software-Defined Networking (SDN)

Networking configuration ensures that:

- Users can access the application frontend
- Backend services remain secure

Software-defined networking allows engineers to **control network behavior through software configuration**.

---

## Frontend Access

The frontend is the part of the application users interact with.

Access is typically provided through:

- External load balancers
- Public endpoints

---

## Backend Security

Backend components such as databases should be protected.

Security is implemented using:

- VPC networks
- Firewall rules
- Private connections

---

# 9. Infrastructure as Code (IaC)

Infrastructure as Code is a DevOps practice where infrastructure is deployed using **configuration files instead of manual configuration**.

### Advantages

- Reduces human errors
- Enables consistent deployments
- Allows version control through source repositories
- Speeds up infrastructure provisioning

---

# 10. Cymbal Superstore Cloud Architecture Example

The transcript describes how different applications use different Google Cloud services.

---

# 10.1 Ecommerce Application

Architecture components:

| Component | Google Cloud Service |
|-----------|---------------------|
| Container management | Google Kubernetes Engine |
| Database | Cloud Spanner |
| User access | External Application Load Balancer |
| Data analytics | BigQuery |

### Purpose

- Run ecommerce services using containers
- Store transactional data globally using Spanner
- Analyze historical sales data using BigQuery

---

# 10.2 Transportation Management System

This system processes **sensor data from transportation devices**.

### Data Processing Pipeline

Sensor Data  
→ Pub/Sub  
→ Cloud Run Function  
→ Dataflow  
→ Bigtable

### Process Explanation

1. Sensors send data.
2. Data is published to a **Pub/Sub topic**.
3. A **Cloud Run function** triggers when new messages arrive.
4. **Dataflow transforms and processes the data**.
5. Processed data is stored in **Bigtable**.

---

# 10.3 Supply Chain Application

Architecture components:

| Component | Google Cloud Service |
|-----------|---------------------|
| Compute layer | Managed Instance Groups |
| Compute platform | Compute Engine |
| Database | Cloud SQL |
| Internal communication | TCP within VPC |
| External access | Regional HTTPS Load Balancer |

### Key Idea

- Compute instances communicate with the database through **internal VPC networking**.
- Users access the application through a **load balancer**.

---

# 11. Methods to Interact with Google Cloud

There are **three main ways to deploy and manage resources in Google Cloud**.

---

# 11.1 Google Cloud Console

The Cloud Console is a **web-based graphical interface**.

Engineers can:

- Create resources
- Configure services
- Monitor infrastructure

Example: Creating a VM instance.

Configuration options include:

- Instance name
- Region and zone
- Machine configuration
- Boot disk
- Network settings
- Persistent storage

---

# 11.2 Command Line Interface (CLI)

Google Cloud provides the **gcloud command-line tool**.

Engineers can manage resources directly from the terminal.

### Ways to use the CLI

1. Install **Google Cloud SDK** on a local machine
2. Use **Cloud Shell**, a browser-based terminal with gcloud pre-installed

CLI allows automation and faster resource management.

---

# 11.3 Programmatic Access

Resources can also be deployed programmatically using:

- APIs
- SDKs
- Scripts

This approach is commonly used in:

- CI/CD pipelines
- automated infrastructure deployment

---

# 12. Deploying Cloud Run Functions

Cloud Run functions can be deployed directly from a **local directory containing the function code**.

Example deployment command:

```bash
gcloud functions deploy trans_mg_function \
--runtime python \
--trigger-topic TOPIC_NAME