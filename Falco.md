# Falco

## 1. Install Falco
### Install Helm
```
curl -fsSL -o helm.tar.gz https://get.helm.sh/helm-v3.12.3-linux-amd64.tar.gz    
tar -zxvf helm.tar.gz    
sudo mv linux-amd64/helm /usr/local/bin/helm    
helm version
```
### Add Falco Helm Repository
```
helm repo add falcosecurity https://falcosecurity.github.io/charts    
helm repo update
```
### Deploy Falco
```
helm install falco falcosecurity/falco \  
  --namespace falco \  
  --create-namespace \  
  --set tty=true
```
### Verify Deployment
```
kubectl get pods -n falco -o wide -w
```
## 2. Test Falco
### Create Test Workload
```
kubectl create deployment nginx --image=nginx
```
### Access the Pod
```
kubectl exec -it $(kubectl get pods --selector=app=nginx -o name) -- sh
```
### Check Falco Logs
```
kubectl logs -n falco -l app.kubernetes.io/name=falco -c falco
```