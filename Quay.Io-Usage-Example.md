# Example Quay.Io  Usage
## Nginx-Test Deployment 
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-test
  namespace: development
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-test
  template:
    metadata:
      labels:
        app: nginx-test
    spec:
      containers:
      - name: nginx
        image: quay.io/fedora/httpd-24:latest
        ports:
        - containerPort: 80
```


## Update Pod Configuration
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: updatepod
  namespace: development
spec:
  replicas: 1
  selector:
    matchLabels:
      app: updatepod
  template:
    metadata:
      labels:
        app: updatepod
    spec:
      serviceAccountName: updatepod-sa
      containers:
        - name: updatepod
          image: aanilkay/updatepod:latest
          env:
            - name: POD_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
            - name: POD_NAME_PREFIX
              value: nginx-test
            - name: RESTART_INTERVAL_MINUTES
              value: "2"
```
