
### K8s Secrets : 


Here, Opaque simply means:
- You can store any key-value data, such as usernames, passwords, and API keys.

create ecr-secret
```
kubectl create secret docker-registry ecr-secret \
  --docker-server=394196400826.dkr.ecr.ap-south-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region ap-south-1)"
```


```
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=mypassword123
```

To check what stored in secret
```
kubectl get secret db-secret -o yaml
```

to decode secret 
```
echo "bXlwYXNzd29yZDEyMw==" | base64 --decode
```

