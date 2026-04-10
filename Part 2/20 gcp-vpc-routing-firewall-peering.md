# Google Cloud – VPC Routing, Firewall, and Peering

## 1. Introduction

Google Cloud **Virtual Private Cloud (VPC)** includes built-in networking features that help manage communication between cloud resources securely and efficiently.

Unlike traditional physical networks, many networking components in Google Cloud are **automatically managed by the platform**, reducing the need for manual configuration.

Key VPC networking features include:

- Routing tables
- Distributed firewall
- Network tags
- VPC Peering

---

# 2. VPC Routing Tables

Similar to physical networks, **VPC networks contain routing tables**.

A routing table determines **where network traffic should go**.

### Important Feature

In Google Cloud, routing tables are **built-in**, meaning:

- Users **do not need to create or manage routers manually**
- Routing happens automatically within the network

### Purpose of Routing Tables

Routing tables are used to forward traffic between:

- Virtual machines in the same network
- Different subnetworks
- Different zones within the same region
- Different regions within the same VPC

This communication can happen **without using external IP addresses**.

---

# 3. Internal Traffic Communication

Because routing is managed inside the VPC:

- VM instances can communicate **privately**
- Traffic remains **inside the Google Cloud network**

Example communication:

```
VM1 → VM2 (same subnet)
VM1 → VM3 (different subnet)
VM1 → VM4 (different zone)
```

All communication can occur **without exposing resources to the public internet**.

---

# 4. VPC Firewall

Google Cloud VPC provides a **global distributed firewall**.

This firewall allows administrators to control **network traffic entering and leaving virtual machines**.

Firewall rules control two types of traffic:

| Type | Description |
|---|---|
| Ingress | Incoming traffic |
| Egress | Outgoing traffic |

Firewall rules allow administrators to **permit or block specific traffic types**.

---

# 5. Network Tags

Firewall rules can be applied using **network tags**.

A network tag is a label assigned to Compute Engine instances.

Instead of creating firewall rules for individual IP addresses, you can apply rules to **groups of instances using tags**.

### Example

Suppose all web servers are assigned the tag:

```
WEB
```

You can create a firewall rule:

Allow traffic on:

- Port 80 (HTTP)
- Port 443 (HTTPS)

For all instances with the tag **WEB**.

This rule automatically applies to **every VM with that tag**, regardless of its IP address.

---

# 6. VPC Peering

Each VPC belongs to a **Google Cloud project**.

However, organizations often use **multiple projects**.

Sometimes VPC networks in different projects must communicate with each other.

Google Cloud provides **VPC Peering** for this purpose.

### What VPC Peering Does

VPC Peering creates a **private connection between two VPC networks**.

Once peered:

- VMs in both networks can communicate
- Traffic stays within the **Google Cloud internal network**
- No public internet routing is required

Example:

```
Project A → VPC-A
Project B → VPC-B

VPC-A ⇄ VPC-B
```

This allows resources in different projects to communicate securely.

---

# 7. IAM Control Across Projects

In some cases, organizations want **fine-grained access control** between projects.

Google Cloud allows administrators to use **Identity and Access Management (IAM)** policies to control:

- Which users
- Which services
- Which resources

can interact with VPC resources in another project.

This ensures **secure cross-project networking**.

---

# 8. Key Takeaway

Google Cloud VPC networking includes built-in capabilities that simplify network management.

Important features include:

- **Automatic routing tables** for directing traffic
- **Global distributed firewall** for security control
- **Network tags** for managing firewall rules efficiently
- **VPC Peering** for communication between VPC networks across projects

These features allow organizations to create **secure, scalable, and flexible cloud networking architectures**.