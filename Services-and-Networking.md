# NodePort
```
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: NodePort
  selector:
    app: MyApp
  ports:
      # By default and for convenience, the `targetPort` is set to the same value as the `port` field.
    - port: 80
      targetPort: 80
      # Optional field
      # By default and for convenience, the Kubernetes control plane will allocate a port from a range (default: 30000-32767)
      nodePort: 30007
```
```
kubectl create service nodeport my-service --tcp=80:80 --dry-run=client -o=yaml
Add nodePort later on
```

# Cluster IP
```
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: MyApp
  ports:
    - port: 80
      targetPort: 80

```
```
kubectl create service clusterip my-servicse --tcp=80:80 --dry-run=client -o=yaml 
```