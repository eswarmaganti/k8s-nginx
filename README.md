# Deploying Nginx WebServer using Kubernetes and Gateway API

### Create the namespace

```bash
$kubectl create ns dev
namespace/dev created

$kubectl get ns | grep dev
dev                  Active   20s
```

### Create the kubernetes resources 
Now we apply the kubernetes manifests to create the resources in our cluster

```bash
$ls *.yaml
configmap.yaml			gateway.yaml			secret.yaml
deployment.yaml			podDisruptionBudget.yaml	service.yaml

$kubectl apply -f . -n dev
configmap/nginx-config created
configmap/static-webpage created
deployment.apps/nginx-deployment created
gateway.gateway.networking.k8s.io/nginx created
httproute.gateway.networking.k8s.io/nginx-http created
poddisruptionbudget.policy/nginx-pdb created
secret/nginx-tls-secret created
service/nginx-service created
```

### Verify the running pods & services
Get the running pods using kubectl and we can see the gateway api pod running along with our application pods. 
```bash
(base) eswarmaganti~$kubectl get pods -n dev
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-64466d67fd-7vz2p   1/1     Running   0          30s
nginx-deployment-64466d67fd-ft8lp   1/1     Running   0          30s
nginx-deployment-64466d67fd-zk4c7   1/1     Running   0          30s
nginx-nginx-567b86479-pndsz         1/1     Running   0          30s
```

When we inspect the deployed services, we can see the gateway service to expose the gateway pod along with the application service with distributes the traffic to the application pods

```bash
$kubectl get svc -n dev
NAME            TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)         AGE
nginx-nginx     LoadBalancer   10.96.107.94   <pending>     443:30262/TCP   3m39s
nginx-service   NodePort       10.96.135.93   <none>        80:31400/TCP    3m39s
```

### Accessing the Nginx WebServer 

There are few ways to access the application endpoint.

1. Port-Forwarding the gateway service to local machine

```bash
# Port-Forward the gateway service to local machine
$kubectl port-forward svc/nginx-nginx 8443:443 -n dev
Forwarding from 127.0.0.1:8443 -> 443
Forwarding from [::1]:8443 -> 443
Handling connection for 8443
Handling connection for 8443
Handling connection for 8443
Handling connection for 8443


# add the local hostname resolution to application domain name
$ grep 'nginx' /etc/hosts
127.0.0.1   nginx.local

$curl -k https://nginx.local:8443
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Nginx</title>
  </head>
  <body>
    <h1 align="center">Welcome to the world of DevOps</h1>
    <h2 align="center">This site is a deployed using Nginx & Kubernetes</h2>
  </body>
</html>

```
2. Accessing the Application by gateway service NodePort

```bash
# Added the hostname in my kind control plane /etc/hosts file
root@kind-cluster-control-plane:/# grep nginx  /etc/hosts
127.0.0.1 nginx.local

# We can access the application by domain name with nodeport as below
root@kind-cluster-control-plane:/# curl -k https://nginx.local:30262
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Nginx</title>
  </head>
  <body>
    <h1 align="center">Welcome to the world of DevOps</h1>
    <h2 align="center">This site is a deployed using Nginx & Kubernetes</h2>
  </body>
</html>
```