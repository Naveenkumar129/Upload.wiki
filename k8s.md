kubectl get nodes
kubectl get nodes -o wide
kubectl get cs #集群状态
kubectl get pods --all-namespaces
kubectl get deployments
kubectl get rs
kubectl get pods --show-labels
kubectl get pod --all-namespaces -o wide --show-labels
kubectl cluster-info #查看集群信息
kubectl get all --all-namespaces -o wide
kubectl get endpoints --all-namespaces -o wide
kubectl get endpoints -n sg -o wide
kubectl get ingress -n sg -o wide