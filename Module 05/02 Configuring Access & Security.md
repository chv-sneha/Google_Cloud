# Configuring Access & Security – IAM and Service Accounts (Cymbal Superstore)

## Overview

As **Cymbal Superstore** runs its applications on **Google Cloud**, an **Associate Cloud Engineer (ACE)** is responsible for continuously managing:

- **Identity and Access Management (IAM)**
- **Service Accounts**
- **Access permissions for applications and resources**

These tasks ensure that applications and services **securely communicate with other cloud services**.

---

# Role of an Associate Cloud Engineer

An **Associate Cloud Engineer** working on Cymbal Superstore’s cloud infrastructure must be able to:

- Manage **IAM roles and permissions**
- Configure **service accounts**
- Secure **application access to cloud services**
- Follow **best practices for authentication and authorization**

---

# Identity and Access Management (IAM)

IAM is used to **control access to Google Cloud resources**.

Key responsibilities include:

- Managing **who has access**
- Assigning **roles and permissions**
- Enforcing **security policies**

Earlier modules focused on IAM basics for **creating projects and accounts**.  
This module focuses on **managing access for running cloud applications**.

---

# Service Accounts

A **Service Account** is a special type of account used by **applications or virtual machines instead of human users**.

Purpose:

- Enable **secure machine-to-machine communication**
- Allow applications to access cloud services using **assigned permissions**

Example usage:

```
Application → Service Account → Cloud Service
```

---

# Example Scenario – Cymbal Superstore Supply Chain App

Cymbal Superstore has a **supply chain application** with the following architecture:

- **LAMP stack application**
- Runs on **Google Compute Engine VM instances**
- Uses **Cloud SQL** as the database

The application needs to **update inventory levels** in Cloud SQL.

To do this securely:

- The VM uses a **Service Account**
- The service account has **Cloud SQL permissions**
- The application communicates with Cloud SQL through that service account

---

# Purpose of Service Accounts

Service accounts enable:

- **Machine-to-machine communication**
- Secure access to Google Cloud APIs
- Permission-based access for applications

Example:

```
VM Instance → Service Account → Cloud SQL Database
```

---

# Steps to Configure a Service Account

## Step 1 – Create a Service Account

1. Go to your **Google Cloud Project**
2. Open **IAM & Admin**
3. Select **Service Accounts**
4. Click **Create Service Account**

Provide:

- Service account **name**
- **Email identifier**
- **Description**

Once created, the service account will appear in the **service accounts list**.

---

## Step 2 – Assign Permissions

Permissions determine **what the service account is allowed to do**.

Steps:

1. Click the **three-dot menu (⋮)** beside the service account
2. Select **Manage Permissions**
3. Add roles required by the application

Example permission used in the scenario:

```
Cloud SQL Instance User
```

This allows the application to interact with **Cloud SQL**.

---

## Step 3 – Attach the Service Account to a VM

When creating a **Compute Engine VM**, you can attach a service account.

Steps:

1. Create or edit a **VM instance**
2. Go to the **Identity and API Access section**
3. Select the **service account**
4. Save configuration

Once attached:

- The **VM**
- And all **applications running on it**

can use the **permissions of that service account**.

---

# Authentication vs Authorization

Both concepts are important for an Associate Cloud Engineer.

| Concept | Meaning |
|------|------|
| Authentication | Verifying identity (who you are) |
| Authorization | Determining what actions you can perform |

Example flow:

```
Application → Authenticates using service account
→ Authorized based on IAM roles
→ Access granted to Cloud SQL
```

---

# Key Takeaways

- **IAM manages access to resources**
- **Service accounts allow applications to access services securely**
- Applications use service accounts for **machine-to-machine communication**
- Service account setup involves **3 main steps**:
  1. Create service account
  2. Assign permissions
  3. Attach to VM

---

# Quick Revision

| Topic | Key Point |
|------|------|
| IAM | Controls resource access |
| Service Accounts | Used by applications instead of users |
| VM Access | Attach service account to VM |
| Permissions | Assigned through IAM roles |
| Security | Uses authentication and authorization |

---

**File name suggestion**

```
gcp-iam-service-accounts-notes.md
```

---

Author: Sneha  
Purpose: **Google Cloud Associate Cloud Engineer study notes**