# Service Accounts – Google Cloud Fundamentals

## Introduction

Sometimes applications running in Google Cloud need to access other cloud services automatically.

Example:  
A program running on a **Compute Engine virtual machine (VM)** may need to regularly access **Cloud Storage, BigQuery, or other services**.

Instead of requiring a person to manually grant access every time the program runs, Google Cloud provides **Service Accounts**.

Service accounts allow applications or virtual machines to **authenticate and interact with other Google Cloud services automatically**, without human intervention.

---

# What is a Service Account?

A **service account** is a special type of Google account used by **applications or virtual machines instead of human users**.

It allows a program to:

- Authenticate securely
- Access other Google Cloud services
- Perform actions automatically

Service accounts are commonly used for **server-to-server communication**.

---

# Example Scenario

Imagine a **Compute Engine virtual machine** running an application.

The application needs to:

- Store data in **Cloud Storage**
- Access other cloud services regularly

Instead of giving internet users access or manually authorizing the VM each time, you can:

1. Create a **service account**
2. Assign permissions to that service account
3. Attach the service account to the VM

Now the VM can **securely access Cloud Storage using the service account**.

Only that VM will have access to the data.

---

# Service Account Authentication

Service accounts are identified by **email addresses**, similar to user accounts.

Example:

service-account-name@project-id.iam.gserviceaccount.com

However, unlike normal user accounts:

- Service accounts **do not use passwords**
- They authenticate using **cryptographic keys**

These keys allow secure communication between services.

---

# Permissions for Service Accounts

Service accounts receive permissions through **IAM roles**.

Example:

If a service account is assigned the role:

**Compute Engine Instance Admin**

Then the application running on the VM can:

- Create virtual machines
- Modify virtual machines
- Delete virtual machines

This means the application can perform actions on behalf of the service account.

---

# Managing Service Accounts

Service accounts must be **properly managed** to maintain security.

Different users in an organization may have different responsibilities.

Example:

- **Alice** manages service accounts and controls who can use them
- **Bob** only needs to view the list of service accounts

Google Cloud supports this through **IAM policies applied to service accounts**.

---

# Service Accounts as Resources

A service account is both:

- An **identity**
- A **Google Cloud resource**

Because it is also a resource, you can attach **IAM policies directly to it**.

Example permissions:

- Alice can have the **Editor role** on a service account
- Bob can have the **Viewer role**

This works the same way as assigning roles to any other Google Cloud resource.

---

# Key Takeaway

Service accounts allow applications and virtual machines to **securely interact with Google Cloud services without human intervention**.

Important points:

- Used for **machine-to-machine authentication**
- Identified by **email addresses**
- Use **cryptographic keys instead of passwords**
- Receive permissions through **IAM roles**
- Can have **IAM policies applied directly to them**