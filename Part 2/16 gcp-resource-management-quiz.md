# Google Cloud Fundamentals – Resource Management Quiz Notes

# Question 1

Which of these values is globally unique, permanent, and unchangeable, but can be modified by the customer during creation?

Correct Answer: **Project ID**

Explanation:

- The **Project ID** is a globally unique identifier.
- It is **immutable**, meaning it cannot be changed after creation.
- However, the user can choose or modify it **during project creation**.
- It is commonly used when interacting with Google Cloud services and APIs.

Important comparison:

| Attribute | Description |
|---|---|
| Project ID | Globally unique and permanent |
| Project Name | User-friendly name that can be changed |
| Project Number | System-generated number used internally |

---

# Question 2

Choose the correct completion:

Services and APIs are enabled on a per-__________ basis.

Correct Answer: **Project**

Explanation:

In Google Cloud, services and APIs are enabled **per project**.

This means:

- Each project controls which APIs are active.
- Enabling a service in one project does **not enable it in other projects**.
- This provides better **resource isolation and management**.

Example:

If you enable the **Compute Engine API** in Project A, it will not automatically be enabled in Project B.

---

# Question 3

Select the list of IAM role types that are ordered from broadest to finest-grained.

Correct Answer:

**Basic roles → Predefined roles → Custom roles**

Explanation:

Google Cloud IAM roles are categorized based on their level of access.

| Role Type | Description |
|---|---|
| Basic Roles | Very broad permissions across many services |
| Predefined Roles | Service-specific roles created by Google |
| Custom Roles | User-created roles with specific permissions |

Details:

**Basic Roles**
- Owner
- Editor
- Viewer

These roles provide **broad access** across a project.

**Predefined Roles**

- Created by Google
- Designed for specific services like Compute Engine or Cloud Storage
- Provide more controlled access

**Custom Roles**

- Created by organizations
- Allow selecting **exact permissions**
- Support the **principle of least privilege**

---

# Key Takeaway

Important concepts reinforced in this quiz:

- **Project ID** is globally unique and immutable.
- Google Cloud **services and APIs are enabled per project**.
- IAM roles progress from **basic → predefined → custom** as access becomes more precise.