### Common problems

### Networking

Create the following configmap in the rook-ceph namespace before launching the cluster (make the necessary changes to your network ranges). Create the namespace if it doesn't exist yet.

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: rook-config-override
  namespace: rook-ceph
data:
  config: |
    [global]
    public network =  10.111.0.0/16
    cluster network = 10.112.0.0/16
    public addr = ""
    cluster addr = ""
```
Now start your cluster as usual (indeed make sure that the cluster uses the hostNetwork) and the cluster will pick up the existing configmap and use the correct network ranges
All of this is taken from the documentation link provided at the beginning of this post.


### Disk

Need to be used raw disks, no ext4 or anything else, otherwise it will fail

### Debug

```
k8s-admin@oraculo:/home/mauro/zinnion/k8s/rook/cluster/examples/kubernetes/ceph$ kubectl get pods -n kube-system -o wide
NAME                                    READY   STATUS    RESTARTS   AGE     IP              NODE          NOMINATED NODE   READINESS GATES
coredns-fb8b8dccf-6wq5d                 1/1     Running   30         2d20h   10.40.0.2       k8s-node-03   <none>           <none>
coredns-fb8b8dccf-94mnc                 1/1     Running   13         2d20h   10.47.0.1       k8s-master    <none>           <none>
etcd-k8s-master                         1/1     Running   14         2d20h   68.169.103.45   k8s-master    <none>           <none>
kube-apiserver-k8s-master               1/1     Running   13         2d20h   68.169.103.45   k8s-master    <none>           <none>
kube-controller-manager-k8s-master      1/1     Running   13         2d20h   68.169.103.45   k8s-master    <none>           <none>
kube-proxy-4w92w                        1/1     Running   13         2d20h   68.169.103.45   k8s-master    <none>           <none>
kube-proxy-gftlf                        1/1     Running   8          2d20h   68.169.103.47   k8s-node-02   <none>           <none>
kube-proxy-s9t6b                        1/1     Running   8          2d20h   68.169.103.48   k8s-node-03   <none>           <none>
kube-proxy-xmbj8                        1/1     Running   7          2d20h   68.169.103.46   k8s-node-01   <none>           <none>
kube-scheduler-k8s-master               1/1     Running   14         2d20h   68.169.103.45   k8s-master    <none>           <none>
kubernetes-dashboard-5f7b999d65-2wfrp   1/1     Running   7          2d20h   10.40.0.1       k8s-node-03   <none>           <none>
weave-net-64t2c                         2/2     Running   23         2d20h   68.169.103.47   k8s-node-02   <none>           <none>
weave-net-94hxf                         2/2     Running   41         2d20h   68.169.103.45   k8s-master    <none>           <none>
weave-net-p6f49                         2/2     Running   21         2d20h   68.169.103.46   k8s-node-01   <none>           <none>
weave-net-pf2l8                         2/2     Running   20         2d20h   68.169.103.48   k8s-node-03   <none>           <none>
(failed reverse-i-search)`lof': kubectl -n rook-ceph logs rook-ceph-mgr-a-6b6bf59855-pvd69
```