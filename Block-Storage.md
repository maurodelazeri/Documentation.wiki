### Common problems

### Disk

MUST BE RAW DISK

Need to be used raw disks, no ext4 or anything else, otherwise it will fail

### Debug

```
$ kubectl get pods -n kube-system -o wide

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

kubectl -n rook-ceph logs rook-ceph-mgr-a-6b6bf59855-pvd69
```


### Dashboard problem v1.0.1 fix

```
kubectl -n rook-ceph exec -it $(kubectl -n rook-ceph get pod -l "app=rook-ceph-tools" -o jsonpath='{.items[0].metadata.name}') bash

ceph dashboard ac-role-create admin-no-iscsi

for scope in dashboard-settings log rgw prometheus grafana nfs-ganesha manager hosts rbd-image config-opt rbd-mirroring cephfs user osd pool monitor; do
    ceph dashboard ac-role-add-scope-perms admin-no-iscsi ${scope} create delete read update;
done

ceph dashboard ac-user-set-roles admin admin-no-iscsi
```