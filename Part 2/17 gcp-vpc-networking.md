# Google Cloud – Virtual Private Cloud (VPC) Networking

## 1. Introduction

In Google Cloud, **Compute Engine virtual machines communicate using Virtual Private Cloud (VPC) networks**.

When users start using Google Cloud, they typically either:

- Create their **own VPC network**, or
- Use the **default VPC network** created automatically inside a project.

VPC networking is the foundation that connects **VMs, storage, services, and the internet**.

---

# 2. What is a Virtual Private Cloud (VPC)

A **Virtual Private Cloud (VPC)** is a **secure private network inside the public cloud**.

It behaves like a traditional private data center network but is hosted on a **public cloud provider such as Google Cloud**.

With a VPC you can:

- Run applications
- Store data
- Host websites
- Connect cloud resources
- Control network traffic

So a VPC combines:

| Feature | Meaning |
|---|---|
| Public Cloud | Scalability and convenience |
| Private Cloud | Isolation and security |

---

# 3. What a VPC Network Does

A VPC network connects Google Cloud resources to each other and to the internet.

It provides features such as:

- Network segmentation
- Firewall rules
- Static routes
- Internal communication between resources

Main functions include:

### Network Segmentation
Dividing networks into smaller sections to organize resources.

### Firewall Rules
Control which traffic is allowed or blocked.

Example:
- Allow HTTP traffic
- Block unauthorized access

### Static Routes
Routes define where network traffic should go.

Example:
Traffic from one VM can be directed to another destination.

---

# 4. Global Nature of Google VPC

One important feature of Google Cloud VPC is that it is **global**.

This means:

- A single VPC network can span **multiple regions worldwide**
- Resources in different regions can still belong to the same VPC

This makes it easier to build **globally distributed applications**.

---

# 5. Subnets in VPC

Inside a VPC network, you create **subnets**.

A **subnet** is a segmented portion of the larger network.

Each subnet:

- Exists in a **specific region**
- Contains a range of **IP addresses**
- Can host resources such as virtual machines

Important characteristics:

- Subnets can **span multiple zones within a region**
- Multiple VMs in different zones can still belong to the **same subnet**

Example:

```
VPC Network: vpc1

Subnet 1 → asia-east1
Subnet 2 → us-east1
```

---

# 6. Virtual Machines and Subnets

When you create a **Compute Engine VM**, it connects to a subnet.

Example scenario:

```
VPC Network: vpc1
Subnet: asia-east1

VM1 → zone asia-east1-a
VM2 → zone asia-east1-b
VM3 → zone asia-east1-c
```

Even though the VMs are in **different zones**, they are still neighbors because they are in the **same subnet**.

This allows simple and efficient communication.

---

# 7. Expanding Subnet Size

The IP range of a subnet can be **expanded**.

Benefits:

- More virtual machines can be added
- Existing VMs are not affected
- No downtime occurs

This makes network scaling easier.

---

# 8. Example Network Layout

Example configuration:

```
VPC Network: vpc1

Subnets:
- asia-east1 subnet
- us-east1 subnet

VMs:
- VM1 in asia-east1-a
- VM2 in asia-east1-b
- VM3 in asia-east1-c
```

Even if the VMs are in different zones, they can communicate because they are part of the same VPC.

---

# 9. Advantages of Google Cloud VPC

Google Cloud VPC provides several benefits:

- Global network architecture
- Flexible subnet configuration
- Secure communication
- Easy scaling of IP ranges
- Support for resilient multi-zone applications

This architecture allows organizations to build **highly available and fault-tolerant systems**.

---

# 10. Key Takeaway

A **VPC network** is a private network inside Google Cloud that connects resources securely.

Important concepts:

- VPC networks are **global**
- Subnets exist **within regions**
- VMs connect through **subnets**
- Firewall rules control access
- Routes control traffic flow

VPC networking enables **secure, scalable, and globally distributed cloud applications**.