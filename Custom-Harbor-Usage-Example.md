# Custom Harbor Usage Example
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: minimalnextollamachat
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: minimalnextollamachat
  template:
    metadata:
      labels:
        app: minimalnextollamachat
    spec:
      containers:
      - name: minimalnextollamachat
        image: myharbor.local:8280/library/minimalnextollamachat:latest
        imagePullPolicy: Always
```

