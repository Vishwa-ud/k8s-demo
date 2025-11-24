# Kubernetes Demo Application

A simple Node.js Express application demonstrating Kubernetes deployment with horizontal scaling capabilities.

## Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/) and npm
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/) (Windows)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [Chocolatey](https://chocolatey.org/) (for Windows package management)

## Initial Setup

### 1. Initialize Node.js Project
```bash
npm init -y
npm i express
```

### 2. Install kubectl (Kubernetes CLI)
```bash
# Verify installation
kubectl version --client
```
📖 [kubectl Installation Guide](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)

### 3. Install Minikube
```bash
# Run in elevated PowerShell/CMD (Run as Administrator)
choco install minikube -y

# Verify installation
minikube version
```
📖 [Minikube Installation Guide](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download#Ingress)

## Local Development

### Run with Docker Compose
```bash
docker compose up --build
```

## Docker Hub Deployment

### 1. Build and Tag Image
```bash
# Tag the local image for Docker Hub
docker tag k8s-demo-api:latest vishwa0111/k8s-demo-api:latest
```

### 2. Login to Docker Hub
```bash
docker login
# Enter your Docker Hub username and password
# For 2FA users: use an access token instead of password
```

### 3. Push to Docker Hub
```bash
docker push vishwa0111/k8s-demo-api:latest
```

> **Note:** Ensure the repository exists on Docker Hub before pushing. Create it at [hub.docker.com](https://hub.docker.com) if needed.

## Kubernetes Deployment

### Understanding Kubernetes Configuration
Kubernetes uses two main configuration files for deployment:

- **`deployment.yaml`**: Defines the number of replicas (copies) of your app, which Docker image to use, and which port to expose
- **`service.yaml`**: Exposes your deployment to network traffic

### Start Minikube Cluster

> **What is Minikube?** Minikube is a tool that sets up a local Kubernetes cluster on your laptop. Without `minikube start`, there is no cluster running.

```bash
# Start local Kubernetes cluster
minikube start

# Verify cluster is running
kubectl cluster-info

# Check nodes
kubectl get nodes
```

### Deploy to Kubernetes
```bash
# Apply to k8s folder
kubectl apply -f k8s/ 

# Apply individually deployment configuration
kubectl apply -f k8s/deployment.yaml

# Apply individually service configuration
kubectl apply -f k8s/service.yaml

# Check pods
kubectl get pods -w

# Verify deployments
kubectl get deployments

# Verify services
kubectl get services
```

### Access the Application
```bash
# Get the service URL
minikube service k8s-demo-api-service
```

> **What happens when you refresh?**
> 
> You'll notice the pod ID changes between requests:
> - First request: `"pod": "k8s-demo-api-5bccb44c4d-6bh2b"`
> - After refresh: `"pod": "k8s-demo-api-5bccb44c4d-pj2rc"`
>
> This demonstrates Kubernetes **load balancing** in action! Your requests are distributed across multiple pod replicas. This allows Kubernetes to:
> - Scale applications up or down automatically
> - Maintain high availability - if one pod fails, traffic routes to healthy pods
> - Distribute workload evenly across the cluster

## Automated Deployment

Manually repeating all deployment steps is tedious. Instead, use the automated deployment script:

### Quick Deploy Script
```bash
# Stop and clean existing resources
minikube stop
docker compose down
# delete existing images

# Start fresh cluster
minikube start

# Build, push, and deploy (requires Git Bash on Windows)
npm run deploy

# Access the application
minikube service k8s-demo-api-service
```

### Deployment Steps (What the script does)
1. Build Docker image locally
2. Tag and push image to Docker Hub
3. Apply Kubernetes configurations
4. Verify pods are running
5. Expose service via Minikube

> **💡 Tip:** For manual deployment steps, see the [Kubernetes Deployment](#kubernetes-deployment) section above.


### Scale Your Application
> **💡 Tip:** if need to scale app go to deployment and change the number of replicas you can scale the app.
```bash
# Scale to 5 replicas
kubectl scale deployment <deployment-name> --replicas=5

# Verify scaling
kubectl get pods
```

## Project Structure
```
k8s-demo/
├── k8s/
│   ├── deployment.yaml    # Kubernetes deployment configuration
│   └── service.yaml        # Kubernetes service configuration
├── docker-compose.yaml     # Docker Compose configuration
├── Dockerfile              # Docker image definition
├── index.js                # Express application
├── package.json            # Node.js dependencies
└── README.md               # This file
```

## Useful Commands

### Docker
```bash
# List images
docker images

# List containers
docker ps -a

# Remove image
docker rmi <image-id>
```

### Kubernetes
```bash
# Get all resources
kubectl get all

# Describe a pod
kubectl describe pod <pod-name>

# View logs
kubectl logs <pod-name>

# Delete deployment
kubectl delete deployment <deployment-name>

# Delete service
kubectl delete service <service-name>

# Stop minikube
minikube stop

# Delete cluster
minikube delete
```

## Troubleshooting

### Docker Push Access Denied
- Ensure you're logged in: `docker login`
- Verify repository exists on Docker Hub
- Check repository name matches your username

### Minikube Won't Start
- Ensure virtualization is enabled in BIOS
- Try: `minikube delete` then `minikube start`
- Check Docker Desktop is running

### Kubectl Connection Issues
- Verify minikube is running: `minikube status`
- Check cluster info: `kubectl cluster-info`

## Resources
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [Docker Documentation](https://docs.docker.com/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

