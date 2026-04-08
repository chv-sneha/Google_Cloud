# Cloud Identity – Google Cloud Fundamentals

## Introduction

When organizations first start using Google Cloud, it is common for users to log in using **personal Gmail accounts** and collaborate using **Google Groups**.

While this approach is easy to start with, it creates problems later because **user identities are not centrally managed**.

Example problem:

If an employee leaves the company, it becomes difficult to **quickly remove their access to cloud resources**.

To solve this issue, Google provides **Cloud Identity**.

---

# What is Cloud Identity?

**Cloud Identity** is a service that helps organizations **manage users, groups, and policies centrally**.

It allows administrators to:

- Manage user identities
- Control access to Google Cloud resources
- Organize users into groups
- Apply security and access policies

All of this can be done using the **Google Admin Console**.

---

# Centralized User Management

With Cloud Identity, administrators can manage users and groups in a **centralized system**.

This improves security and simplifies management.

Administrators can:

- Add new users
- Remove users
- Manage user permissions
- Control access to cloud resources
- Organize users into groups

---

# Integration with Existing Identity Systems

Cloud Identity allows organizations to use **existing identity systems**.

Users can log in using the **same credentials** they already use in systems such as:

- Active Directory
- LDAP

This means employees do not need to create **separate accounts for Google Cloud**.

---

# Managing Access When Employees Leave

One major advantage of Cloud Identity is **easy access control when employees leave the organization**.

Example workflow:

1. Employee leaves the company
2. Administrator logs into **Google Admin Console**
3. Administrator disables the user account
4. The user is automatically removed from groups and loses access

This ensures **immediate removal of access to cloud resources**.

---

# Editions of Cloud Identity

Cloud Identity is available in two editions:

### Free Edition

Provides basic features such as:

- User and group management
- Access control
- Identity management

### Premium Edition

Includes all free features plus additional capabilities such as:

- Mobile device management
- Advanced security controls

---

# Cloud Identity and Google Workspace

If an organization is already using **Google Workspace**, then Cloud Identity capabilities are **already included**.

Administrators can manage users and access through the **Google Admin Console** without needing a separate setup.

---

# Key Takeaway

Cloud Identity helps organizations **centrally manage users, groups, and access policies** for Google Cloud.

Benefits include:

- Centralized identity management
- Integration with existing identity systems
- Easier access control
- Improved security when employees join or leave an organization