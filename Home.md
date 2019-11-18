### Create Dashboard Kubernetes

**1. Create a Dashboard**
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-beta1/aio/deploy/recommended.yaml
```
**2. Generate TokenID**
```
kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print }')
```

**3. Fine Token**
```
keyword: deployment-controller-token
```