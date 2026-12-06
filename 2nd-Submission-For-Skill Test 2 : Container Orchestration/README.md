# Skill Test 2: Container Orchestration Using Kubernetes (KIND)

## 1. Project Introduction

This project demonstrates the deployment and orchestration of a
microservices-based application using Docker and Kubernetes.

The application consists of four independent microservices developed
using Node.js and Express.js.

Kubernetes in Docker (KIND) is used to create a local Kubernetes
cluster and manage the deployment, networking, health checks,
scaling and availability of the microservices.

---

## 2. Project Objectives

- Set up a local Kubernetes cluster using KIND.
- Containerize all four microservices using Docker.
- Build Docker images for each microservice.
- Load Docker images into the KIND Kubernetes cluster.
- Create Kubernetes Deployment YAML files.
- Create Kubernetes Service YAML files.
- Establish communication between microservices.
- Access the application through the Gateway Service.
- Validate application APIs using curl.
- Understand Kubernetes scaling and self-healing.
- Document and submit the project through GitHub.

---

## 3. Table of Contents

1. Project Introduction
2. Project Objectives
3. Table of Contents
4. Tools and Technologies
5. Application Architecture
6. Microservices Details
7. Prerequisites Verification
8. KIND Cluster Creation
9. Kubernetes Context Verification
10. Namespace Creation
11. Source Code Repository
12. Application Source Code Verification
13. Dockerfile Verification
14. Docker Image Creation
15. Docker Image Verification
16. Loading Docker Images into KIND
17. GitHub Repository Synchronization
18. Submission Directory Creation
19. Kubernetes Deployment YAML Files
20. Kubernetes Service YAML Files
21. Deploying the Application
22. Kubernetes Resource Verification
23. Accessing the Gateway Service
24. API Testing
25. Logs and Troubleshooting
26. Scaling the Application
27. Kubernetes Self-Healing
28. Project Folder Structure
29. GitHub Submission
30. GitHub Authentication Troubleshooting
31. Screenshots
32. Resource Cleanup
33. Project Conclusion

---

## 4. Tools and Technologies

| Tool | Purpose |
|------|---------|
| Windows | Host operating system |
| WSL2 Ubuntu | Linux working environment |
| Docker Desktop | Container management |
| Docker | Building container images |
| Kubernetes | Container orchestration |
| KIND | Local Kubernetes cluster |
| kubectl | Kubernetes resource management |
| Node.js | Application runtime |
| Express.js | REST API development |
| Axios | Microservice communication |
| YAML | Kubernetes configuration |
| Git | Version control |
| GitHub | Source code and assignment submission |
| curl | API testing |

---

## 5. Application Architecture

The Gateway Service acts as the entry point for the application.

It receives client requests and forwards them to the appropriate
backend microservice using Kubernetes Service names.

```text
                    Client / curl
                          |
                          |
                  Gateway Service
                      Port 3003
                          |
          ---------------------------------
          |               |               |
     User Service    Product Service   Order Service
       Port 3000        Port 3001       Port 3002
          |               |               |
       User Pod       Product Pod      Order Pod
```

All four microservices are deployed inside the same Kubernetes
namespace called `microservices`.

Kubernetes ClusterIP Services provide internal communication
between the microservices.

---

## 6. Microservices Details

| Microservice | Port | Responsibility |
|--------------|------|----------------|
| user-service | 3000 | Provides user information |
| product-service | 3001 | Provides product information |
| order-service | 3002 | Creates and retrieves orders |
| gateway-service | 3003 | Routes client requests |

### API Endpoints

| HTTP Method | Endpoint | Purpose |
|-------------|----------|---------|
| GET | /health | Gateway health check |
| GET | /api/users | Retrieve users |
| GET | /api/products | Retrieve products |
| GET | /api/orders | Retrieve orders |
| POST | /api/orders | Create a new order |

---

## 7. Prerequisites Verification

### Step 1: Open Windows PowerShell

Launch Windows PowerShell and enter the Ubuntu WSL environment.

```bash
wsl -d Ubuntu
```

Navigate to the home directory.

```bash
cd ~
```

### Step 2: Verify Docker Installation

```bash
docker --version
```

Docker version observed:

```text
Docker version 29.8.0
```

Verify Docker connectivity.

```bash
docker ps
```

### Docker WSL Integration Issue

Initially, Docker was not accessible from Ubuntu WSL.

The following error was encountered:

```text
The command 'docker' could not be found in this WSL 2 distro.
```

To resolve the issue:

1. Open Docker Desktop.
2. Navigate to Settings.
3. Select Resources.
4. Select WSL Integration.
5. Enable integration for Ubuntu.
6. Apply the changes and restart Docker Desktop if required.

Verify Docker again.

```bash
docker --version
docker ps
```

### Step 3: Verify KIND Installation

```bash
kind version
```

Observed version:

```text
kind v0.31.0
```

### Step 4: Verify kubectl Installation

```bash
kubectl version --client
```

Observed version:

```text
Client Version: v1.36.1
Kustomize Version: v5.8.1
```

### Step 5: Verify Git Installation

```bash
git --version
```

Observed version:

```text
git version 2.43.0
```

### Step 6: Verify Current Directory

```bash
pwd
```

Output:

```text
/home/amya
```

The step-7 is shown in below picture

<img width="1917" height="570" alt="image" src="https://github.com/user-attachments/assets/87302d76-dc8b-438a-8826-a7bada67b937" />

---

## 8. KIND Cluster Creation

Create a local Kubernetes cluster using KIND.

```bash
kind create cluster --name microservices-cluster
```

During cluster creation, KIND performs the following operations:

- Downloads or verifies the Kubernetes node image.
- Prepares the Kubernetes node.
- Writes cluster configuration.
- Starts the control plane.
- Installs the Container Network Interface.
- Installs the default StorageClass.
- Configures the kubectl context.

Cluster name:

```text
microservices-cluster
```

Kubernetes node version:

```text
v1.35.0
```

Verify cluster information.

```bash
kubectl cluster-info --context kind-microservices-cluster
```

List available KIND clusters.

```bash
kind get clusters
```

Output:

```text
microservices-cluster
```

The step-8 is shown in below picture

<img width="1917" height="610" alt="image" src="https://github.com/user-attachments/assets/8eb41879-f72e-4c1d-97ae-e7fddf28bb69" />

---

## 9. Kubernetes Context Verification

List all available Kubernetes contexts.

```bash
kubectl config get-contexts
```

Switch to the KIND cluster context.

```bash
kubectl config use-context kind-microservices-cluster
```

Verify the current context.

```bash
kubectl config current-context
```

Output:

```text
kind-microservices-cluster
```

Verify Kubernetes nodes.

```bash
kubectl get nodes
```

Observed node status:

```text
NAME                                 STATUS   ROLES
microservices-cluster-control-plane  Ready    control-plane
```

Verify the KIND Docker container.

```bash
docker ps
```

Verify Kubernetes system pods.

```bash
kubectl get pods -A
```

The Kubernetes system components include:

- CoreDNS
- etcd
- kube-apiserver
- kube-controller-manager
- kube-scheduler
- kube-proxy
- kindnet
- local-path-provisioner

Verify cluster information again.

```bash
kubectl cluster-info
```

The step-9 is shown in below picture

<img width="1917" height="686" alt="image" src="https://github.com/user-attachments/assets/3414774d-31a2-472a-a90c-469c60bd5554" />

---

## 10. Namespace Creation

Create a dedicated namespace for the application.

```bash
kubectl create namespace microservices
```

Output:

```text
namespace/microservices created
```

Verify namespaces.

```bash
kubectl get namespaces
```

Set the namespace as the default namespace for the current context.

```bash
kubectl config set-context --current --namespace=microservices
```

Verify the namespace configuration.

```bash
kubectl config view --minify
```

Purpose of namespace:

- Organizes Kubernetes resources.
- Provides logical separation between applications.
- Simplifies resource management.
- Helps avoid naming conflicts.

---

The step-10 is shown in below picture

<img width="1917" height="327" alt="image" src="https://github.com/user-attachments/assets/ace28440-e334-4aa7-b245-3b3ccf9308d8" />


## 11. Source Code Repository

Original project repository:

https://github.com/mohanDevOps-arch/Microservices-Task

Forked GitHub repository:

https://github.com/amyadjs-tech/Microservices-Task

Attempt to clone the original repository.

```bash
git clone https://github.com/mohanDevOps-arch/Microservices-Task.git
```

The following error occurred because the repository was already
available locally.

```text
fatal: destination path 'Microservices-Task' already exists
and is not an empty directory.
```

Instead of cloning again, navigate to the existing repository.

```bash
cd ~/Microservices-Task
```

Verify the files.

```bash
ls -lrt
```

Navigate to the Microservices directory.

```bash
cd Microservices
```

Verify the current directory.

```bash
pwd
```

Output:

```text
/home/amya/Microservices-Task/Microservices
```

List all microservices.

```bash
ls -lrt
```

Output:

```text
gateway-service
order-service
product-service
user-service
```

List all application files.

```bash
find . -maxdepth 2 -type f
```

Each microservice contains the following files:

```text
Dockerfile
app.js
package.json
```

The step-11 is shown in below picture

<img width="1917" height="772" alt="image" src="https://github.com/user-attachments/assets/954af017-81f2-4efc-ab21-b0bc82464dd4" />

---

## 12. Application Source Code Verification

### Step 1: Verify Gateway Service Files

```bash
ls gateway-service
```

Output:

```text
Dockerfile
app.js
package.json
```

### Step 2: Verify package.json

```bash
cat gateway-service/package.json
```

Content:

```json
{
    "name": "microservice",
    "version": "1.0.0",
    "dependencies": {
        "axios": "^0.24.0",
        "express": "^4.17.1"
    },
    "scripts": {
        "start": "node app.js"
    }
}
```

The application starts using the following command:

```bash
npm start
```

Internally, npm executes:

```bash
node app.js
```

### Step 3: Verify Gateway Service Source Code

```bash
cat gateway-service/app.js
```

The Gateway Service runs on port 3003.

It communicates with the backend microservices using the following
internal service URLs:

```text
http://user-service:3000/users
http://product-service:3001/products
http://order-service:3002/orders
```

### Step 4: Verify User Service

```bash
cat user-service/app.js
```

User Service port:

```text
3000
```

Available endpoints:

```text
GET /health
GET /users
```

Sample user data:

```json
[
    {
        "id": 1,
        "name": "John Doe"
    },
    {
        "id": 2,
        "name": "Jane Smith"
    }
]
```

### Step 5: Verify Product Service

```bash
cat product-service/app.js
```

Product Service port:

```text
3001
```

Available endpoints:

```text
GET /health
GET /products
```

Sample product data:

```json
[
    {
        "id": 1,
        "name": "Laptop",
        "price": 999
    },
    {
        "id": 2,
        "name": "Phone",
        "price": 699
    }
]
```

### Step 6: Verify Order Service

```bash
cat order-service/app.js
```

Order Service port:

```text
3002
```

Available endpoints:

```text
GET /health
GET /orders
POST /orders
```

The Order Service stores order information in an in-memory array.

Order data is not permanently stored in a database.

---

The step-12 is shown in below pictures

<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/391553ee-6a65-4c9b-90d4-d59571731a80" />
<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/7dd11f1b-77a3-4337-aca1-2b4a1b018636" />
<img width="1910" height="1021" alt="image" src="https://github.com/user-attachments/assets/a0b6a320-a204-4ef5-bcd4-d1a29a31304b" />
<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/0223e4f8-5d7d-4464-8868-fe1cff3169f5" />

## 13. Dockerfile Verification

All four microservices use Node.js 20 Alpine as the base image.

### User Service Dockerfile

```bash
cat user-service/Dockerfile
```

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### Product Service Dockerfile

```bash
cat product-service/Dockerfile
```

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3001

CMD ["npm", "start"]
```

### Order Service Dockerfile

```bash
cat order-service/Dockerfile
```

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3002

CMD ["npm", "start"]
```

### Gateway Service Dockerfile

```bash
cat gateway-service/Dockerfile
```

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3003

CMD ["npm", "start"]
```

### Dockerfile Explanation

| Instruction | Purpose |
|-------------|---------|
| FROM | Specifies the base image |
| WORKDIR | Sets the container working directory |
| COPY | Copies files into the container |
| RUN | Executes commands during image creation |
| EXPOSE | Documents the application port |
| CMD | Specifies the container startup command |

---

The step-13 is shown in below pictures

<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/54dff590-f784-4886-a668-922f2ec4f7b0" />
<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/88350b06-1938-4fbc-a9bb-a42505c03aad" />

## 14. Docker Image Creation

Navigate to the Microservices directory.

```bash
cd ~/Microservices-Task/Microservices
```

### Build User Service Image

```bash
docker build -t user-service:1.0.0 ./user-service
```

### Build Product Service Image

```bash
docker build -t product-service:1.0.0 ./product-service
```

### Build Order Service Image

```bash
docker build -t order-service:1.0.0 ./order-service
```

### Build Gateway Service Image

```bash
docker build -t gateway-service:1.0.0 ./gateway-service
```

All four Docker images were successfully built.

---

The step-14 is shown in below pictures

<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/f9723ad3-586e-4d63-9bd6-3824b3fee7e5" />
<img width="1917" height="357" alt="image" src="https://github.com/user-attachments/assets/42b1627b-34ab-4be4-af86-7eb66ecb0546" />
<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/756dc50f-71c9-432d-a9ea-7a2cc2397f8e" />



## 15. Docker Image Verification

List all available Docker images.

```bash
docker images
```

Filter the required images.

```bash
docker images | grep -E 'user-service|product-service|order-service|gateway-service'
```

Successfully created images:

| Docker Image | Tag |
|--------------|-----|
| user-service | 1.0.0 |
| product-service | 1.0.0 |
| order-service | 1.0.0 |
| gateway-service | 1.0.0 |

The Docker images are initially stored in the local Docker environment.

---

The step-15 is shown in below pictures

<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/f3b3f0e8-d587-4e59-ad82-89ba842da388" />
<img width="1917" height="692" alt="image" src="https://github.com/user-attachments/assets/d720cfc0-99b2-4428-9761-63b470a0c8c3" />

## 16. Loading Docker Images into KIND

The KIND Kubernetes node has its own container runtime.

Therefore, locally built Docker images must be loaded into the
KIND cluster before creating the Kubernetes deployments.

### Load User Service Image

```bash
kind load docker-image user-service:1.0.0 --name microservices-cluster
```

### Load Product Service Image

```bash
kind load docker-image product-service:1.0.0 --name microservices-cluster
```

### Load Order Service Image

```bash
kind load docker-image order-service:1.0.0 --name microservices-cluster
```

### Load Gateway Service Image

```bash
kind load docker-image gateway-service:1.0.0 --name microservices-cluster
```

### Verify Images Inside KIND

```bash
docker exec microservices-cluster-control-plane crictl images
```

The following images were successfully verified inside the
Kubernetes node.

```text
docker.io/library/gateway-service   1.0.0
docker.io/library/order-service     1.0.0
docker.io/library/product-service   1.0.0
docker.io/library/user-service      1.0.0
```

No external container registry is required for this local deployment.

---

The step-16 is shown in below picture

<img width="1917" height="737" alt="image" src="https://github.com/user-attachments/assets/0cc709af-81c7-443a-a55c-87566858c828" />

## 17. GitHub Repository Synchronization

Navigate to the repository root directory.

```bash
cd ~/Microservices-Task
```

Verify the current directory.

```bash
pwd
```

Verify the Git remote.

```bash
git remote -v
```

Configure the forked GitHub repository as origin.

```bash
git remote set-url origin https://github.com/amyadjs-tech/Microservices-Task.git
```

Verify the remote repository again.

```bash
git remote -v
```

Verify Git status.

```bash
git status
```

Verify the current branch.

```bash
git branch --show-current
```

Output:

```text
main
```

Pull the latest changes from GitHub.

```bash
git pull --ff-only origin main
```

The existing submission folders were successfully downloaded
into the local repository.

Verify the repository contents.

```bash
ls -lrt
```

---

The step-17 is shown in below pictures

<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/c6c72d1c-fa9f-484a-b615-e66c6b09b0b7" />
<img width="1917" height="1027" alt="image" src="https://github.com/user-attachments/assets/a74a77cd-55c7-4ddf-b4cb-d27a7bc2943e" />


## 18. Submission Directory Creation

The following directory is used for the Kubernetes assignment:

```text
2nd-Submission-For-Skill Test 2 : Container Orchestration
```

Navigate to the submission directory.

```bash
cd ~/Microservices-Task

cd "2nd-Submission-For-Skill Test 2 : Container Orchestration"
```

Verify the current directory.

```bash
pwd
```

Create the required Kubernetes directories.

```bash
mkdir -p deployments services
```

Create the Screenshots directory if it does not already exist.

```bash
mkdir -p Screenshots
```

Verify the directories.

```bash
ls -lrt
```

Expected structure:

```text
deployments
services
Screenshots
```

Verify application endpoints before creating Kubernetes resources.

```bash
grep -nE 'listen|PORT|app.get|app.post' ~/Microservices-Task/Microservices/*/app.js
```

Verify the Gateway Service communication URLs.

```bash
cat ~/Microservices-Task/Microservices/gateway-service/app.js
```

The Kubernetes Service names must match the hostnames used in
the Gateway Service source code.

---

The step-18 is shown in below pictures

<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/93c970cb-1426-4fb0-a8e4-13d9123ca301" />
<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/48120b07-67f7-4d1f-a449-263e7133b1c0" />
<img width="1917" height="280" alt="image" src="https://github.com/user-attachments/assets/9d0279b1-962d-4b01-aab1-f0c19a3a810b" />

## 19. Kubernetes Deployment YAML Files

The following manifests provide a reproducible deployment
configuration using the verified image names, ports and health
endpoints.

Each microservice initially uses one replica.

### 19.1 User Service Deployment

Create the YAML file.

```bash
vi deployments/user-service.yaml
```

Add the following configuration.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: microservices
spec:
  replicas: 1
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
        - name: user-service
          image: user-service:1.0.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 15
```

### 19.2 Product Service Deployment

```bash
vi deployments/product-service.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
  namespace: microservices
spec:
  replicas: 1
  selector:
    matchLabels:
      app: product-service
  template:
    metadata:
      labels:
        app: product-service
    spec:
      containers:
        - name: product-service
          image: product-service:1.0.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3001
          readinessProbe:
            httpGet:
              path: /health
              port: 3001
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 3001
            initialDelaySeconds: 10
            periodSeconds: 15
```

### 19.3 Order Service Deployment

```bash
vi deployments/order-service.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: microservices
spec:
  replicas: 1
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: order-service:1.0.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3002
          readinessProbe:
            httpGet:
              path: /health
              port: 3002
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 3002
            initialDelaySeconds: 10
            periodSeconds: 15
```

### 19.4 Gateway Service Deployment

```bash
vi deployments/gateway-service.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gateway-service
  namespace: microservices
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gateway-service
  template:
    metadata:
      labels:
        app: gateway-service
    spec:
      containers:
        - name: gateway-service
          image: gateway-service:1.0.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3003
          readinessProbe:
            httpGet:
              path: /health
              port: 3003
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 3003
            initialDelaySeconds: 10
            periodSeconds: 15
```

### Deployment Configuration Explanation

| Parameter | Purpose |
|-----------|---------|
| apiVersion | Kubernetes API version |
| kind | Type of Kubernetes resource |
| metadata | Resource identification |
| namespace | Namespace where resource is deployed |
| replicas | Number of desired pods |
| selector | Identifies pods managed by deployment |
| labels | Identifies and groups pods |
| image | Docker image used by the container |
| imagePullPolicy | Controls container image pulling |
| containerPort | Application container port |
| readinessProbe | Checks whether a pod can receive traffic |
| livenessProbe | Checks whether a container needs restarting |

---

The step-19 is shown in below pictures

<img width="1917" height="1030" alt="image" src="https://github.com/user-attachments/assets/0599e57a-eb54-4f95-8270-73930c251809" />
<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/b94f612e-c7c7-4d64-a734-956a07061fa8" />
<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/a262efb5-c1a7-4eaa-85dc-2c54b737715d" />
<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/c45b730b-104e-4f9d-9e96-7b343a8c750d" />

## 20. Kubernetes Service YAML Files

Kubernetes Services provide stable networking and DNS names
for communication between microservices.

### 20.1 User Service

```bash
vi services/user-service.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
  namespace: microservices
spec:
  type: ClusterIP
  selector:
    app: user-service
  ports:
    - port: 3000
      targetPort: 3000
      protocol: TCP
```

### 20.2 Product Service

```bash
vi services/product-service.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-service
  namespace: microservices
spec:
  type: ClusterIP
  selector:
    app: product-service
  ports:
    - port: 3001
      targetPort: 3001
      protocol: TCP
```

### 20.3 Order Service

```bash
vi services/order-service.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: microservices
spec:
  type: ClusterIP
  selector:
    app: order-service
  ports:
    - port: 3002
      targetPort: 3002
      protocol: TCP
```

### 20.4 Gateway Service

```bash
vi services/gateway-service.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: gateway-service
  namespace: microservices
spec:
  type: ClusterIP
  selector:
    app: gateway-service
  ports:
    - port: 3003
      targetPort: 3003
      protocol: TCP
```

### Service Configuration Explanation

| Parameter | Purpose |
|-----------|---------|
| ClusterIP | Provides internal cluster networking |
| selector | Identifies the destination pods |
| port | Port exposed by the Kubernetes Service |
| targetPort | Application port inside the destination pod |
| protocol | Network communication protocol |

### Kubernetes Internal DNS

Kubernetes provides DNS resolution for Service names.

For example:

```text
user-service
product-service
order-service
gateway-service
```

The Gateway Service can communicate with the User Service using:

```text
http://user-service:3000/users
```

Since both services are deployed inside the same namespace,
the short service name is sufficient.

The fully qualified DNS name is:

```text
user-service.microservices.svc.cluster.local
```

The step-20 is shown in below pictures

<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/e8564694-fbca-4175-9ce8-18c1eea26be9" />
<img width="1917" height="1030" alt="image" src="https://github.com/user-attachments/assets/4165279a-16dc-42c3-a789-98ddcc1c0157" />

---

## 21. Deploying the Application

The following commands deploy the application using the
Kubernetes manifests.

Verify the current Kubernetes context.

```bash
kubectl config current-context
```

Expected context:

```text
kind-microservices-cluster
```

Navigate to the submission directory.

```bash
cd ~/Microservices-Task/"2nd-Submission-For-Skill Test 2 : Container Orchestration"
```

Verify the YAML files.

```bash
ls -R
```

### Apply Deployment YAML Files

```bash
kubectl apply -f deployments/
```

Expected output:

```text
deployment.apps/gateway-service created
deployment.apps/order-service created
deployment.apps/product-service created
deployment.apps/user-service created
```

### Apply Service YAML Files

```bash
kubectl apply -f services/
```

Expected output:

```text
service/gateway-service created
service/order-service created
service/product-service created
service/user-service created
```

The step-21 is shown in below picture

<img width="1917" height="655" alt="image" src="https://github.com/user-attachments/assets/a61a02e8-e41d-4bdb-8817-61bc020b6063" />

---

## 22. Kubernetes Resource Verification

### Verify Deployments

```bash
kubectl get deployments -n microservices
```

Expected output:

```text
NAME              READY   UP-TO-DATE   AVAILABLE
gateway-service   1/1     1            1
order-service     1/1     1            1
product-service   1/1     1            1
user-service      1/1     1            1
```

### Verify Pods

```bash
kubectl get pods -n microservices
```

All application pods should be in Running status.

### Verify Pods with Additional Details

```bash
kubectl get pods -n microservices -o wide
```

### Verify Services

```bash
kubectl get svc -n microservices
```

Expected service configuration:

```text
NAME              TYPE        PORT(S)
gateway-service   ClusterIP   3003/TCP
order-service     ClusterIP   3002/TCP
product-service   ClusterIP   3001/TCP
user-service      ClusterIP   3000/TCP
```

### Verify ReplicaSets

```bash
kubectl get rs -n microservices
```

### Verify All Resources

```bash
kubectl get all -n microservices
```

### Verify Service Endpoints

```bash
kubectl get endpointslices -n microservices
```

### Verify Deployment Rollout Status

```bash
kubectl rollout status deployment/user-service -n microservices
```

```bash
kubectl rollout status deployment/product-service -n microservices
```

```bash
kubectl rollout status deployment/order-service -n microservices
```

```bash
kubectl rollout status deployment/gateway-service -n microservices
```

The step-22 is shown in below pictures

<img width="1917" height="1016" alt="image" src="https://github.com/user-attachments/assets/1a3f3f0f-08f8-4bc5-9d19-5e1af9b5a5e9" />
<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/75ab68d1-ff36-4d0b-a16f-2c6fa0efef81" />
<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/b6233d43-4afe-4984-a158-a132ab1430a5" />

---

## 23. Accessing the Gateway Service

The Gateway Service uses ClusterIP, which is accessible
internally within the Kubernetes cluster.

To access the application from the local system, use
kubectl port-forward.

```bash
kubectl port-forward svc/gateway-service 3003:3003 -n microservices
```

Expected output:

```text
Forwarding from 127.0.0.1:3003 -> 3003
Forwarding from [::1]:3003 -> 3003
```

Keep this terminal running.

Open another Ubuntu terminal to perform API testing.

Application URL:

```text
http://localhost:3003
```

The step-23 is shown in below picture

<img width="1917" height="427" alt="image" src="https://github.com/user-attachments/assets/93e9ec6a-8b79-4690-ba7c-2f283c98e5c3" />

---

## 24. API Testing

### 24.1 Gateway Health Check

```bash
curl -i http://localhost:3003/health
```

Expected response:

```json
{
    "status": "Gateway Service is healthy"
}
```

Expected HTTP status:

```text
200 OK
```

### 24.2 Retrieve Users

```bash
curl -i http://localhost:3003/api/users
```

Expected response:

```json
[
    {
        "id": 1,
        "name": "John Doe"
    },
    {
        "id": 2,
        "name": "Jane Smith"
    }
]
```

Request flow:

```text
Client
  |
Gateway Service
  |
User Service
  |
User Pod
  |
JSON Response
```

### 24.3 Retrieve Products

```bash
curl -i http://localhost:3003/api/products
```

Expected response:

```json
[
    {
        "id": 1,
        "name": "Laptop",
        "price": 999
    },
    {
        "id": 2,
        "name": "Phone",
        "price": 699
    }
]
```

### 24.4 Retrieve Orders

```bash
curl -i http://localhost:3003/api/orders
```

Expected initial response for a fresh Order Service:

```json
[]
```

### 24.5 Create a New Order

```bash
curl -i -X POST http://localhost:3003/api/orders \
-H "Content-Type: application/json" \
-d '{"userId":1,"productId":2}'
```

Example response:

```json
{
    "id": 1,
    "userId": 1,
    "productId": 2,
    "timestamp": "2026-12-05T12:00:00.000Z"
}
```

The actual timestamp depends on the time of execution.

### 24.6 Verify the Created Order

```bash
curl -i http://localhost:3003/api/orders
```

Expected response after creating an order:

```json
[
    {
        "id": 1,
        "userId": 1,
        "productId": 2,
        "timestamp": "2026-12-05T12:00:00.000Z"
    }
]
```

### 24.7 Verify Internal Microservice Communication

Execute a request from inside the Gateway deployment.

```bash
kubectl exec -n microservices deployment/gateway-service -- \
node -e "require('axios').get('http://user-service:3000/users').then(r=>console.log(r.data)).catch(e=>{console.error(e.message);process.exit(1)})"
```

Verify Product Service communication.

```bash
kubectl exec -n microservices deployment/gateway-service -- \
node -e "require('axios').get('http://product-service:3001/products').then(r=>console.log(r.data)).catch(e=>{console.error(e.message);process.exit(1)})"
```

These tests validate Kubernetes DNS resolution and internal
service-to-service communication.

---

The step-24 is shown in below pictures

<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/25d56049-ee81-4d2e-8cc8-3c702576694b" />
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/667fb88b-a0da-45bf-b954-adbd46460f82" />
<img width="1917" height="265" alt="image" src="https://github.com/user-attachments/assets/543c4b08-9081-4651-aabc-4cc44b60260e" />

## 25. Logs and Troubleshooting

### Verify User Service Logs

```bash
kubectl logs deployment/user-service -n microservices
```

### Verify Product Service Logs

```bash
kubectl logs deployment/product-service -n microservices
```

### Verify Order Service Logs

```bash
kubectl logs deployment/order-service -n microservices
```

### Verify Gateway Service Logs

```bash
kubectl logs deployment/gateway-service -n microservices
```

### Monitor Gateway Logs Continuously

```bash
kubectl logs -f deployment/gateway-service -n microservices
```

### Describe a Deployment

```bash
kubectl describe deployment gateway-service -n microservices
```

### Describe a Pod

```bash
kubectl get pods -n microservices
```

```bash
kubectl describe pod <pod-name> -n microservices
```

### Verify Kubernetes Events

```bash
kubectl get events -n microservices --sort-by=.lastTimestamp
```

### Common Kubernetes Issues

| Issue | Possible Reason | Resolution |
|-------|-----------------|------------|
| ImagePullBackOff | Docker image unavailable | Load image into KIND |
| ErrImagePull | Incorrect image name or tag | Verify image configuration |
| CrashLoopBackOff | Application startup failure | Check container logs |
| Pending | Insufficient resources or scheduling issue | Describe the pod |
| Connection refused | Incorrect application port | Verify container and service ports |
| HTTP 500 | Backend communication or application failure | Check Gateway and backend logs |
| Service unavailable | No ready matching pods | Verify labels and EndpointSlices |

### Restart a Deployment

```bash
kubectl rollout restart deployment/gateway-service -n microservices
```

Verify rollout status.

```bash
kubectl rollout status deployment/gateway-service -n microservices
```

The step-25 is shown in below picture

<img width="1917" height="682" alt="image" src="https://github.com/user-attachments/assets/d2e7ea4c-b4e7-4216-a739-d2c4cdd3e1e3" />

---

## 26. Scaling the Application

Kubernetes supports horizontal scaling by increasing the number
of pod replicas.

### Scale User Service

```bash
kubectl scale deployment user-service --replicas=3 -n microservices
```

Verify deployments.

```bash
kubectl get deployments -n microservices
```

Verify User Service pods.

```bash
kubectl get pods -n microservices -l app=user-service
```

### Scale Product Service

```bash
kubectl scale deployment product-service --replicas=2 -n microservices
```

### Scale Gateway Service

```bash
kubectl scale deployment gateway-service --replicas=2 -n microservices
```

Verify all pods.

```bash
kubectl get pods -n microservices
```

Kubernetes Services distribute connections among their ready
backend pods.

The Order Service should remain at one replica for this project
because order information is stored in memory.

Multiple Order Service replicas would maintain separate order
arrays and could return inconsistent order information.

A shared database is required for reliable horizontal scaling
of the Order Service.

### Restore Original Replica Counts

```bash
kubectl scale deployment user-service --replicas=1 -n microservices
```

```bash
kubectl scale deployment product-service --replicas=1 -n microservices
```

```bash
kubectl scale deployment gateway-service --replicas=1 -n microservices
```

The step-26 is shown in below picture

<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/7fc0b7fb-5ed7-4297-84c6-2ab75d7ca4e6" />

---

## 27. Kubernetes Self-Healing

Kubernetes automatically maintains the desired number of replicas.

To demonstrate self-healing, first verify the existing pods.

```bash
kubectl get pods -n microservices
```

Delete a User Service pod.

```bash
kubectl delete pod -l app=user-service -n microservices
```

Monitor the pods.

```bash
kubectl get pods -n microservices -w
```

The Deployment and ReplicaSet automatically create a replacement
pod to maintain the desired replica count.

Press CTRL+C to stop monitoring.

Verify the new pod.

```bash
kubectl get pods -n microservices
```

This demonstrates Kubernetes self-healing capabilities.

---

The step-27 is shown in below picture

<img width="1917" height="517" alt="image" src="https://github.com/user-attachments/assets/204920cc-795f-455c-85a5-c83284973145" />

## 28. Project Folder Structure

```text
Microservices-Task/
|
|-- Microservices/
|   |-- gateway-service/
|   |   |-- Dockerfile
|   |   |-- app.js
|   |   |-- package.json
|   |
|   |-- user-service/
|   |   |-- Dockerfile
|   |   |-- app.js
|   |   |-- package.json
|   |
|   |-- product-service/
|   |   |-- Dockerfile
|   |   |-- app.js
|   |   |-- package.json
|   |
|   |-- order-service/
|       |-- Dockerfile
|       |-- app.js
|       |-- package.json
|
|-- submission/
|   |-- Previous Docker Compose Assignment
|
|-- 2nd-Submission-For-Skill Test 2 : Container Orchestration/
|   |
|   |-- deployments/
|   |   |-- gateway-service.yaml
|   |   |-- order-service.yaml
|   |   |-- product-service.yaml
|   |   |-- user-service.yaml
|   |
|   |-- services/
|   |   |-- gateway-service.yaml
|   |   |-- order-service.yaml
|   |   |-- product-service.yaml
|   |   |-- user-service.yaml
|   |
|   |-- Screenshots/
|   |   |-- Assignment screenshots
|   |
|   |-- README.md
|
|-- docker-compose.yml
|-- LICENSE
|-- README.md
```

---

## 29. GitHub Submission

GitHub repository:

https://github.com/amyadjs-tech/Microservices-Task

### Step 1: Navigate to Repository Root

```bash
cd ~/Microservices-Task
```

### Step 2: Verify Current Directory

```bash
pwd
```

Output:

```text
/home/amya/Microservices-Task
```

### Step 3: Verify Git Remote

```bash
git remote -v
```

Output:

```text
origin https://github.com/amyadjs-tech/Microservices-Task.git (fetch)
origin https://github.com/amyadjs-tech/Microservices-Task.git (push)
```

### Step 4: Verify Submission Files

```bash
ls -R "2nd-Submission-For-Skill Test 2 : Container Orchestration"
```

### Step 5: Check Git Status

```bash
git status
```

The deployments and services directories were initially
displayed as untracked files.

### Step 6: Stage Only the Second Submission Folder

```bash
git add "2nd-Submission-For-Skill Test 2 : Container Orchestration/"
```

This ensures that only the Kubernetes assignment files are staged.

The previous Docker Compose submission remains unchanged.

### Step 7: Verify Staged Files

```bash
git status
```

```bash
git diff --cached --name-only
```

Eight Kubernetes YAML files were staged successfully.

### Step 8: Commit the Files

```bash
git commit -m "Added Kubernetes deployments and services for Skill Test 2"
```

Observed commit result:

```text
8 files changed, 212 insertions(+)
```

### Step 9: Pull the Latest Changes

```bash
git pull --rebase origin main
```

Observed output:

```text
Current branch main is up to date.
```

### Step 10: Push the Files

```bash
git push origin main
```

The initial push failed because of a GitHub authentication issue.

The committed files remain available in the local Git repository.

---

## 30. GitHub Authentication Troubleshooting

### Issue Encountered

```text
remote: Invalid username or token.
Password authentication is not supported for Git operations.

fatal: Authentication failed
```

### Possible Root Cause

- Expired Personal Access Token.
- Invalid Personal Access Token.
- Incorrect cached GitHub credentials.
- Insufficient repository permissions.

GitHub does not support account password authentication
for HTTPS Git operations.

### Resolution

Generate a fine-grained Personal Access Token.

Open:

https://github.com/settings/personal-access-tokens

Configure the token as follows:

| Configuration | Value |
|---------------|-------|
| Token Name | Microservices-Kubernetes |
| Expiration | 30 days |
| Resource Owner | amyadjs-tech |
| Repository Access | Only select repositories |
| Repository | Microservices-Task |
| Contents Permission | Read and write |
| Metadata Permission | Read-only |

Generate and securely copy the token.

Remove the old cached GitHub credentials.

```bash
printf "protocol=https\nhost=github.com\n\n" | git credential reject
```

Retry the Git push.

```bash
git -c credential.helper= push origin main
```

When prompted, enter the GitHub username.

```text
amyadjs-tech
```

Enter the Personal Access Token when prompted for the password.

Do not use the GitHub account password.

Do not expose the Personal Access Token in screenshots,
README files or Git commits.

### Verify Successful Push

```bash
git status
```

Expected output after successful authentication and push:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Verify the latest commit.

```bash
git log -1 --oneline
```

### Submission Link

https://github.com/amyadjs-tech/Microservices-Task/tree/main/2nd-Submission-For-Skill%20Test%202%20%3A%20Container%20Orchestration

---

The steps 29 and 30 are shown in below pictures

<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/d8f34239-f554-44e4-9ace-75f8c2e4d04b" />
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/b78bd94b-1722-4171-8ec3-d30a107e0ade" />
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/8cb40c3a-0e96-4fb2-9516-897ff6d26c1a" />

## 31. Screenshots

Store the assignment execution screenshots inside the
Screenshots directory.

Recommended screenshots:

1. Docker version verification.
2. KIND version verification.
3. kubectl version verification.
4. KIND cluster creation.
5. Kubernetes context verification.
6. Kubernetes node status.
7. Kubernetes system pods.
8. Namespace creation.
9. Microservices source code verification.
10. Dockerfile verification.
11. User Service Docker image build.
12. Product Service Docker image build.
13. Order Service Docker image build.
14. Gateway Service Docker image build.
15. Docker images verification.
16. Loading Docker images into KIND.
17. Container runtime image verification.
18. Deployment YAML files.
19. Service YAML files.
20. Kubernetes deployment creation.
21. Kubernetes pods status.
22. Kubernetes services verification.
23. Gateway port forwarding.
24. Gateway health check.
25. User Service API response.
26. Product Service API response.
27. Order creation API response.
28. Order retrieval API response.
29. Kubernetes scaling.
30. Kubernetes self-healing.
31. Git commit.
32. Successful GitHub push.
33. Final GitHub repository structure.

### Uploading README and Screenshots

After saving this README.md file and adding the screenshots,
execute the following commands.

```bash
cd ~/Microservices-Task
```

```bash
git add "2nd-Submission-For-Skill Test 2 : Container Orchestration/README.md"
```

```bash
git add "2nd-Submission-For-Skill Test 2 : Container Orchestration/Screenshots/"
```

```bash
git status
```

```bash
git commit -m "Added Kubernetes assignment documentation and screenshots"
```

```bash
git pull --rebase origin main
```

```bash
git push origin main
```

If credentials are not cached, use the Personal Access Token
authentication method described in Section 30.

---

## 32. Resource Cleanup

Perform cleanup only after completing the application testing,
capturing screenshots and submitting the assignment.

### Step 1: Stop Port Forwarding

Press CTRL+C in the port-forwarding terminal.

### Step 2: Verify Kubernetes Context

```bash
kubectl config current-context
```

Ensure the context is:

```text
kind-microservices-cluster
```

### Step 3: Delete Kubernetes Deployments

```bash
kubectl delete deployments --all -n microservices
```

### Step 4: Delete Kubernetes Services

```bash
kubectl delete services --all -n microservices
```

### Step 5: Delete Namespace

```bash
kubectl delete namespace microservices
```

### Step 6: Delete KIND Cluster

```bash
kind delete cluster --name microservices-cluster
```

### Step 7: Verify Cluster Deletion

```bash
kind get clusters
```

### Step 8: Remove Project Docker Images (Optional)

```bash
docker rmi user-service:1.0.0
```

```bash
docker rmi product-service:1.0.0
```

```bash
docker rmi order-service:1.0.0
```

```bash
docker rmi gateway-service:1.0.0
```

### Step 9: Verify Docker Resources

```bash
docker ps -a
```

```bash
docker images
```

Only remove resources associated with this assignment.

Other Docker images, containers and Kubernetes clusters
should not be deleted.

---

## 33. Project Conclusion

This project demonstrates the containerization and orchestration
of a Node.js microservices-based application using Docker
and Kubernetes.

The project setup includes:

- Local Kubernetes cluster creation using KIND.
- Kubernetes namespace configuration.
- Docker image creation for four microservices.
- Loading Docker images into the Kubernetes cluster.
- Creation of four Kubernetes Deployment YAML files.
- Creation of four Kubernetes Service YAML files.
- Git version control and local commit creation.

The documented validation procedures cover:

- Kubernetes resource verification.
- Internal microservice communication.
- Kubernetes DNS resolution.
- Application access using port forwarding.
- REST API testing.
- Readiness and liveness probes.
- Horizontal scaling.
- Kubernetes self-healing.
- Application troubleshooting.
- GitHub submission and resource cleanup.

The project provides practical knowledge of container
orchestration, microservices architecture and Kubernetes
application management.

---

## Author

**Amya Prakash Behera**

GitHub Profile:

https://github.com/amyadjs-tech

Project Repository:

https://github.com/amyadjs-tech/Microservices-Task

---

# End of Documentation
