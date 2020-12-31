# Labels
* Add a label : `kubectl label pod dev3 app=nginx`
* Delete the label: `kubectl label pod dev3 app-`
* Show labels: `kubectl get pods --show-labels`
* List pods with a specific label: `kubectl get pods --selector=app=nginx --show-labels`

# Annotations:
* Add an annotation : `kubectl annotate pod dev3 app=nginx`

# Deployment
* Update the image - `kubectl set image deployment webapp nginx=nginx:1.17.4`
* Update to a specific version - `kubectl rollout undo deploy webapp --to-revision=3`
* Get history of a specific version - `kubectl rollout history deploy webapp --revision=7`
* Pause the rollout - `kubectl rollout pause deploy webapp`
* Autoscale - `kubectl autoscale deployment webapp --min=2 --max=5 --cpu-percent=80`