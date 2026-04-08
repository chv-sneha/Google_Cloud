# Identity and Access Management (IAM) – Google Cloud Fundamentals

## Introduction

When an organization has many folders, projects, and resources in Google Cloud, it becomes important to control who can access what. Google Cloud provides Identity and Access Management (IAM) to manage this.

IAM allows administrators to define policies that control:
- Who can access resources
- What actions they can perform
- Which resources they can access

In simple terms:

Who → Can do what → On which resource

---

# IAM Policy Components

An IAM policy has three main parts.

1. Principal (Who)
2. Role (What they can do)
3. Resource (Where the action applies)

---

# Principal (Who)

The entity that receives access is called a **principal**.

Examples of principals include:

- Google Account (individual user)
- Google Group (collection of users)
- Service Account (application or service identity)
- Cloud Identity Domain (organization identity)

Each principal normally has a **unique identifier**, usually an email address.

Example:
user@example.com

---

# Role (What they can do)

The actions that a principal can perform are defined by a **role**.

A role is a **collection of permissions**.

Permissions allow specific actions on resources.

For example, managing virtual machines may require permissions such as:

- Create virtual machine
- Delete virtual machine
- Start virtual machine
- Stop virtual machine
- Modify virtual machine configuration

Instead of assigning these permissions individually, they are grouped into a **role**.

When a role is assigned to a principal, the principal receives **all permissions included in that role**.

---

# IAM Policy Inheritance

IAM policies follow the **Google Cloud resource hierarchy**.

When a role is assigned at a higher level, it is automatically inherited by lower levels.

Example:

- Role applied at organization level → applies to all folders, projects, and resources
- Role applied at folder level → applies to all projects and resources in that folder
- Role applied at project level → applies to all resources inside that project

This inheritance makes access management easier across large infrastructures.

---

# Deny Policies

IAM also supports **deny policies**.

Deny policies explicitly prevent principals from using certain permissions.

Important rule:

Deny policies are always checked **before allow policies**.

This means that even if a user has permission through a role, a deny policy can override and block that permission.

Like other policies, deny policies are also **inherited through the resource hierarchy**.

---

# Types of IAM Roles

Google Cloud IAM provides three main types of roles.

1. Basic Roles
2. Predefined Roles
3. Custom Roles

---

# Basic Roles

Basic roles are broad roles that apply to **all resources in a project**.

Basic roles include:

- Owner
- Editor
- Viewer
- Billing Administrator

## Viewer

Viewer role allows users to:
- View resources
- Access resource information

However, they **cannot modify resources**.

## Editor

Editor role allows users to:
- View resources
- Modify resources

Editors cannot manage IAM permissions or billing settings.

## Owner

Owner role provides the highest level of access.

Owners can:
- View resources
- Modify resources
- Manage IAM roles and permissions
- Configure billing

## Billing Administrator

Billing administrators manage **billing and payment settings**.

They can:
- View billing data
- Manage billing accounts

However, they **cannot modify project resources**.

---

# Limitation of Basic Roles

Basic roles are often **too broad**, especially when multiple people are working on projects containing sensitive data.

Because of this, organizations often prefer **more precise roles**.

---

# Predefined Roles

Predefined roles are roles created by Google for specific services.

Each Google Cloud service provides predefined roles that include the exact permissions needed for that service.

Example: Compute Engine

Compute Engine provides roles such as:

Compute Instance Admin (instanceAdmin)

This role allows a user to manage virtual machine instances.

Predefined roles offer **more precise permission control** than basic roles.

They can be applied at:

- Organization level
- Folder level
- Project level

---

# Custom Roles

Sometimes predefined roles still do not provide the exact permissions required.

In such cases, organizations can create **custom roles**.

Custom roles allow administrators to select **specific permissions**.

Example:

An organization might create a role called:

instanceOperator

This role may allow users to:
- Start virtual machines
- Stop virtual machines

But **not modify or reconfigure them**.

---

# Principle of Least Privilege

Many organizations follow the **least-privilege model**.

This means:

Each user receives **only the permissions required to perform their job**, and nothing more.

Benefits include:

- Improved security
- Reduced risk of accidental changes
- Better protection of sensitive resources

---

# Important Notes About Custom Roles

Before creating custom roles, two important points should be considered:

1. Administrators must manage and maintain the permissions included in custom roles.
2. Custom roles can only be applied at:
   - Organization level
   - Project level

Custom roles **cannot be applied at the folder level**.

---

# Key Takeaway

IAM is the central system for managing access control in Google Cloud.

It helps organizations define:

- Who can access resources (principals)
- What actions they can perform (roles)
- Where access applies (resource hierarchy)

Using IAM properly ensures secure and well-managed cloud environments.