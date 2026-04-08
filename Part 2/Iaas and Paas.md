# IaaS and PaaS – Google Cloud Fundamentals Notes

## Introduction

With the evolution of **virtualized data centers**, two major cloud service models were introduced:

- **Infrastructure as a Service (IaaS)**
- **Platform as a Service (PaaS)**

These models allow organizations to use cloud infrastructure in different ways depending on how much control and management they want.

---

# Infrastructure as a Service (IaaS)

Infrastructure as a Service (IaaS) provides **basic computing resources through the cloud**.

These resources are similar to the components of a physical data center but are delivered **virtually**.

IaaS provides:

- Compute power
- Storage
- Networking

These resources are organized into **virtual resources**, allowing users to build their own infrastructure in the cloud.

Example of Google Cloud IaaS service:

- **Compute Engine**

Compute Engine allows users to create and manage **virtual machines (VMs)** in the cloud.

### Key Characteristics of IaaS

- Provides **raw infrastructure**
- Users manage the **operating system, applications, and configurations**
- Infrastructure is **similar to a traditional data center but virtual**
- Customers **pay for the resources they allocate ahead of time**

---

# Platform as a Service (PaaS)

Platform as a Service (PaaS) provides a **development platform for building and running applications**.

Instead of managing infrastructure, developers focus mainly on **writing application code**.

In PaaS:

- The platform connects **application code to libraries**
- These libraries provide access to the infrastructure the application needs

This allows developers to focus more on **application logic rather than infrastructure management**.

Example of Google Cloud PaaS service:

- **App Engine**

App Engine allows developers to deploy applications without managing servers.

### Key Characteristics of PaaS

- Developers focus mainly on **application development**
- Infrastructure management is **handled by the cloud provider**
- Code is connected to libraries that manage infrastructure access
- Customers **pay only for the resources they actually use**

---

# Managed Infrastructure and Managed Services

As cloud computing evolved, organizations started moving toward **managed infrastructure and managed services**.

Managed services mean that the **cloud provider handles more of the infrastructure management tasks**.

Benefits of managed services:

- Companies spend **less time managing infrastructure**
- Companies spend **less money maintaining systems**
- Businesses can focus more on **their core goals**
- Products and services can be delivered **faster and more reliably**

---

# Serverless Computing

Serverless computing is the **next step in the evolution of cloud computing**.

In serverless computing:

- Developers **do not manage servers at all**
- The cloud provider handles **all infrastructure management**
- Developers only focus on **writing and deploying code**

This simplifies application development significantly.

### Serverless Technologies in Google Cloud

Google Cloud provides several serverless technologies.

Two examples are:

#### Cloud Run

Cloud Run allows users to:

- Deploy **containerized applications**
- Run **microservices-based applications**
- Use a **fully managed environment**

The infrastructure is automatically handled by Google Cloud.

---

#### Cloud Run Functions

Cloud Run functions allow developers to run **event-driven code**.

Characteristics:

- Code runs when an **event occurs**
- Uses a **pay-as-you-go model**
- Infrastructure management is completely automated

---

# Software as a Service (SaaS)

Another important cloud model is **Software as a Service (SaaS)**.

SaaS provides the **entire application stack as a service**.

This means:

- Users do not install the software locally
- Applications run **entirely in the cloud**
- Users access the application **through the internet**

In SaaS:

- The provider manages **everything**
- End users simply **use the application**

### Examples of SaaS from Google

Several Google applications are SaaS products.

Examples include:

- **Gmail**
- **Google Docs**
- **Google Drive**

These applications are part of **Google Workspace** and are accessed directly through a web browser.

---

# Summary

Cloud service models provide different levels of control and management.

Main cloud models:

- **IaaS** – Provides virtual infrastructure such as compute, storage, and networking.
- **PaaS** – Provides a platform for developers to build and run applications.
- **Serverless** – Removes the need to manage infrastructure entirely.
- **SaaS** – Provides complete applications that users access through the internet.

Each model allows organizations to choose **how much infrastructure management they want to handle**.