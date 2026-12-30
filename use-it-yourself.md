# Use it yourself

You can easily display your own portfolio using kubectl, as these are created as real Custom Resource Definitions and displayed as Kubernetes objects with 'kubectl'.

Clone the repository and fill in your own details in `portfolio.yaml` and `clusters.yaml`, then:

```sh
kubectl apply -f crds.yaml
kubectl wait --for=condition=Established crd/experience.portfolio.crd crd/skills.portfolio.crd crd/clusters.portfolio.crd
kubectl apply -f portfolio.yaml -f clusters.yaml
kubectl get all --namespace portfolio
kubectl get clusters -o wide
```

To remove everything, including the `portfolio` namespace: `kubectl delete -f crds.yaml`