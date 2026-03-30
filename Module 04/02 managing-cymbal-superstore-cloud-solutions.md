# Managing Cymbal Superstore’s Cloud Solutions
## Associate Cloud Engineer – Cloud Operations (Section 4)

---

# 1. Transition of Responsibilities

After Cymbal Superstore’s cloud solutions are **deployed and implemented**, the role of an **Associate Cloud Engineer** shifts to:

**Maintaining successful cloud operations.**

This involves managing the infrastructure that was deployed earlier.

Main resources that must be managed:

- Compute resources
- Storage resources
- Networking resources
- Monitoring
- Logging

---

# 2. Operational Responsibilities of an Associate Cloud Engineer

To ensure successful operations, an Associate Cloud Engineer must:

- Manage cloud resources used by applications
- Maintain system reliability and availability
- Monitor system performance
- Track system logs
- Manage infrastructure changes

A key tool used for operations:

**Google Cloud Observability**

Used for:
- Monitoring system performance
- Logging system events

---

# 3. Supply Chain Management Application

### Location
The supply chain application resources are deployed close to:

**Minneapolis, Minnesota (Cymbal Superstore HQ)**

### Compute Architecture
The application is built using:

**Compute Engine**

### Scaling and Availability

The application uses:

**Managed Instance Groups (MIGs)**

Benefits of MIGs:

- Automatic scaling
- High availability
- Resilience to **zonal outages**

---

# 4. Instance Template Updates in Managed Instance Groups

Managed Instance Groups use an **instance template** to define VM configuration.

Sometimes the template needs to be modified.

Common reasons include:

### Operating System Updates
Updating the OS used by VM instances.

### A/B Testing or Canary Testing
Testing new application features on a subset of instances.

### Disk Configuration Changes
Changing:

- Disk type
- Attached disks

---

# 5. Propagating Template Changes

When an instance template is updated:

➡ The update must be **propagated to all VM instances in the managed instance group**.

This ensures every instance uses the updated configuration.

---

# 6. Ecommerce Application Architecture

Cymbal Superstore’s ecommerce application is implemented using:

**Google Kubernetes Engine (GKE)**

Applications run inside:

**Kubernetes Pods**

---

# 7. Managing External Connectivity

An Associate Cloud Engineer may need to configure and monitor **external connectivity**.

The solution used:

**External HTTP(S) Load Balancer**

Key features:

| Feature | Description |
|------|------|
| Global IP | Advertises a single global IP address |
| Content proximity | Serves content close to the end user |
| Global backend routing | Routes traffic to globally available backends |

---

# 8. Transportation Management Application

The transportation application processes **sensor data**.

Architecture components:

- Cloud Run Functions
- Dataflow pipeline
- Bigtable database

---

# 9. Transportation Data Processing Workflow

1. Sensor data arrives.
2. Cloud Run Functions monitor incoming data.
3. Dataflow pipeline processes the data.
4. Dataflow pipeline uses a **sink** to store processed data in **Bigtable**.

---

# 10. Role in Data Pipeline Operations

An Associate Cloud Engineer may support the **data engineer** responsible for building pipelines.

Responsibilities may include providing information about:

- Data sources
- Data sinks

These components are required for configuring the **Dataflow pipeline**.

---

# 11. Monitoring Data Streams

Operational tasks include:

- Monitoring incoming data streams
- Managing Cloud Run function instances
- Ensuring pipeline processing runs correctly

---

# 12. Querying Bigtable Data Using BigQuery

Bigtable data can be queried using:

**BigQuery SQL**

This is done by defining an **external table**.

---

# 13. Steps to Query Bigtable Data from BigQuery

### Step 1 – Create Table Definition File

Create a **table definition file** containing:

- URI of the Bigtable table
- Column families
- Column definitions

The table definition file is written in:

**JSON format**

---

### Step 2 – Create External Table Reference

Use the **bq command line tool**.

Example command: bq mk

This creates the **external table reference**.

---

### Step 3 – Query the Data

After creating the external table:

BigQuery SQL can be used to query the Bigtable data.

---

# Quick Architecture Overview

| Application | Compute | Processing | Storage |
|---|---|---|---|
| Supply Chain | Compute Engine (Managed Instance Groups) | — | Cloud SQL |
| Ecommerce | Google Kubernetes Engine (Pods) | — | Spanner |
| Transportation | Cloud Run Functions | Dataflow | Bigtable |

---