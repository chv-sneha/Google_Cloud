# Google Cloud Resource Hierarchy – Google Cloud Fundamentals

## Introduction

Google Cloud has a **structured hierarchy** used to organize and manage cloud resources.

The hierarchy helps with:

- Managing resources
- Applying policies
- Controlling permissions
- Organizing projects within an organization

The Google Cloud resource hierarchy has **four levels**. :contentReference[oaicite:0]{index=0}

From **bottom to top** the levels are:

1. Resources  
2. Projects  
3. Folders  
4. Organization Node  

---

# 1. Resources

Resources are the **actual services or components** used in Google Cloud. :contentReference[oaicite:1]{index=1}

Examples of resources include:

- Virtual machines
- Cloud Storage buckets
- BigQuery tables
- Databases
- Networking components

Important point:

- **Every resource belongs to exactly one project.**

Resources cannot exist independently outside a project.

---

# 2. Projects

Projects are the **core unit of organization in Google Cloud**.

They are used to:

- Enable Google Cloud services
- Manage APIs
- Enable billing
- Add or remove collaborators
- Control access to resources

Each project is **separate and independently managed**.

Important characteristics:

- Each project has its own **billing and access control**
- Projects can have **different owners and users**
- All resources must belong to a **single project**

---

## Project Identifiers

Each project has **three identifying attributes**.

### 1. Project ID

- A **globally unique identifier**
- Assigned by Google
- **Cannot be changed after creation**
- Used when interacting with Google Cloud services

Because it cannot change, it is called **immutable**.

---

### 2. Project Name

- A **human-readable name**
- Created by the user
- **Does not have to be unique**
- **Can be changed anytime**

---

### 3. Project Number

- A **unique number assigned by Google**
- Mainly used **internally by Google Cloud**
- Helps track resources inside the system

---

# Google Cloud Resource Manager

Google Cloud provides a tool called **Resource Manager**.

Resource Manager helps manage projects **programmatically**.

Capabilities include:

- Listing all projects associated with an account
- Creating new projects
- Updating existing projects
- Deleting projects
- Recovering deleted projects

The Resource Manager API can be accessed using:

- **RPC API**
- **REST API**

---

# 3. Folders

Folders are the **third level** in the Google Cloud hierarchy. :contentReference[oaicite:2]{index=2}

Folders help **organize projects** and apply policies to groups of projects.

A folder can contain:

- Projects
- Other folders
- A combination of both

This allows organizations to create **structured hierarchies**.

---

## Why Folders Are Useful

Folders allow policies and permissions to be applied at a **group level**.

Important concept:

- **Policy inheritance**

This means:

- Policies applied to a folder automatically apply to **all projects inside the folder**.

Example:

If two projects belong to the same team:

- Both projects can be placed inside **one folder**
- Permissions are applied **once at the folder level**

This avoids:

- Repeating policies
- Configuration errors
- Extra administrative work

---

## Example Folder Structure

Organizations often structure folders based on **departments or teams**.

Example:
