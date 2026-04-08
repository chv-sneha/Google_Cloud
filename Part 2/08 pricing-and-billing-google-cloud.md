# Pricing and Billing – Google Cloud Fundamentals

## Introduction

Google Cloud provides a **flexible pricing model** that allows customers to pay only for the resources they use.

The pricing system includes features such as:

- Per-second billing
- Automatic discounts
- Custom machine configurations
- Budget alerts and cost monitoring
- Resource quotas to prevent overuse

These features help organizations **control costs and optimize spending**.

---

# Per-Second Billing

Google was the **first major cloud provider** to introduce **per-second billing** for its compute infrastructure.

This means users are charged **only for the exact time resources are used**, rather than paying for full hours.

Services that support per-second billing include:

- **Compute Engine**
- **Google Kubernetes Engine (GKE)**
- **Dataproc**
- **App Engine Flexible Environment VMs**

### Benefits

- More accurate billing
- Reduced cost for short workloads
- Efficient resource usage

---

# Sustained-Use Discounts

Google Cloud provides **automatic sustained-use discounts** for Compute Engine virtual machines.

These discounts apply when a VM runs for a **significant portion of a billing month**.

### How it works

- If a VM runs **more than 25% of the month**
- Google automatically applies a **discount**
- The discount increases **for every additional minute the instance runs**

### Key Advantage

- No manual configuration required  
- Discounts are **applied automatically**

---

# Custom Virtual Machine Types

Compute Engine allows users to create **custom VM types**.

This means users can choose **specific combinations of vCPU and memory** instead of selecting predefined machine types.

### Benefits

- Optimize resources for specific workloads
- Avoid paying for unused capacity
- Improve cost efficiency

---

# Pricing Calculator

Google Cloud provides an **online pricing calculator** to estimate the cost of cloud resources.

The calculator helps users:

- Estimate infrastructure costs
- Plan budgets for workloads
- Compare configurations before deployment

Calculator link:
https://cloud.google.com/products/calculator


---

# Budgets and Alerts

To prevent unexpected costs, Google Cloud allows users to create **budgets and alerts**.

Budgets can be created at:

- **Billing account level**
- **Project level**

### Budget Types

Budgets can be:

- A **fixed spending limit**
- A **percentage of previous month’s spending**

### Alerts

Users can configure alerts when spending approaches the budget.

Example:

- Budget limit: **$20,000**
- Alert threshold: **90%**
- Notification occurs when spending reaches **$18,000**

Common alert levels:

- **50%**
- **90%**
- **100%**

Alerts can also be **customized**.

---

# Cost Reports

Google Cloud Console provides a **Reports tool**.

Reports help users:

- Visualize spending
- Track costs by **project**
- Track costs by **service**

This helps organizations **monitor and analyze cloud expenses**.

---

# Quotas

Google Cloud uses **quotas** to prevent excessive resource usage.

Quotas protect against:

- Accidental overuse
- System errors
- Malicious attacks

Quotas are applied at the **project level**.

There are **two types of quotas**.

---

# Rate Quotas

Rate quotas limit **how frequently an operation can occur within a specific time period**.

Example:

- Google Kubernetes Engine allows **3000 API calls**
- From each project
- Every **100 seconds**

After the time period ends:

- The quota **automatically resets**

---

# Allocation Quotas

Allocation quotas limit the **total number of resources** that can exist in a project.

Example:

- A Google Cloud project can have **up to 15 Virtual Private Cloud (VPC) networks** by default.

---

# Changing Quotas

All projects begin with **default quota limits**.

If more resources are required:

- Users can **request quota increases**
- Requests are made through **Google Cloud Support**

---

# Key Takeaway

Google Cloud pricing helps organizations manage costs effectively through:

- **Per-second billing**
- **Automatic sustained-use discounts**
- **Custom VM configurations**
- **Budget alerts and reports**
- **Resource quotas for protection**