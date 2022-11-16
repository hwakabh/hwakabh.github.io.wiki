## Kubernetes

```bash
# GKE Cluster
hwakabayashi@hwakabayash-a02 ~ % gcloud container clusters list 
NAME      LOCATION       MASTER_VERSION   MASTER_IP    MACHINE_TYPE   NODE_VERSION     NUM_NODES  STATUS
gke-prod  us-central1-a  1.23.8-gke.1900  34.70.161.6  n1-standard-1  1.23.8-gke.1900  3          RUNNING

# Fetching kubeconfig
hwakabayashi@hwakabayash-a02 ~ % gcloud container clusters get-credentials gke-prod
Fetching cluster endpoint and auth data.
[...]
kubeconfig entry generated for gke-prod.

# Check
hwakabayashi@hwakabayash-a02 ~ % kubectl config get-contexts
CURRENT   NAME                                     CLUSTER                                  AUTHINFO                                 NAMESPACE
*         gke_hwakabh-dev_us-central1-a_gke-prod   gke_hwakabh-dev_us-central1-a_gke-prod   gke_hwakabh-dev_us-central1-a_gke-prod   
```

## CD: ArgoCD

```yaml
# Credentials
Global IP Address: 34.71.199.28
Username: admin
Password: qB7XSbPzVRTzZcpu
```

```bash
# Check type: LoadBalancer IP
hwakabayashi@hwakabayash-a02 ~ % kubectl -n argocd get svc argocd-server
NAME            TYPE           CLUSTER-IP   EXTERNAL-IP    PORT(S)                      AGE
argocd-server   LoadBalancer   10.76.0.28   34.71.199.28   80:31403/TCP,443:31060/TCP   137d

# Check Default admin password
hwakabayashi@hwakabayash-a02 ~ % kubectl -n argocd get secrets argocd-initial-admin-secret -o jsonpath='{.data.password}' |base64 -d ; echo
qB7XSbPzVRTzZcpu
```

## CI: Tekton