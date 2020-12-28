# Direct way to specify environment variables as plain key/value pair

```
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp-color
spec:
  containers:
  - image: simple-webapp-color
    name: simple-webapp-color
    ports:
    - containerPort: 8080
    env:
    - name: APP_COLOR
      value: pink
```

# ConfigMaps
* ConfigMaps are used to pass configuration data in the form of key value pairs in Kubernetes.
* When a POD is created, inject the ConfigMap into the POD, so the key value pairs are available as environment variables for the application hosted inside the container in the POD.
* So there are two phases involved in configuring ConfigMaps. First create the ConfigMaps and second Inject them into the POD.

## Create ConfigMap
### Create ConfigMap using imperative away by specifying key-value pair in the command line
* `kubectl create configmap <configmap-name> --from-literal=key=value`
* `kubectl create configmap app-config --from-literal=APP_COLOR=blue`
* `kubectl create configmap app-config --from-literal=APP_COLOR=blue --from-literal=APP_MOD=prod`

### Create ConfigMap using imperative away by specifying the file name
* `kubectl create configmap <configmap-name> --from-file=path-to-file`
* `kubectl create configmap app-config --from-file=app_config.properties`

### Declarative way - using YML file
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_COLOR: blue
  APP_MOD: prod
```
## Inject ConfigMap
### Use `envFrom` to define all of the ConfigMap's data as container environment variables.
```
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp-color
spec:
  containers:
  - image: simple-webapp-color
    name: simple-webapp-color
    ports:
    - containerPort: 8080
    envFrom:
    - configMapRef: 
        name: app-config
```
### Use specific variables from ConfigMap's
```
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp-color
spec:
  containers:
  - image: simple-webapp-color
    name: simple-webapp-color
    ports:
    - containerPort: 8080
    env:
    - name: APP_COLOR
      valueFrom: 
        configMapKeyRef:
          name: app-config
          key: APP_COLOR

# Secrets
       