
create ecr-secret
```
kubectl create secret docker-registry ecr-secret \
  --docker-server=394196400826.dkr.ecr.ap-south-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region ap-south-1)"

```

