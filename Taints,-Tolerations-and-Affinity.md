* Taints are applied on Node and Tolerations is applied on the PODs
* Taints and tolerations work together to ensure that nodes accept only specific pods. However, this does not guarantee that PODs will always be placed on the tainted node
* A toleration "matches" a taint if the keys are the same and the effects are the same.
* **Taint a node** - `kubectl taint nodes node1 key1=value1:effect`. Effect could be `NoScheule`, `PreferNoSchedule` and `NoExecute`
* **Remove taint from a node** - `kubectl taint nodes node1 key1=value1:effect-`
* **Tolerations for a Pod**
```
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
  tolerations:
  - key: "key1"
  operator: "Equal"
  value: "value1"
  effect: "NoSchedule"
```