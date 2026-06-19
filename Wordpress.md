# Worpdress

## Add Bitnami Repository
```
helm repo add bitnami https://charts.bitnami.com/bitnami --force-update  
helm repo update
```
## Deploy WordPress
```
helm install wp bitnami/wordpress \  
  --set service.type=NodePort \  
  --set service.nodePorts.http=30007 \  
  --set wordpressUsername=admin \  
  --set wordpressPassword=admin123 \  
  --set mariadb.primary.persistence.enabled=false \  
  --set persistence.enabled=false
```