### Create Dashboard Kubernetes

**1. Create a Dashboard**
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-beta1/aio/deploy/recommended.yaml
```
**2. Generate TokenID**
```
kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print }')
```

**3. Fine Token**

keyword: deployment-controller-token

Keep TokenID 

**4. Start server**
```
kubectl proxy
```

**5. Use this URL for the open dashboard**
```
http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/.
```
