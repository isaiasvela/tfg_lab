# TFG Lab Notes Repository

A comprehensive collection of notes and deployment guides for container orchestration, security monitoring, and adversary emulation frameworks.

## 📚 Contents

This repository contains practical documentation and setup guides for the following technologies:

### 1. **Kubernetes** (`Kubernetes.md`)
Complete guide for setting up a Kubernetes cluster from scratch. Covers:
- VM requirements and configuration (Ubuntu 20.04)
- Master and Worker node setup
- Network configuration
- System preparation and kernel module setup
- Container runtime installation
- Cluster initialization and node joining

**Use case:** Production-grade container orchestration platform setup

### 2. **Falco** (`Falco.md`)
Runtime security monitoring for Kubernetes. Includes:
- Falco installation via Helm
- Deployment in Kubernetes clusters
- Pod monitoring and log verification
- Test workload creation

**Use case:** Runtime threat detection and system call monitoring in Kubernetes

### 3. **WordPress** (`Wordpress.md`)
WordPress deployment on Kubernetes using Helm. Covers:
- Bitnami repository setup
- WordPress service deployment
- Configuration with MariaDB
- NodePort exposure for external access

**Use case:** Web application deployment and testing on Kubernetes

### 4. **MITRE Caldera** (`MitreCaldera.txt`)
ATT&CK framework-based adversary emulation platform. Includes:
- System dependency installation
- Python 3.11 setup from source
- Virtual environment creation
- Repository cloning and dependencies

**Use case:** Security testing, adversary simulation, and breach and attack simulation (BAS)

## 🚀 Quick Start

Each document contains step-by-step instructions for deployment. Choose your starting point:

1. Start with **Kubernetes.md** if you need to set up the base infrastructure
2. Deploy **WordPress.md** for a test application
3. Install **Falco.md** for security monitoring
4. Set up **MitreCaldera.txt** for security testing

## 🔧 Prerequisites

- Linux environment (Ubuntu 20.04 recommended)
- Virtual machines or cloud infrastructure
- Basic command-line proficiency
- sudo/root access
- Network connectivity between systems

## 📝 Notes

- All guides assume Ubuntu 20.04 LTS as the base OS
- Helm is used for Kubernetes package management
- These are lab/educational configurations; adjust for production use
- Some persistence settings are disabled for lab environments

## 🔐 Security Considerations

When using these configurations:
- Update default credentials (WordPress admin, etc.)
- Configure proper network policies in Kubernetes
- Secure Falco monitoring outputs
- Review Caldera rules before running simulations
- Implement RBAC for cluster access

## 📖 Further Reading

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Falco Documentation](https://falco.org/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Helm Documentation](https://helm.sh/)

---

**Last Updated:** 2026-06-19

