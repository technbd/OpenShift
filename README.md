## OpenShift:

OpenShift is an enterprise-grade container platform from Red Hat built on top of Kubernetes. It extends Kubernetes with additional tools for application deployment, automation, security, virtualization, CI/CD, and operations management.


_OpenShift uses:_
- Kubernetes → orchestration
- RHCOS (Red Hat CoreOS) → OS layer
- CRI-O → container runtime
- Operators → lifecycle management
- KVM + KubeVirt → virtualization


### OpenShift Editions:

- OpenShift Virtualization Engine → VM-centric
- OpenShift Kubernetes Engine → Kubernetes-focused
- OpenShift Container Platform → Full platform
- OpenShift Platform Plus → Multi-cluster enterprise bundle


### Core architecture:

```
Applications
     ↓
OpenShift Services
(CI/CD, Operators, Registry, Monitoring, GitOps)
     ↓
Kubernetes
     ↓
CRI-O Container Runtime
     ↓
RHEL / CoreOS
     ↓
Physical / Virtual Infrastructure
```


### OpenShift Capabilities:

#### 1. Container orchestration:

_Deploy and manage:_
- Pods
- Deployments
- Services
- Stateful applications
- Auto-scaling

_Provides:_
- Self-healing
- Rolling updates
- Service discovery
- Load balancing

#### 2. OpenShift Virtualization:

_Allows running:_
- Linux VMs
- Windows VMs
- Containers

on the same cluster.


_Uses:_
- KubeVirt + Linux KVM



#### 3. Operators:

OpenShift heavily uses the Operator pattern.

_Examples:_
- Database operators
- Monitoring operators
- Logging operators

_Benefits:_
- Automated installation
- Upgrades
- Backups
- Health management


#### 4. Built-in security:

OpenShift is stricter than default Kubernetes security.

_Security features include:_
- RBAC
- Security Context Constraints (SCC)
- Image policies
- Secrets management
- Integrated authentication




#### 5. CI/CD and GitOps:

_Supports:_
- Pipelines
- GitOps workflows
- Image builds
- Registry integration

_Common tools:_
- Tekton
- ArgoCD


#### 6. Monitoring and logging:

_Integrated observability:_
- Prometheus
- Alertmanager
- Grafana
- Cluster logging



### OpenShift vs Kubernetes:

| Feature | Kubernetes | OpenShift |
| ------- | ---------- | --------- |
| Container Runtime |Any (Docker, containerd) | CRI-O (default) | 
| Networking | CNI plugins |OVN Kubernetes | 
| Security | Basic RBAC | RBAC + SCCs + OAuth | 
| Registry | External | Built-in image registry | 
| CI/C | DExternal | Tekton Pipelines built-in | 
| UI | Basic Dashboard | Full Web Console |
| Routing | Ingress | Routes + Ingress | 
| Upgrades | Manual | Automated via CVO | 



### Infrastructure supports:

_OpenShift can run on:_
- Bare metal
- VMware
- KVM
- OpenStack
- Cloud (AWS, Azure, GCP)





### Comprehensive Application Platform: 

Red Hat OpenShift is the leading enterprise Kubernetes platform, trusted by organizations across industries and the globe for application innovation. 
- Red Hat OpenShift Kubernetes Engine
- Red Hat OpenShift Container Platform
- Red Hat OpenShift Platform Plus


![alt text](./assets/01.png)



OpenShift Virtualization Engine offers a stable platform for virtual machines with straightforward upgrade options that clear a path to innovation in containers and cloud-native development.

![alt text](./assets/02.png)





### Why enterprises use OpenShift?

_Advantages:_
- ✅ Kubernetes with enterprise support
- ✅ Strong security defaults
- ✅ Built-in automation
- ✅ VM + container platform
- ✅ Hybrid cloud support
- ✅ Multi-cluster management

_Challenges:_
- ❌ More resource-heavy than plain Kubernetes
- ❌ Licensing cost
- ❌ More opinionated architecture




### Ref:
- [OpenShift Virtualization Engine Compare](https://www.redhat.com/en/technologies/cloud-computing/openshift/virtualization-engine#compare)
- [Openshift-container-platform-datasheet](https://www.redhat.com/en/resources/openshift-container-platform-datasheet)
- [OpenShift Basics](https://www.tbs.tech/red-hat-openshift-the-basics/)




