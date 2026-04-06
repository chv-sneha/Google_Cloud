# Planning Cloud Solutions – Cymbal Superstore Case Study

## Purpose of This Module
Learn how to **evaluate existing applications** and decide **which Google Cloud services to use when migrating to the cloud**.

As an **Associate Cloud Engineer**, your role is to **help implement the cloud architect’s design by configuring the required cloud resources**. :contentReference[oaicite:0]{index=0}

---

# 1. What Do You Evaluate Before Migrating an Application?

When planning a cloud solution, you mainly analyze **three areas**:

## 1. Compute (Where the application runs)

Google Cloud provides multiple compute options:

| Option | Description |
|------|-------------|
| Virtual Machines | Compute Engine instances |
| Containers | Kubernetes (GKE) |
| Serverless | Cloud Run, Functions |

### Decision Factors
- Level of **control needed**
- **Flexibility**
- **Team expertise**
- Application architecture

---

## 2. Data (How data is stored and processed)

You must understand **how the application uses data**.

Important questions to ask:

- Is the data **transactional or analytical**?
- Do we need a **relational database**?
- Do we need **NoSQL / non-relational storage**?
- What **latency and throughput** are required?

These factors determine the **database or storage service**.

---

## 3. Networking (How services communicate)

Key networking considerations:

- Does the application need **internet access**?
- Or only **internal private network access**?
- Will we use **load balancing**?
- How will we handle **failures or outages**?

Networking ensures **reliability, connectivity, and availability**.

---

# 2. Cymbal Superstore – Applications to Migrate

Cymbal Superstore has **3 applications** to migrate to Google Cloud.

---

# Application 1 — Ecommerce Web Application

### Description
- Used by customers to **view and order products**
- Already built using **containers**
- Needs:
  - **Global availability**
  - **Low latency**

### Selected Cloud Services

| Component | Google Cloud Service |
|-----------|---------------------|
| Compute | Google Kubernetes Engine (GKE) |
| Database | Cloud Spanner |
| Load balancing | External HTTP(S) Load Balancer |

### Why These Choices?

**GKE**
- Best for containerized applications.

**Cloud Spanner**
- Global database
- High scalability
- Low latency worldwide.

**External HTTP(S) Load Balancer**
- Distributes traffic across servers.
- Improves availability.

Implementation detail:
- Create **Ingress object with "gce" class** to generate load balancer automatically.

---

# Application 2 — Logistics & Truck Monitoring System

### Description
Tracks:
- Truck location
- Delivery status
- Mileage analysis
- Preventive maintenance

Current system uses:
- **On-premise message broker**

### Selected Cloud Architecture

| Step | Service Used |
|-----|--------------|
| Collect truck data | Pub/Sub |
| Process data | Cloud Run Functions |
| Data pipeline | Dataflow |
| Store sensor data | Bigtable |
| Analyze data | BigQuery |
| Visualization | Looker |

### Network Setup
- **Regional VPC**
- Monitoring done near headquarters.

---

# Application 3 — Supply Chain Application

### Description
Legacy application using:

- Linux
- Apache
- MySQL
- PHP

This is called a **LAMP Stack**.

### Selected Cloud Services

| Component | Service |
|----------|--------|
| Compute | Compute Engine (VMs) |
| Database | Cloud SQL (MySQL) |
| External Access | HTTPS |
| Internal Communication | Private connection between app and database |

### Reason
Since the app already runs on **virtual machines**, the easiest migration is **lift-and-shift to Compute Engine**.

---

# 3. Role of an Associate Cloud Engineer

Your responsibilities include:

- Configuring compute resources
- Setting up databases
- Implementing networking
- Creating load balancers
- Configuring pipelines and messaging systems
- Supporting the cloud architect’s design

---

# Key Takeaways

- Cloud migration requires analyzing **compute, data, and networking needs**.
- Different applications require **different cloud architectures**.
- Google Cloud provides services like:
  - GKE
  - Pub/Sub
  - Dataflow
  - Bigtable
  - BigQuery
  - Compute Engine
  - Cloud SQL

Each service is selected **based on application requirements**.

---