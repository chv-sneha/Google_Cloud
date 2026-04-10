# Google Cloud – Cloud Load Balancing

## 1. Introduction

In cloud environments, applications often run on multiple virtual machines that scale based on demand.

For example:

- At low demand → application may run on **4 VMs**
- At high demand → application may run on **40 VMs**

To ensure users can access the application smoothly, Google Cloud uses **Cloud Load Balancing**.

A load balancer distributes incoming user requests across multiple backend servers.

---

# 2. What is Load Balancing

Load balancing is the process of **distributing incoming traffic across multiple servers**.

Purpose:

- Prevent overloading of a single server
- Improve application performance
- Increase availability and reliability

Example flow:

```
Users
  ↓
Load Balancer
 ↓   ↓   ↓
VM1 VM2 VM3
```

Each server handles a portion of the incoming traffic.

---

# 3. Google Cloud Load Balancing

Google Cloud provides **Cloud Load Balancing**, which is a:

- Fully managed service
- Software-defined system
- Globally distributed infrastructure

Key advantage:

You **do not need to manage load balancer servers yourself**.

Google automatically manages scaling and availability.

---

# 4. Types of Traffic Supported

Cloud Load Balancing can handle many types of traffic including:

- HTTP
- HTTPS
- TCP
- SSL
- UDP

This allows it to support a wide range of applications including:

- Web applications
- APIs
- Gaming platforms
- Streaming services
- Enterprise applications

---

# 5. Global Load Balancing

Google Cloud Load Balancing supports **cross-region load balancing**.

This means:

- Traffic can be distributed across **multiple regions**
- If one region becomes unhealthy, traffic is automatically redirected

This feature is called **automatic multi-region failover**.

Benefits:

- Higher availability
- Reduced downtime
- Better user experience globally

---

# 6. Automatic Scaling

Cloud Load Balancing automatically adapts to:

- Changes in user traffic
- Network conditions
- Backend server health
- Application demand

This happens without manual configuration.

Another key advantage:

No **pre-warming** is required.

Pre-warming means informing the cloud provider ahead of time about expected traffic spikes.

Google Cloud automatically handles sudden traffic increases.

---

# 7. Load Balancer Categories

Google Cloud load balancers are classified based on the **OSI networking model layer** they operate at.

Two main categories exist:

1. Application Load Balancers
2. Network Load Balancers

---

# 8. Application Load Balancers

Application Load Balancers operate at the **Application Layer (Layer 7)**.

They handle:

- HTTP
- HTTPS traffic

They are commonly used for:

- Web applications
- Web services
- API endpoints

### Key Features

Application Load Balancers provide:

- Content-based routing
- SSL/TLS termination
- Reverse proxy functionality

### Reverse Proxy Behavior

Application load balancers act as **reverse proxies**.

Process:

```
User Request
     ↓
Application Load Balancer
     ↓
Backend Servers
```

The load balancer receives the request and forwards it to appropriate backend servers.

They can be configured for:

- External (internet-facing applications)
- Internal (internal applications within a VPC)

---

# 9. Network Load Balancers

Network Load Balancers operate at the **Transport Layer (Layer 4)**.

They handle:

- TCP traffic
- UDP traffic
- Other IP protocols

Network load balancers are optimized for **high performance and low latency networking**.

---

# 10. Types of Network Load Balancers

Network load balancers are divided into two types.

### Proxy Network Load Balancers

These behave like reverse proxies.

They:

- Terminate the client connection
- Establish a new connection to backend servers

Benefits:

- Advanced traffic management
- Can connect to backends in:
  - On-premises environments
  - Multiple cloud environments

---

### Passthrough Network Load Balancers

These load balancers **do not terminate connections**.

Instead, they simply forward traffic directly to backend servers.

Characteristics:

- Preserve the original source IP address
- Do not modify network packets

They are ideal for applications requiring:

- Direct server communication
- Support for many IP protocols

---

# 11. Key Takeaway

Cloud Load Balancing is a critical component for running scalable applications in Google Cloud.

Important points:

- Distributes traffic across multiple VMs
- Improves reliability and performance
- Fully managed by Google Cloud
- Supports global load balancing
- Automatically handles traffic spikes
- Works with multiple protocols

Load balancers ensure applications remain **highly available, scalable, and resilient**.