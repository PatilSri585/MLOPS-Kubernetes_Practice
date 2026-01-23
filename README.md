# MLOps Kubernetes Practice

A hands-on learning project demonstrating Kubernetes deployment and orchestration concepts through a containerized Flask web application. This project serves as a practical guide for understanding Docker, Kubernetes manifests, and container orchestration in the context of MLOps.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Local Development Setup](#local-development-setup)
- [Docker](#docker)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Application Usage](#application-usage)
- [Key Concepts](#key-concepts)
- [Troubleshooting](#troubleshooting)
- [Learning Resources](#learning-resources)

## 🎯 Overview

This project demonstrates essential MLOps practices by containerizing a simple Flask web application and deploying it to a Kubernetes cluster. It covers:

- **Containerization**: Docker image creation with best practices (lightweight base image, environment variables, proper layering)
- **Orchestration**: Kubernetes Deployment and Service configuration
- **Scalability**: Multi-replica pod deployment with resource limits
- **Service Discovery**: Internal and external service exposure
- **Resource Management**: CPU and memory limits for container resource optimization

### What This App Does

The application is a simple Flask-based web service that:
- Accepts user input (name) through an HTML form
- Processes the input and displays a personalized greeting message
- Runs on port 5000 in the container and is exposed on port 8080 via Kubernetes Service
- Demonstrates basic form handling and template rendering

## 📁 Project Structure

```
MLOPS-Kubernetes_Practice/
├── app.py                 # Flask application entry point
├── requirements.txt       # Python package dependencies
├── dockerfile            # Docker image configuration
├── deployment.yaml       # Kubernetes Deployment and Service manifests
├── templates/
│   └── index.html        # HTML form and display template
├── static/
│   └── style.css         # CSS styling for the web interface
├── README.md             # This file
└── LICENSE               # Project license
```

### File Descriptions

| File | Purpose |
|------|---------|
| **app.py** | Main Flask application with route handlers and form processing |
| **requirements.txt** | Python dependencies (Flask 2.3.2) |
| **dockerfile** | Multi-stage Docker configuration with best practices |
| **deployment.yaml** | Kubernetes manifests for Deployment (2 replicas) and Service |
| **templates/index.html** | Frontend HTML form with Flask template variables |
| **static/style.css** | Responsive CSS styling with centered layout |

## 🛠️ Prerequisites

### For Local Development
- Python 3.9 or higher
- pip (Python package manager)
- Git

### For Docker
- Docker installed and running
- Basic understanding of Docker concepts

### For Kubernetes
- Docker (for building images)
- Kubernetes cluster access (local: Docker Desktop, Minikube, or Kind; cloud: EKS, GKE, AKS)
- `kubectl` command-line tool configured to access your cluster
- Basic understanding of Kubernetes concepts (Pods, Deployments, Services)

## 🚀 Local Development Setup

### 1. Clone or Navigate to the Project

```bash
cd MLOPS-Kubernetes_Practice
```

### 2. Create a Virtual Environment (Recommended)

```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python app.py
```

The application will start on `http://localhost:5000`

### 5. Test the Application

- Open your browser and navigate to `http://localhost:5000`
- Enter your name in the form and click "Submit"
- You should see: "Hello [YourName], Welcome to the Kubernetes test application!!!"

### 6. Deactivate Virtual Environment

```bash
deactivate
```

## 🐳 Docker

### Building the Docker Image

```bash
# Build the image with a tag
docker build -t kubernetes-test-app:latest .

# Or with a registry prefix (for pushing to Docker Hub or similar)
docker build -t your-registry/kubernetes-test-app:latest .
```

### Understanding the Dockerfile

The Dockerfile follows best practices:

```dockerfile
FROM python:3.9-slim              # Lightweight base image (~150MB)
ENV PYTHONDONTWRITEBYTECODE=1     # Prevent .pyc file creation
ENV PYTHONUNBUFFERED=1            # Real-time log output
WORKDIR /app                      # Set working directory
COPY requirements.txt /app/       # Copy dependencies first
COPY app.py /app/                 # Copy application code
COPY templates /app/templates     # Copy templates
COPY static /app/static           # Copy static files
RUN pip install --no-cache-dir -r requirements.txt  # Install packages efficiently
EXPOSE 5000                       # Document the listening port
CMD ["python", "app.py"]          # Run the application
```

### Running the Docker Container Locally

```bash
# Run the container
docker run -p 5000:5000 kubernetes-test-app:latest

# Run in detached mode
docker run -d -p 5000:5000 --name my-app kubernetes-test-app:latest

# View logs
docker logs my-app

# Stop the container
docker stop my-app
```

### Pushing to a Registry

```bash
# Login to Docker Hub (or your registry)
docker login

# Tag the image with your registry
docker tag kubernetes-test-app:latest your-username/kubernetes-test-app:latest

# Push the image
docker push your-username/kubernetes-test-app:latest
```

## ☸️ Kubernetes Deployment

### Understanding the Kubernetes Manifests

The `deployment.yaml` file contains two Kubernetes resources:

#### 1. Deployment

Manages pods and ensures the desired number of replicas are running:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubernetes-test-app
spec:
  replicas: 2                    # Run 2 pod replicas for redundancy
  selector:
    matchLabels:
      app: kubernetes-test-app   # Selector for matching pods
  template:
    metadata:
      labels:
        app: kubernetes-test-app # Pod labels
    spec:
      containers:
      - name: kubernetes-test-app
        image: kubernetes-test-app:latest
        imagePullPolicy: Never    # Use local image (change for registry)
        resources:
          limits:
            memory: "64Mi"        # Max 64MB memory
            cpu: "200m"           # Max 0.2 CPU cores
        ports:
        - containerPort: 5000     # Container port
```

**Key Features:**
- **2 Replicas**: Two pod instances for high availability
- **Resource Limits**: 64Mi memory and 200m CPU per pod
- **imagePullPolicy: Never**: Uses locally built image (useful for development)

#### 2. Service

Exposes the deployment for internal and external access:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: kubernetes-test-app
spec:
  selector:
    app: kubernetes-test-app     # Route traffic to pods with this label
  ports:
  - port: 8080                   # External port
    targetPort: 5000             # Container port
```

**Key Features:**
- **Port Mapping**: External port 8080 → Container port 5000
- **Service Discovery**: Enables pod-to-pod communication via DNS name
- **Type: ClusterIP** (default): Internal cluster access only

### Prerequisites for Kubernetes Deployment

1. **Build and prepare the Docker image:**
   ```bash
   docker build -t kubernetes-test-app:latest .
   ```

2. **Ensure cluster access:**
   ```bash
   kubectl cluster-info
   ```

### Deploying to Kubernetes

#### Step 1: Deploy the Application

```bash
kubectl apply -f deployment.yaml
```

This creates:
- A Deployment named `kubernetes-test-app` with 2 pod replicas
- A Service named `kubernetes-test-app` exposing port 8080

#### Step 2: Verify Deployment

```bash
# Check deployment status
kubectl get deployments

# Check pods
kubectl get pods

# Check services
kubectl get services

# Detailed deployment information
kubectl describe deployment kubernetes-test-app

# Detailed pod information
kubectl describe pods
```

#### Step 3: Access the Application

**Option A: Port Forward (Local Development)**

```bash
kubectl port-forward service/kubernetes-test-app 5000:8080
```

Then access: `http://localhost:5000`

**Option B: Using Service Endpoint**

```bash
# Get the service IP (if using LoadBalancer or NodePort)
kubectl get service kubernetes-test-app

# Access via the external IP/endpoint
```

**Option C: From Within Cluster**

```bash
# DNS name available within cluster
http://kubernetes-test-app:8080
```

### Managing the Deployment

```bash
# View deployment logs
kubectl logs -l app=kubernetes-test-app --tail=100 -f

# Scale the deployment
kubectl scale deployment kubernetes-test-app --replicas=3

# Restart deployment
kubectl rollout restart deployment/kubernetes-test-app

# View rollout history
kubectl rollout history deployment/kubernetes-test-app

# Delete deployment and service
kubectl delete -f deployment.yaml

# Delete specific resources
kubectl delete deployment kubernetes-test-app
kubectl delete service kubernetes-test-app
```

### Updating the Application

#### Method 1: Update Image and Reapply

```bash
# Build new image with new tag
docker build -t kubernetes-test-app:v2 .

# Update deployment.yaml with new image tag
# Then apply:
kubectl apply -f deployment.yaml
```

#### Method 2: Direct Image Update (Quick Testing)

```bash
# Update image directly (triggers rolling update)
kubectl set image deployment/kubernetes-test-app \
  kubernetes-test-app=kubernetes-test-app:v2
```

## 📱 Application Usage

### Form Submission

1. Access the application via your browser (localhost:5000 or service endpoint)
2. Enter your name in the text input field
3. Click the "Submit" button
4. The server processes the form (POST request) and returns a personalized greeting

### Sample Interaction

```
Input: John
Output: Hello John, Welcome to the Kubernetes test application!!!
```

## 🎓 Key Concepts

### Docker Best Practices (in this project)

- ✅ **Lightweight Base Image**: Python 3.9-slim reduces image size
- ✅ **Multi-line Dockerfile**: Proper instruction ordering for caching efficiency
- ✅ **No Cache for pip**: `--no-cache-dir` reduces image size
- ✅ **Environment Variables**: Properly configured Python behavior
- ✅ **EXPOSE Instruction**: Documents container port usage

### Kubernetes Concepts (in this project)

| Concept | Implementation |
|---------|-----------------|
| **Deployment** | Manages pod replicas and rolling updates |
| **Pods** | Smallest Kubernetes objects running container(s) |
| **Service** | Exposes pods and enables service discovery |
| **Labels & Selectors** | `app: kubernetes-test-app` groups related objects |
| **Resource Limits** | CPU and memory constraints per pod |
| **High Availability** | 2+ replicas ensure service continuity |
| **Rolling Updates** | Zero-downtime deployments via Deployment controller |

### MLOps Relevance

This project demonstrates:
- **Containerization** for reproducible ML model serving
- **Orchestration** for scaling ML inference services
- **Resource Management** for cost optimization in production
- **High Availability** for mission-critical ML applications
- **Service Discovery** for microservices architecture

## 🐛 Troubleshooting

### Docker Issues

| Problem | Solution |
|---------|----------|
| `docker build` fails | Ensure Docker daemon is running and Dockerfile is in the project root |
| Port already in use | Change the port: `docker run -p 5001:5000 kubernetes-test-app:latest` |
| Container exits immediately | Check logs: `docker logs <container-id>` |

### Kubernetes Issues

| Problem | Solution |
|---------|----------|
| Pods not running (`CrashLoopBackOff`) | Check logs: `kubectl logs <pod-name>` |
| Image pull errors | For local images, set `imagePullPolicy: Never` in deployment.yaml |
| Service not accessible | Verify service exists: `kubectl get svc` and check port mapping |
| Port-forward not working | Ensure service and pod are running: `kubectl get pods,svc` |
| Changes not applied | Force recreation: `kubectl rollout restart deployment/kubernetes-test-app` |

### Common Commands for Debugging

```bash
# Check pod status and recent events
kubectl describe pod <pod-name>

# View real-time logs
kubectl logs -f <pod-name>

# Execute command inside pod
kubectl exec -it <pod-name> -- /bin/bash

# Port-forward for direct access
kubectl port-forward pod/<pod-name> 5000:5000

# Get all resources in namespace
kubectl get all

# Get detailed resource information
kubectl get pods -o wide
```

## 📚 Learning Resources

### Docker Documentation
- [Docker Official Documentation](https://docs.docker.com/)
- [Best Practices for Writing Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Docker Networking](https://docs.docker.com/network/)

### Kubernetes Documentation
- [Kubernetes Official Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kubernetes API Reference](https://kubernetes.io/docs/reference/kubernetes-api/)

### MLOps Resources
- [MLOps.community](https://mlops.community/)
- [Full Stack Deep Learning - MLOps](https://fullstackdeeplearning.com/)
- [Made With ML - Deployment](https://madewithml.com/)

### Flask Documentation
- [Flask Official Documentation](https://flask.palletsprojects.com/)
- [Flask by Example](https://exploreflask.com/)

## 📝 Notes

- This is a **learning project** designed for educational purposes
- For production use, implement proper error handling, logging, and security measures
- Update `deployment.yaml` image path when using a registry (`your-registry/kubernetes-test-app:latest`)
- Consider using ConfigMaps and Secrets for configuration management in production
- Implement health checks (liveness and readiness probes) for production deployments

## 📄 License

This project is provided as-is for educational and learning purposes.

---

**Happy Learning! 🚀** Feel free to explore, experiment, and extend this project to deepen your understanding of Kubernetes and MLOps!
