# Sprint 4: Openshift Deployment Guide

## Requirements

- Login to redhat sandbox and choose openshift  
   https://developers.redhat.com/developer-sandbox
- Login as a developer to redhat console.
- Choose Import yaml from local machine or use OpenShift command line terminal to create your objects (deployment, service, ..)
- Create a route to expose your application (service) for access from outside of the Kubernetes cluster.
- Document all the steps on github in readme file.
- Quick Demo showing the code, yaml files, pods on openshift and the application

## Red Hat OpenShift Container Platform Features
● Developer workflow
Integrates a built-in container registry, Continuous Integration/Continuous Delivery (CI/CD) pipelines, and Source-to-Image (S2I), a tool to build artifacts from source repositories to container images.

● Routes
Exposes services to the outside world easily.

● Metrics and logging
Includes a built-in and self-analyzing metrics service and aggregated logging.

● Unified UI
Provides unified tools and an integrated UI to manage the different capabilities.

## 1. Update the DB YAML File to Solve the Permission Denied Error

The logs show that MongoDB starts correctly, but it cannot write to `/data/db`:

```text
Permission denied: "/data/db/journal"
```

This can be resolved by using a **PersistentVolumeClaim (PVC)** to provide persistent storage for MongoDB.


## 2. Create a PVC

Create a file named `mongo-pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongo-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

Apply the PVC:

```bash
oc apply -f mongo-pvc.yaml
```

Verify that the PVC was created:

```bash
oc get pvc
```


## 3. Update the MongoDB Deployment to Use the PVC

Update the MongoDB Deployment so that the PVC is mounted at `/data/db`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo-deployment
  labels:
    app: mongo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo
  template:
    metadata:
      labels:
        app: mongo
    spec:
      containers:
        - name: mongo-container
          image: marwaahmed11/mongodb:v2
          ports:
            - containerPort: 27017
          volumeMounts:
            - name: mongo-data
              mountPath: /data/db
      volumes:
        - name: mongo-data
          persistentVolumeClaim:
            claimName: mongo-pvc
```

Apply the updated Deployment:

```bash
oc apply -f mongo-deployment.yaml
```

Verify the Deployment and Pod:

```bash
oc get deployments
oc get pods
```

Check the MongoDB logs:

```bash
oc logs <mongo-pod-name>
```

## 4. Update the Frontend API URL

The frontend needs to communicate with the backend through the OpenShift **Route**.

### Step 1: Navigate to the Frontend Service Directory

```bash
cd client/src/services
```

### Step 2: Update the API URL

Update the API URL in the frontend service:

```javascript
const apiUrl =
  "http://backend-route-mdarwish11-dev.apps.rm2.thpm.p1.openshiftapps.com/api/tasks";
```

> This URL uses the OpenShift backend Route to allow the frontend to communicate with the backend.

## 5. Build and Push the Frontend Docker Image

### Step 1: Build the New Frontend Image

From the frontend directory, run:

```bash
docker build -t marwaahmed11/frontend-oc:v2 .
```

### Step 2: Push the Image to Docker Hub

```bash
docker push marwaahmed11/frontend-oc:v2
```

## 6. Deploy the Updated Frontend Image

Update the frontend Deployment to use:

```yaml
image: marwaahmed11/frontend-oc:v2
```

Then apply the updated YAML:

```bash
oc apply -f frontend-deployment.yaml
```

Verify the frontend Pod:

```bash
oc get pods
```


## 7. Check the Frontend Route

List all Routes:

```bash
oc get routes
```

You should see the frontend Route.

To get only the frontend Route URL:

```bash
oc get route <frontend-route-name> -o jsonpath='{.spec.host}'
```

Open the returned URL in a browser to access the application.


## 8. Verify the Application

Verify that all required OpenShift resources are running:

```bash
oc get pods
oc get deployments
oc get services
oc get routes
oc get pvc
```
## 9. Quick Demo

During the demo, show:

1. The project source code on GitHub.
2. The MongoDB PVC YAML file.
3. The MongoDB Deployment YAML file.
4. The frontend and backend Deployment YAML files.
5. Running Pods:

```bash
oc get pods
```

6. Services:

```bash
oc get svc
```

7. Routes:

```bash
oc get routes
```

8. Persistent Volume Claims:

```bash
oc get pvc
```

9. Finally, open the **frontend Route** in the browser and demonstrate the application.

http://frontend-route-mdarwish11-dev.apps.rm2.thpm.p1.openshiftapps.com/
<img width="1622" height="745" alt="image" src="https://github.com/user-attachments/assets/ac13b013-3385-43d7-83c3-6b17e3361760" />

http://backend-route-mdarwish11-dev.apps.rm2.thpm.p1.openshiftapps.com/api/tasks
<img width="1622" height="745" alt="image" src="https://github.com/user-attachments/assets/28943681-1992-4e28-8173-0be55bdfb21f" />
