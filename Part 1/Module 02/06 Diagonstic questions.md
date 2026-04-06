# Google Cloud Associate Cloud Engineer
## Diagnostic Questions – Explanations

These notes include:
- Question
- Options
- Correct Answer
- Justification

Source material: Associate Cloud Engineer training module on planning and configuring cloud solutions. :contentReference[oaicite:0]{index=0}

---

# Question 1

**Cymbal Superstore’s supply chain application frequently analyzes large amounts of data for dashboards. What storage class is suitable?**

## Options

A. Coldline  
B. Standard  
C. Archive  
D. Nearline  

## Correct Answer
**B. Standard**

## Justification

Standard storage is designed for **frequently accessed data** and analytics workloads.

Dashboards require **regular data access**, so "hot storage" is required.

### Why others are incorrect

Coldline  
Used for data accessed **once every 90 days**.

Nearline  
Used for data accessed **once per month**.

Archive  
Used for **long-term archival data**, accessed once per year.

Since the data is analyzed frequently, **Standard storage is the correct choice**. :contentReference[oaicite:1]{index=1}

---

# Question 2

**You want to develop quickly, focus on code, and ensure portability. What should you do?**

## Options

A. Code your solution in Cloud Run functions  
B. Package code into a container and deploy to Cloud Run  
C. SSH into Compute Engine and run code  
D. Deploy using kubectl on GKE  

## Correct Answer

**B. Package code into a container and deploy to Cloud Run**

## Justification

Cloud Run allows you to:

- Deploy **containerized applications**
- Focus on **code instead of infrastructure**
- Maintain **portability across environments**

### Why others are incorrect

Cloud Run functions  
Designed for **event-driven functions**, not full container apps.

Compute Engine  
Requires managing **VM infrastructure**, which contradicts the requirement to focus on code.

GKE  
Requires managing **cluster resources**, which increases operational complexity.

Therefore **Cloud Run best satisfies portability + fast development**. :contentReference[oaicite:2]{index=2}

---

# Question 3

**You want to deploy microservices with container control, autoscaling, and reliability without managing the control plane.**

## Options

A. Compute Engine  
B. Google Kubernetes Engine  
C. App Engine  
D. Cloud Run  

## Correct Answer

**B. Google Kubernetes Engine**

## Justification

GKE provides:

- Container orchestration
- Automatic scaling
- High availability
- Managed Kubernetes control plane

This means **Google manages the control plane**, but you control container deployments.

### Why others are incorrect

Compute Engine  
You must manually manage infrastructure and container orchestration.

App Engine  
Does not provide control over container orchestration.

Cloud Run  
Abstracts container orchestration and does not provide full container management.

Therefore **GKE is the correct solution for microservices orchestration**. :contentReference[oaicite:3]{index=3}

---

# Question 4

**An application runs on a customized Ubuntu environment. It must be migrated quickly with minimal code changes.**

## Options

A. Deploy to App Engine  
B. Create Compute Engine VMs and migrate  
C. Deploy container to Cloud Run  
D. Deploy on Kubernetes cluster  

## Correct Answer

**B. Create Compute Engine VMs and migrate**

## Justification

Compute Engine allows:

- Full control of OS
- Custom dependencies
- Lift-and-shift migration

This enables migration **without rewriting the application**.

### Why others are incorrect

App Engine  
Requires adapting the application to the platform.

Cloud Run  
Requires containerization.

Kubernetes  
Requires containerization and cluster setup.

Therefore **Compute Engine is best for quick migration with minimal changes**. :contentReference[oaicite:4]{index=4}

---

# Question 5

**Cymbal Superstore needs to analyze quarterly sales using SQL.**

## Options

A. Cloud SQL  
B. BigQuery  
C. Spanner  
D. Firestore  

## Correct Answer

**B. BigQuery**

## Justification

BigQuery is a **serverless data warehouse optimized for analytical queries**.

It is ideal for:

- Historical data analysis
- Large datasets
- SQL-based analytics

### Why others are incorrect

Cloud SQL  
Optimized for **transactional workloads**, not large analytics queries.

Spanner  
Used for **globally distributed relational databases**, not analytical queries.

Firestore  
NoSQL document database, not designed for SQL analytics.

Thus **BigQuery is best for data analytics**. :contentReference[oaicite:5]{index=5}

---

# Question 6

**Which storage class should be used when data is frequently accessed?**

## Options

A. Archive  
B. Coldline  
C. Nearline  
D. Standard  

## Correct Answer

**D. Standard**

## Justification

Standard storage is intended for:

- Frequently accessed data
- Active workloads
- Real-time analysis

### Why others are incorrect

Nearline  
Designed for **monthly access**.

Coldline  
Designed for **quarterly access**.

Archive  
Designed for **yearly access**.

Therefore **Standard storage is correct**. :contentReference[oaicite:6]{index=6}

---

# Question 7

**Which two storage solutions support historical time-based analytical dashboards?**

## Options

A. BigQuery  
B. Cloud Storage  
C. Firestore  
D. Cloud SQL  
E. Bigtable  

## Correct Answers

**A. BigQuery**  
**E. Bigtable**

## Justification

BigQuery  
Best for **large-scale analytics queries**.

Bigtable  
Optimized for **time-series and large datasets**.

### Why others are incorrect

Cloud Storage  
Object storage, not designed for analytics queries.

Firestore  
Document database for applications.

Cloud SQL  
Relational transactional database.

Thus **BigQuery + Bigtable fit analytical time-series workloads**. :contentReference[oaicite:7]{index=7}

---

# Question 8

**You need a secure, low-cost regional load balancing solution for a web application.**

## Correct Answer

**Standard tier regional external Application Load Balancer + regional internal Application Load Balancer**

## Justification

- Traffic originates from one region.
- Standard tier reduces cost.
- Application Load Balancer handles HTTP/HTTPS.

Internal load balancer manages communication between application tiers.

---

# Question 9

**Which load balancing option operates at Layer 7?**

## Options

A. Global Application Load Balancer  
B. Global proxy Network Load Balancer  
C. Regional passthrough Network Load Balancer  
D. Regional internal proxy Network Load Balancer  

## Correct Answer

**A. Global Application Load Balancer**

## Justification

Layer 7 load balancers work with:

- HTTP
- HTTPS

They can inspect:

- URLs
- headers
- cookies

Application Load Balancer operates at **Layer 7**, while network load balancers operate at **Layer 4**. :contentReference[oaicite:8]{index=8}

---

# Key Exam Rules

Remember these decision shortcuts:

Compute Engine → OS control required  
GKE → container orchestration  
Cloud Run → serverless containers  
App Engine → code-only deployment  

Cloud SQL → transactional database  
BigQuery → analytics warehouse  
Bigtable → time-series big data  

Standard storage → frequently accessed data  

Application Load Balancer → Layer 7

---