# Google Cloud – Compute Engine

## 1. Introduction

Compute Engine is **Google Cloud’s Infrastructure as a Service (IaaS)** offering.

It allows users to **create and run Virtual Machines (VMs)** on Google's global infrastructure.

Instead of buying physical servers, developers can launch virtual machines on demand and scale them as needed.

Key idea:

Compute Engine = Virtual machines running on Google’s infrastructure.

---

# 2. What is a Virtual Machine (VM)

A **Virtual Machine** is a software-based computer that runs on cloud infrastructure.

Each VM behaves like a real server and includes:

- Operating system
- CPU
- Memory (RAM)
- Storage
- Network interface

VMs can run applications just like a physical server.

Example uses:

- Hosting websites
- Running databases
- Data processing
- Application servers

---

# 3. Features of Compute Engine

Compute Engine provides several powerful capabilities.

### On-demand Infrastructure
Users can create VMs whenever needed without upfront hardware investment.

### Scalable Performance
Thousands of virtual CPUs can run simultaneously for large workloads.

### Flexible Configuration
Users can configure:

- CPU cores
- Memory
- Disk storage
- Operating system

This allows the VM to match the needs of the application.

---

# 4. Creating a Virtual Machine

VM instances can be created using several methods.

### Google Cloud Console
A web-based interface used to manage Google Cloud resources.

### Google Cloud CLI
Command-line interface used to create and manage resources through terminal commands.

Example command tool:

```
gcloud
```

### Compute Engine API
Allows developers to programmatically control VM creation through applications.

---

# 5. Supported Operating Systems

Compute Engine supports multiple operating systems.

Common options include:

- Linux distributions
- Windows Server

Users can also create **custom machine images** with their own configurations.

This allows complete control over the operating system environment.

---

# 6. Cloud Marketplace Integration

A quick way to deploy applications on Compute Engine is through **Cloud Marketplace**.

Marketplace provides preconfigured solutions such as:

- Web servers
- Databases
- Development environments
- WordPress
- LAMP stacks

These solutions automatically configure:

- Virtual machines
- Storage
- Networking
- Software packages

Most Marketplace solutions are free except for the underlying resource costs.

Some third-party images may include additional license fees.

---

# 7. Compute Engine Pricing

Compute Engine pricing is flexible and optimized for cloud usage.

### Per-Second Billing

VM usage is billed **per second**, with a minimum of one minute.

This allows users to pay only for the time the VM is running.

---

### Sustained Use Discounts

Google automatically applies discounts when VMs run for extended periods.

Example:

If a VM runs for **more than 25% of the month**, sustained-use discounts automatically start applying.

The longer the VM runs, the greater the discount.

---

### Committed Use Discounts

For predictable workloads, users can commit to using specific resources for:

- 1 year
- 3 years

In exchange, they receive up to **57% cost savings**.

This is ideal for stable production workloads.

---

# 8. Preemptible and Spot Virtual Machines

Google Cloud also offers **low-cost VM options**.

These are useful for workloads that can tolerate interruptions.

### Preemptible VMs

Characteristics:

- Very low cost (up to **90% cheaper**)
- Maximum runtime **24 hours**
- Can be terminated anytime by Google if resources are needed

Used for:

- Batch processing
- Data analysis
- Fault-tolerant workloads

---

### Spot VMs

Spot VMs are similar to Preemptible VMs but offer more flexibility.

Differences:

| Feature | Preemptible VM | Spot VM |
|---|---|---|
| Maximum runtime | 24 hours | No maximum runtime |
| Price | Very low | Same pricing currently |
| Interruptible | Yes | Yes |

Spot VMs are recommended for **interruptible workloads**.

---

# 9. Storage with Compute Engine

Compute Engine uses **persistent disks** for storage.

Important feature:

High throughput between VM processing and disk storage is **enabled by default**.

Users do not need special machine types or additional configuration to achieve good performance.

---

# 10. Custom Machine Types

Compute Engine allows users to create **custom machine types**.

Instead of choosing predefined VM sizes, users can define:

- Number of vCPUs
- Amount of memory

Benefits:

- Pay only for required resources
- Avoid overprovisioning
- Optimize performance and cost

Example configuration:

```
vCPUs: 4
Memory: 16 GB
```

---

# 11. Key Takeaway

Compute Engine is Google Cloud’s **virtual machine service** that allows developers to run scalable infrastructure in the cloud.

Important concepts:

- VM-based infrastructure
- Flexible configuration
- Multiple OS options
- Per-second billing
- Automatic discounts
- Low-cost Spot and Preemptible VMs
- Custom machine types for optimized workloads

Compute Engine provides the foundation for running **applications, websites, and enterprise workloads in Google Cloud**.