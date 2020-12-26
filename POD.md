**What is POD** - Kubernetes does not deploy containers directly on the worker nodes. The containers are encapsulated into a Kubernetes object known as PODs. A POD is a single instance of an application. A POD is the smallest object, that you can create in Kubernetes.

**Commands** -
* Create a POD - `kubectl run <pod_name> --image=<image_name>`
* See a list of available PODs - `kubectl get pods`
* See details about a POD - `kubectl describe pod <pod_name>`
* Delete a pod - `kubectl delete pod <pod_name>`
* Edit an existing pod - `kubectl edit pod <pod_name>`

**YAML Definition YAML file**
```
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
    type: front-end
spec:
  containers:
    - name: nginx-container
      image: nginx
```