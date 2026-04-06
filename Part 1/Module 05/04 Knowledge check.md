
---

# 1. Account Type for Machine-to-Machine Communication

**Question**

What kind of account is meant for **machine-to-machine communication** in Google Cloud?

**Options**

- Service account  
- Cloud Identity account  
- Google Workspace account  
- User account  

**Correct Answer**

```
Service account
```

**Explanation**

A **Service Account** is used when **applications or services need to communicate with other Google Cloud services** without human interaction.

Example use cases:

- VM accessing **Cloud Storage**
- Cloud Run accessing **Cloud SQL**
- GKE workload accessing **Pub/Sub**

Communication flow:

```
Application / VM
      ↓
Service Account
      ↓
Google Cloud Service (API)
```

Service accounts provide:

- Identity for applications
- IAM-based permissions
- Secure service-to-service authentication

---

# 2. Credentials for Internal Application Authentication

**Question**

You are authenticating an application to service APIs where **both resources are inside Google Cloud**.

What type of credentials should you use?

**Options**

- Locally stored keys  
- User account credentials  
- Temporary credentials  
- API keys  

**Correct Answer**

```
Temporary credentials
```

**Explanation**

Best practice in Google Cloud is to use:

```
Temporary credentials from the environment’s service account
```

These credentials are automatically provided by the environment, such as:

- Compute Engine
- Cloud Run
- GKE
- App Engine

Benefits:

- No need to store credentials locally
- Automatically rotated and managed
- More secure than static keys

Example flow:

```
VM / Cloud Run
     ↓
Attached Service Account
     ↓
Temporary Access Token
     ↓
Access Google Cloud APIs
```

---

# Quick Revision

| Concept | Key Point |
|------|------|
| Machine-to-machine access | Use **Service Accounts** |
| Internal API authentication | Use **Temporary credentials** |
| Static credentials | Avoid storing locally |
| Best practice | Use environment-provided service account |

---

**Purpose:** Google Cloud Associate Cloud Engineer Exam Revision  
**Prepared for:** Sneha