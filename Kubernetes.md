# Kubernetes

## Requirements
- 2 virtual machines:
  - 1 Master node
  - 1+ Worker nodes
- OS: Ubuntu 20.04
- Minimum resources per VM:
  - 2 vCPU
  - 4 GB RAM
- Network connectivity between nodes
- Root or sudo privileges

## 1. Virtual Machine Setup
### Configuration
- OS: Ubuntu 20.04
- User: alumne
- Password: sistemes
### Example network config
Edit `/etc/hosts` in ALL nodes:
```
10.4.41.73 k8s-master
10.4.41.74 k8s-worker
```

## 2. Base System Preparation (ALL NODES)

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Disable swap (mandatory)
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab

# Load kernel modules
sudo modprobe overlay
sudo modprobe br_netfilter

# Persist modules
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# Sysctl config
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system
```

## 3. Install Container Runtime (containerd) (ALL NODES)

```bash
sudo apt install -y containerd

sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# Enable systemd cgroup (IMPORTANT)
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd
```

## 4. Install Kubernetes Components (ALL NODES)

```bash
# Add repository (v1.28)
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list

# Install components
sudo apt update
sudo apt install -y kubelet=1.28.15-1.1 kubeadm=1.28.15-1.1 kubectl=1.28.15-1.1

# Prevent auto-updates
sudo apt-mark hold kubelet kubeadm kubectl

sudo systemctl enable kubelet
```

## 5. Configure Master Node
### Set hostname
```bash
sudo hostnamectl set-hostname k8s-master
```
### Initialize cluster
```bash
sudo kubeadm init \
  --pod-network-cidr=192.168.0.0/16 \
  --cri-socket=unix:///var/run/containerd/containerd.sock
```
### Configure kubectl access
```bash
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
### Verify
```bash
kubectl get nodes
```

## 6. Install Network Plugin (Calico)

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml
```

Wait ~60 seconds:
```bash
kubectl get pods -A
```

## 7. Fix CNI Path Issue (ALL NODES)

```bash
sudo mkdir -p /usr/lib/cni
sudo ln -s /opt/cni/bin/* /usr/lib/cni/ 2>/dev/null || true

sudo systemctl restart kubelet
```
### Persist fix after reboot
```bash
sudo tee /usr/local/bin/fix-cni.sh << 'EOF'
#!/bin/bash
if [ ! -L /usr/lib/cni/calico ] && [ ! -f /usr/lib/cni/calico ]; then
    mkdir -p /usr/lib/cni
    ln -s /opt/cni/bin/* /usr/lib/cni/ 2>/dev/null || true
fi
EOF

sudo chmod +x /usr/local/bin/fix-cni.sh
(crontab -l 2>/dev/null; echo "@reboot /usr/local/bin/fix-cni.sh") | crontab -
```

## 8. Join Worker Nodes
### On Master node
Generate join command:
```bash
kubeadm token create --print-join-command
```

### On Worker node(s)

#### Set hostname
```bash
sudo hostnamectl set-hostname k8s-worker
```
#### Join cluster
```bash
sudo kubeadm join <MASTER_IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash <HASH>
```

## 9. Verification
On Master:
```bash
kubectl get nodes
```

Expected output:
- Master node: Ready
- Worker node(s): Ready

---

## Troubleshooting

### Nodes not Ready
- Check CNI plugin
- Restart kubelet:
```bash
sudo systemctl restart kubelet
```
### Pods not starting
```bash
kubectl get pods -A
kubectl describe pod <pod-name>
```
### Join fails
- Token expired → regenerate on master
- Network connectivity issues