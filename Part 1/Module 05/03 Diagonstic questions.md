# Google Cloud – IAM & Security Diagnostic Questions

**Platform:** Google Skills  
**Score:** 100%  
**Passing Score:** 80%  
**Status:** Passed ✅  

---

# 1. When Should You Use a Service Account?

**Question**

Which scenario is an example of when you should use a **service account**?

**Options**

- To directly access user data  
- For individual GKE pods  
- For development environments  
- For interactive analysis  

**Correct Answer**

```
For individual GKE pods
```

**Explanation**

When configuring access for **GKE workloads**, each pod can use a **dedicated service account**.

This is done using:

```
Workload Identity
```

This maps:

```
Kubernetes Service Account → Google Cloud Service Account
```

allowing pods to securely access Google Cloud resources.

---

# 2. Assigning IAM Roles for Projects in a Folder

**Scenario**

You want to assign IAM roles to **dev and prod projects** inside an **ecommerce folder**.

You receive an error when running:

```
set-iam-policy
```

You must follow **least privilege best practices**.

**Options**

- roles/iam.securityAdmin  
- roles/resourcemanager.folderIamAdmin for the ecommerce folder  
- roles/resourcemanager.organizationAdmin  
- resourcemanager.projects.setIamPolicy for each project  

**Correct Answer**

```
roles/resourcemanager.folderIamAdmin
```

**Explanation**

Granting **Folder IAM Admin** permission allows you to manage IAM policies for **all projects inside that folder**.

Benefits:

- Follows **least privilege**
- Avoids assigning permissions **project by project**
- Easier centralized permission management

---

# 3. Configuring Access from GKE to Cloud Spanner

**Scenario**

A **GKE cluster** supporting an ecommerce microservices application needs access to **Cloud Spanner**.

You must choose the proper account type to assign permissions.

**Options**

- Assign permissions through service account referenced by the application  
- Assign permissions through a Cloud Identity account  
- Assign permissions to a Google account  
- Assign permissions through a Google Workspace account  

**Correct Answer**

```
Assign permissions through service account referenced by the application
```

**Explanation**

Applications use **Service Accounts** to authenticate with Google Cloud services.

Service accounts provide:

- Identity for applications
- Access keys
- Controlled IAM permissions

Example flow:

```
Application → Service Account → Cloud Spanner
```

---

# 4. Secure Authentication for Mobile App Accessing Pub/Sub

**Scenario**

Cymbal Superstore is developing a **mobile app** to track delivery trucks in real time.

The app needs to securely access data from a **Pub/Sub topic**.

What authentication method should be used?

**Options**

- Environment provided service account  
- Service account key  
- API key  
- OAuth 2.0 user credentials  

**Correct Answer**

```
OAuth 2.0 user credentials
```

**Explanation**

Recommended Google Cloud architecture:

```
Mobile App
     ↓
OAuth 2.0 User Authentication
     ↓
Secure Backend Server
     ↓
Service Account
     ↓
Access Pub/Sub
```

Why this is recommended:

- API keys are **not secure for private data**
- Service account keys **should not be exposed in client apps**
- OAuth protects **user identity and tokens**

---

# 5. Updating Custom Roles for New Resources

**Scenario**

You created a **custom IAM role** for the dev/test environment.

Now the team is migrating from:

```
Cloud Functions → Cloud Run
```

Administrators need permissions for the new Cloud Run resources.

**Options**

- Copy role, modify copy, delete old role  
- Update the existing custom role locally and run update  
- Delete the role and recreate it  
- Create a new role and migrate users  

**Correct Answer**

```
Update the existing custom role locally and run update
```

**Explanation**

Recommended process for updating a **custom IAM role**:

1. Get the current role policy

```
gcloud iam roles describe
```

2. Modify the role **locally**

3. Update the role in Google Cloud

```
gcloud iam roles update
```

This avoids breaking existing permissions.

---

# Quick Revision Table

| Concept | Key Idea |
|------|------|
| Service Accounts | Used by applications to access cloud services |
| GKE Access | Use Workload Identity with service accounts |
| IAM Management | Use Folder IAM Admin for multiple projects |
| Mobile App Security | Use OAuth 2.0 authentication |
| Custom Role Updates | Update existing role using gcloud |

---

**Purpose:** Google Cloud Associate Cloud Engineer Exam Revision  
**Notes prepared for:** Sneha