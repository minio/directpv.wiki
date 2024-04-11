### Pre-Steps:

* Have a healthy OpenShift Cluster somewhere with CLI and UI access to it.

* Install `OpenShift Virtualization` via `OperatorHub`

### Steps:

* Install `DirectPV Helm Operator` with `OLM`:

  * Use `--insecure-skip-tls-verify=true` if you don't have the certificate of the cluster

```shell
<oc-login> --insecure-skip-tls-verify=true
operator-sdk run bundle quay.io/minio/directpv-operator-bundle:v4.0.10
```

> Expected output is:

```shell
$ operator-sdk run bundle quay.io/minio/directpv-operator-bundle:v4.0.10
INFO[0014] Creating a File-Based Catalog of the bundle "quay.io/minio/directpv-operator-bundle:v4.0.10" 
INFO[0015] Generated a valid File-Based Catalog         
INFO[0021] Created registry pod: quay-io-minio-directpv-operator-bundle-v4-0-10 
INFO[0022] Created CatalogSource: minio-directpv-operator-catalog 
INFO[0022] Created Subscription: minio-directpv-operator-v4-0-10-sub 
INFO[0051] Approved InstallPlan install-twgx6 for the Subscription: minio-directpv-operator-v4-0-10-sub 
INFO[0051] Waiting for ClusterServiceVersion "default/minio-directpv-operator.v4.0.10" to reach 'Succeeded' phase 
INFO[0051]   Waiting for ClusterServiceVersion "default/minio-directpv-operator.v4.0.10" to appear 
INFO[0054]   Found ClusterServiceVersion "default/minio-directpv-operator.v4.0.10" phase: Pending 
INFO[0056]   Found ClusterServiceVersion "default/minio-directpv-operator.v4.0.10" phase: InstallReady 
INFO[0057]   Found ClusterServiceVersion "default/minio-directpv-operator.v4.0.10" phase: Installing 
INFO[0077]   Found ClusterServiceVersion "default/minio-directpv-operator.v4.0.10" phase: Succeeded 
INFO[0077] OLM has successfully installed "minio-directpv-operator.v4.0.10"
```

* Deploy DirectPV using the Operator's CRD.

> File: `https://github.com/minio/directpv/blob/master/operator/examples/my-directpv.yaml`

```
kubectl apply -f - <<EOF
apiVersion: charts.quay.io/v1alpha1
kind: DirectPVChart
metadata:
  name: directpvchart-sample
spec:
  # Default values copied from <project_dir>/helm-charts/directpv-chart/values.yaml
  affinity: {}
  fullnameOverride: ""
  image:
    pullPolicy: IfNotPresent
  imagePullSecrets: []
  nameOverride: ""
  nodeSelector: {}
  podAnnotations: {}
  podSecurityContext: {}
  replicaCount: 1
  resources: {}
  securityContext: {}
  serviceAccount:
    annotations: {}
    create: true
    name: ""
  tolerations: []
EOF
```

* Give permissions (wait 5 minutes for service accounts to appear or rollout `Deployment` and `DaemonSet`):

```shell
$ oc get serviceaccount -n directpv
NAME              SECRETS   AGE
builder           1         115s
default           1         115s
deployer          1         115s
directpv-min-io   1         115s
```

> Service Accounts with permissions:

```shell
oc adm policy add-scc-to-user privileged -n directpv -z builder
oc adm policy add-scc-to-user privileged -n directpv -z default
oc adm policy add-scc-to-user privileged -n directpv -z deployer
oc adm policy add-scc-to-user privileged -n directpv -z directpv-min-io
```

* Discover and init the drives:

```shell
kubectl directpv discover
kubectl directpv init drives.yaml --dangerous
```

* Be ready to provide volumes:

```shell
$ kubectl directpv info
┌──────┬──────────┬───────────┬─────────┬────────┐
│ NODE │ CAPACITY │ ALLOCATED │ VOLUMES │ DRIVES │
├──────┼──────────┼───────────┼─────────┼────────┤
│ • 25 │ 8.1 TiB  │ 0 B       │ 0       │ 7      │
│ • 26 │ 9.1 TiB  │ 0 B       │ 0       │ 7      │
│ • 27 │ 9.6 TiB  │ 0 B       │ 0       │ 8      │
└──────┴──────────┴───────────┴─────────┴────────┘

0 B/27 TiB used, 0 volumes, 22 drives
```

* In a RHEL Host get the `kubeconfig`:

```shell
oc config view --raw > kubeconfig.yaml
```

* Depending on the case: https://rhcert.connect.redhat.com/#/cases/03629102 get these two files below accordingly:

> `https://github.com/cniackz/directpvcertification/blob/main/manifest.yaml`
> `https://github.com/cniackz/directpvcertification/blob/main/storageclass.yaml`