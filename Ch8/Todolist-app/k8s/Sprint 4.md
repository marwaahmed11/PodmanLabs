# Sprint 4: Kubernetes Deployment Guide

## Requirements

- Create new Docker images reflecting the newly added features for the **backend, frontend, and database**.
- Push the new images to the container registry.
- Set up a local Kubernetes cluster using **Minikube**.
- Create the required Kubernetes resources:
  1. **Deployment** — Deploy the application using Docker images from the container registry.
  2. **NodePort Service** — Expose the application so that it can be accessed from outside the Kubernetes cluster.
- Document all implementation steps in this Markdown file.


# 1. Update the Frontend API URL

The frontend needs to communicate with the backend through the Kubernetes **NodePort Service**.

### Step 1: Navigate to the frontend service directory

```bash
cd client/src/services
```

### Step 2: Update the API URL

```javascript
// const apiUrl = "http://minikubeip:nodeportIP/api/tasks";
const apiUrl = "http://192.168.49.2:30038/api/tasks";
```

> **Note:** `192.168.49.2` is the Minikube IP, while `30038` is the NodePort assigned to the backend Service.



# 2. Build and Push the Frontend Docker Image

### Step 1: Build the new frontend image

```bash
docker build -t frontend:v3 .
```

### Step 2: Tag the image with the Docker Hub repository name

```bash
docker tag frontend:v3 marwaahmed11/frontend:v3
```

### Step 3: Push the image to Docker Hub

```bash
docker push marwaahmed11/frontend:v3
```

The image can now be pulled by Kubernetes from the container registry.



# 3. Kubernetes and Minikube

## What is Kubernetes?

**Kubernetes** is a container orchestration platform used to manage containerized applications.

### Why Kubernetes?

#### Main Kubernetes Benefits

Kubernetes provides several important capabilities:

- **Automated Scheduling** — Kubernetes schedules containers on available nodes and helps optimize resource utilization.
- **Self-Healing** — Kubernetes can restart failed containers and replace unhealthy Pods.
- **Automated Rollouts and Rollbacks** — Kubernetes supports controlled application updates and allows previous versions to be restored.
- **Horizontal Scaling and Load Balancing** — Applications can be scaled by increasing or decreasing the number of Pod replicas.
- **Resource Utilization** — Kubernetes provides mechanisms for managing and optimizing resource usage.


# 4. What is Minikube?

**Minikube** is a tool used to run a local Kubernetes cluster for development and testing.

Unlike a production Kubernetes cluster, which normally consists of multiple machines, Minikube can run a Kubernetes cluster locally using a single VM or container.

A Minikube cluster contains both:

### Control Plane Components

- Kubernetes API Server
- Scheduler
- Controller Manager

### Worker Components

- Kubelet
- Container Runtime
- kube-proxy

![Minikube Kubernetes Architecture](https://github.com/user-attachments/assets/a81e79e6-9438-443a-9d0d-de365ac110ca)


# 5. Kubernetes Objects

Kubernetes uses objects to represent the desired state of applications and infrastructure.

Common Kubernetes objects include:

- Pod
- ReplicaSet
- Deployment
- Service
- ConfigMap
- Secret



# 6. Pod

A **Pod** is the smallest deployable unit in Kubernetes.

A Pod contains one or more containers that are scheduled together on the same Kubernetes node.

![Kubernetes Pod](https://github.com/user-attachments/assets/eb7705e1-a02d-47a1-8c27-f4e2f1770866)


<img width="723" height="386" alt="image" src="https://github.com/user-attachments/assets/5258d94a-b289-4ae2-a997-80e2ffb735ad" />

## Containers inside the same Pod

Containers in the same Pod share:

- The same network namespace
- The same IP address
- The same localhost interface
- Volumes attached to the Pod

Therefore, containers in the same Pod can communicate with each other using `localhost`.


Pods are normally accessed internally through Kubernetes networking. To expose an application outside the cluster, a **Service** such as NodePort can be used.

![Kubernetes Pod Networking](https://github.com/user-attachments/assets/e19f8993-4710-47ee-b257-6497d5d0dff1)



# 7. Configuring Kubernetes Objects

There are two common approaches for creating Kubernetes resources.

## 7.1 Imperative Approach

With the imperative approach, commands are used directly to create or modify resources.

Example:

```bash
kubectl run example-pod \
  --image=quay.io/example/awesome-container \
  --env="GREETING=Hello from the awesome container" \
  --port=8080 \
  --dry-run=client \
  -o yaml
```

The `--dry-run=client -o yaml` options can be used to generate a YAML definition without actually creating the resource.



## 7.2 Declarative Approach

With the declarative approach, Kubernetes resources are defined in YAML files.

Example:

```bash
kubectl apply -f pod-definition.yaml
```

Kubernetes reads the YAML file and attempts to make the cluster match the desired state defined in the file.

For this project, the **declarative approach** is recommended because Kubernetes resources can be stored and version-controlled together with the application code.


# 8. Kubernetes Services

A Kubernetes **Service** provides a stable network endpoint for accessing Pods.

Pods are ephemeral, meaning their IP addresses can change when Pods are recreated.

A Service provides a stable way to communicate with those Pods.

## Types of Services

### 8.1 ClusterIP

`ClusterIP` is the default Service type.

It exposes the application **inside the Kubernetes cluster**.

It is commonly used for internal communication between application components.

### 8.2 NodePort

A `NodePort` Service exposes an application outside the Kubernetes cluster.

The Service opens a port on the Kubernetes node, normally in the range:

```text
30000 - 32767
```

External clients can then access the application using:

```text
<NodeIP>:<NodePort>
```

For Minikube:

```text
Minikube IP + NodePort
```

For example:

```text
192.168.49.2:30038
```

![Kubernetes NodePort Service](https://github.com/user-attachments/assets/2f0da5c7-6e5a-4b9c-a793-6094301dadc2)


### 8.3 LoadBalancer

A `LoadBalancer` Service exposes an application through an external load balancer.

This is commonly used in cloud environments where the cloud provider can provision a load balancer.


![Kubernetes LoadBalancer](https://github.com/user-attachments/assets/c96988f9-07b5-49bf-bcfc-9e698c7c578f)

> **Note:** In a local Minikube environment, `NodePort` is commonly used for exposing applications during development and testing.

# 9. Labels and Selectors

Labels are key-value pairs attached to Kubernetes objects.

Example:

```yaml
labels:
  app: backend
```

A Service or other Kubernetes object can use a **selector** to identify the Pods it should target.

Example:

```yaml
selector:
  app: backend
```

The label on the Pod and the selector on the Service must match.

![Labels and Selectors](https://github.com/user-attachments/assets/e8d56f3d-46dd-4e07-970c-93d9d408c149)


# 10. ReplicaSet

A **ReplicaSet** ensures that a specified number of Pod replicas are running.

For example, if the desired number of replicas is:

```yaml
replicas: 3
```

Kubernetes attempts to keep three matching Pods running.


![Kubernetes ReplicaSet](https://github.com/user-attachments/assets/6627711f-acfd-4f1e-8f7f-58509c64e0c9)


# 11. Deployment

A **Deployment** is a higher-level Kubernetes object used to manage application Pods.

A Deployment manages ReplicaSets, which in turn manage the Pods.

The relationship can be represented as:

![Kubernetes Deployment](https://github.com/user-attachments/assets/e58010bb-60b7-4d45-8c79-cae03c259c1d)

A Deployment provides capabilities such as:

- Managing Pod replicas
- Updating application versions
- Rolling out new versions
- Rolling back to previous versions
- Maintaining the desired number of Pods


# 12. Deployment Strategies

The Deployment strategy defines how Kubernetes replaces old Pods with new Pods.

The two main strategies are:

- `RollingUpdate`
- `Recreate`

## 12.1 RollingUpdate

`RollingUpdate` is the default Deployment strategy.

Kubernetes gradually replaces old Pods with new Pods.

This allows the application to remain available during the update when enough replicas are configured.


## 12.2 Recreate

With the `Recreate` strategy, Kubernetes terminates all existing Pods before creating the new Pods.

Example:

```yaml
strategy:
  type: Recreate
```
<img width="730" height="592" alt="image" src="https://github.com/user-attachments/assets/45f66953-8f65-4a7c-9bed-50bade4ed31b" />


# 13. Get the Minikube IP

After starting Minikube, retrieve the cluster IP using:

```bash
minikube ip
```

Example output:

```text
192.168.49.2
```

The Minikube IP can be combined with a NodePort to access an application.

For example:

```text
http://192.168.49.2:30038/api/tasks
```

<img width="592" height="443" alt="image" src="https://github.com/user-attachments/assets/91f5c622-ed49-4835-9e21-be57eb30f64d" />

```text
http://192.168.49.2:30032/api/tasks
```

<img width="1102" height="742" alt="image" src="https://github.com/user-attachments/assets/b34fac21-b28f-459d-af68-9073a32d052d" />


# 14. Test the Backend

The backend can be tested through its NodePort.

Example:

```text
http://192.168.49.2:30032/api/tasks/ping
```

If the backend is running correctly and the NodePort is configured correctly, this endpoint should return the expected health-check response.

# 15. Test Frontend-to-Backend Communication

The frontend uses the backend NodePort to communicate with the backend application:

```javascript
const apiUrl = "http://192.168.49.2:30038/api/tasks";
```

> **Important:** The exact NodePort values may differ depending on the Kubernetes Service definitions. Always verify the assigned ports using `kubectl get services`.


# 16. Useful Kubernetes Commands

Check the Minikube status:

```bash
minikube status
```

Start Minikube:

```bash
minikube start
```

Get the Minikube IP:

```bash
minikube ip
```

Check Kubernetes nodes:

```bash
kubectl get nodes
```

List Pods:

```bash
kubectl get pods
```

List Deployments:

```bash
kubectl get deployments
```

List Services:

```bash
kubectl get services
```

List all resources:

```bash
kubectl get all
```

Apply a Kubernetes YAML file:

```bash
kubectl apply -f deployment.yaml
```

Delete resources defined in a YAML file:

```bash
kubectl delete -f deployment.yaml
```

View Pod details:

```bash
kubectl describe pod <pod-name>
```

View Pod logs:

```bash
kubectl logs <pod-name>
```

#  Summary

- In Sprint 4, the application is migrated from standalone Docker containers to a Kubernetes-based deployment running on Minikube.
- Minikube provides a local Kubernetes environment where the complete application can be deployed and tested before moving to a larger or cloud-based Kubernetes cluster.



## Recommended Video

### Kubernetes Crash Course: Learn the Basics and Build a Microservice Application

[Watch the recommended video](https://www.youtube.com/watch?v=XuSQU5Grv1g&t=5513s)



