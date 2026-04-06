# Google Cloud Knowledge Check – Notes

Source: Google Skills → Knowledge Check  
Score: **100%**  
Passing Score: **50%**

---

# 1. Cloud Run Autoscaling Setting to Limit Cost

**Question**

Which Cloud Run autoscaling setting should you set if you want to **limit cost**?

**Options**

- Min instances  
- Max instances  
- CPU Utilization  
- Concurrency settings  

**Correct Answer**

```bash
Max instances
```

**Explanation**

`Max instances` limits the **maximum number of container instances** that Cloud Run can scale to.

Because each instance consumes resources and incurs cost, limiting the number of instances helps control spending.

| Setting | Purpose |
|------|------|
| Min instances | Keeps containers warm |
| Max instances | Limits maximum scaling → controls cost |
| CPU Utilization | Scaling trigger metric |
| Concurrency | Requests handled per instance |

---

# 2. GKE Object that Implements an Application Load Balancer

**Question**

What **GKE object** implements an **Application Load Balancer**?

**Options**

- Pod  
- Deployment  
- Ingress  
- Service  

**Correct Answer**

```
Ingress
```

**Explanation**

An **Ingress** resource manages **external HTTP/HTTPS access** to services in a Kubernetes cluster.

It works with a **load balancer** to route traffic to backend services.

| Object | Purpose |
|------|------|
| Pod | Runs containers |
| Deployment | Manages pod replicas |
| Service | Exposes pods internally or externally |
| Ingress | Configures HTTP/HTTPS load balancing |

Example configuration:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-ingress
spec:
  rules:
  - host: example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-service
            port:
              number: 80
```

---

# Quick Revision

| Concept | Key Point |
|------|------|
| Cloud Run cost control | Use **Max instances** |
| GKE Application Load Balancer | Implemented using **Ingress** |

---

Author: Sneha  
Purpose: **Google Cloud Associate Cloud Engineer revision notes**