# Project 1 – Beginner: Fundamentals – Deploying a NGINX Web Server

## Project Goal

The starting point of this journey is to build and deploy a fundamental stateless web application: an NGINX server. The deployment will occur in a local Kubernetes environment, using tools like Minikube, which simulates a single-node cluster at no cloud cost. The purpose of this project is to master the essential Kubernetes workflow: creating a YAML manifest that describes the desired state of the application, applying this manifest to the cluster, verifying the status of deployed components, and finally exposing the application so it can be accessed. In practice, this project teaches how Kubernetes manages the complete lifecycle of a simple application, from conception in code to network availability, establishing the foundation for all future concepts.

## Key Kubernetes Concepts Applied

### Pods

A Pod is the smallest deployable unit in Kubernetes. It is crucial to understand that a Pod is not a container, but a wrapper that can contain one or more containers along with shared storage and network resources. For this project, a Pod will host a single NGINX container. Although Pods can be created directly, best practice—followed here—is to manage them through higher-level abstractions.

### Deployments

A Deployment is a controller object that manages the desired state of a set of Pods. It uses an underlying component called a ReplicaSet to ensure that a specified number of Pod replicas are always running. This mechanism is at the core of Kubernetes’ self-healing principle: if a Pod fails or a cluster node becomes unavailable, the Deployment controller automatically creates a new Pod to replace it, maintaining application availability. In this project, a Deployment will be configured to maintain two replicas of the NGINX Pod.

### Services

Pods are ephemeral; they can be destroyed and recreated at any time, receiving new IP addresses each time. A Service is the abstraction that solves this problem, providing a stable network endpoint and an internal DNS name for a set of Pods. It acts as an internal load balancer, distributing traffic among Pod replicas. The choice of Service type determines how it is exposed.

### Labels and Selectors

If Pods, Deployments, and Services are the building blocks, Labels and Selectors are the “glue” that holds them together. Labels are key-value pairs (e.g., app: nginx, env: production) attached to Kubernetes objects. Selectors are used by objects like Deployments and Services to identify and group Pods to which they apply. A Service, for example, will use a selector to find all Pods with the label app: nginx and route traffic to them.

### Namespaces

A Namespace is a mechanism to partition a single Kubernetes cluster into multiple virtual environments. They are essential for organization, allowing resource isolation by project, team, or environment (development, production), avoiding naming conflicts and facilitating permission management. For this and all subsequent projects, a dedicated namespace will be created.

### Commands Used (with explanations)

```bash
# Start a local Minikube cluster with 3 nodes using the Docker driver
# --profile=helloworld → names this Minikube cluster profile
# --nodes=3 → creates 1 master + 2 worker nodes
# --driver=docker → runs the cluster inside Docker containers
minikube start --profile=helloworld --nodes=3 --driver=docker
```

```bash
# List all nodes in the cluster and their status
kubectl get nodes
```

```bash
# Example output:
NAME             STATUS   ROLES           AGE     VERSION
helloworld       Ready    control-plane   3m31s   v1.34.0
helloworld-m02   Ready    <none>          2m54s   v1.34.0
helloworld-m03   Ready    <none>          70s    v1.34.0
```

```bash
# Label worker nodes so Kubernetes can distinguish them from the master
kubectl label node helloworld-m02 node-role.kubernetes.io/worker=worker
kubectl label node helloworld-m03 node-role.kubernetes.io/worker=worker
```

```bash
# Create a dedicated namespace called 'dev'
kubectl create namespace dev
```

```bash
# List all namespaces in the cluster
kubectl get namespaces
```

```bash
# Example output:
NAME              STATUS   AGE
default           Active   3m57s
dev               Active   3s
kube-node-lease   Active   3m57s
kube-public       Active   3m57s
kube-system       Active   3m58s
```

```bash
# Apply a Pod manifest inside the 'dev' namespace
kubectl apply -f pod.yaml -n dev
```

```bash
# Check Pods inside the 'dev' namespace
kubectl get pods -n dev

```

```bash
# Example output:
NAME            READY   STATUS    RESTARTS   AGE
helloworldpod   1/1     Running   0          12s

```

```bash
# Delete a Pod
kubectl delete -f pod.yaml -n dev
```

```bash
# Apply a Deployment manifest inside the 'dev' namespace
kubectl apply -f deployment.yaml -n dev
```

```bash
# Check Deployments in the 'dev' namespace
kubectl get deployments -n dev
```

```bash
# Example output:
NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
helloworld-deployment   4/4     4            4           73s
```

```bash
# Check all Pods in the 'dev' namespace after Deployment
kubectl get pods -n dev
```

```bash
# Example output:
NAME                                     READY   STATUS    RESTARTS   AGE
helloworld-deployment-6cd94f7975-4fgsg   1/1     Running   0          41s
helloworld-deployment-6cd94f7975-5mnpw   1/1     Running   0          41s
helloworld-deployment-6cd94f7975-clbwd   1/1     Running   0          41s
helloworld-deployment-6cd94f7975-xvh85   1/1     Running   0          41s
```

```bash
# Apply a Service manifest to expose the Deployment
kubectl apply -f service.yaml -n dev
```

```bash
# List Services in the 'dev' namespace
kubectl get service -n dev
```

```bash
# Example output:
NAME                 TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
helloworld-service   NodePort   10.104.224.210   <none>        8080:31834/TCP   11s
```

```bash
# Tested accessing the NGINX application using the node's IP + the Service port
# Example: http://<node-ip>:<nodePort>
```
