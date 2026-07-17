# Intent Classifier Model Deployment on Kubernetes

This project demonstrates how to deploy a machine learning model on **Amazon Elastic Kubernetes Service (EKS)** using **Docker**, **Kubernetes**, **Traefik Ingress Controller**, **Flask**, and **Gunicorn**.

The application exposes a REST API that accepts text input and predicts the corresponding intent using a pre-trained machine learning model.

---

# Architecture

```text
                         Client
                            │
                            │ HTTP Request
                            ▼
                   Traefik Ingress Controller
                            │
                            ▼
                    Kubernetes Service
                            │
                            ▼
                   Kubernetes Deployment
                  (Multiple Application Pods)
                            │
                            ▼
                Flask + Gunicorn Application
                            │
                            ▼
                  Pre-trained Intent Model
```

---

# Project Workflow

The deployment process consists of the following steps:

1. Train the Intent Classification model.
2. Verify the application locally.
3. Build a Docker image.
4. Push the image to Docker Hub.
5. Create an Amazon EKS cluster.
6. Deploy Kubernetes resources.
7. Install Traefik Ingress Controller.
8. Expose the application using Ingress.
9. Test the prediction API.
10. Clean up AWS resources.

---

# Project Structure

```text
Intent-classifier-model/
│
├── app.py
├── Dockerfile
├── requirements.txt
├── README.md
│
├── model/
│   ├── train.py
│   ├── artifacts/
│   │     └── intent_model.pkl
│   └── ...
│
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
│
└── ...
```

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Application development |
| Flask | REST API |
| Gunicorn | Production WSGI Server |
| Docker | Containerization |
| Docker Hub | Image Registry |
| Kubernetes | Container Orchestration |
| Amazon EKS | Managed Kubernetes Cluster |
| Traefik | Ingress Controller |
| Helm | Kubernetes Package Manager |

---

# Prerequisites

Before starting, ensure the following tools are installed on your machine.

## AWS CLI

Verify installation

```bash
aws --version
```

Configure AWS credentials

```bash
aws configure
```

Provide:

```
AWS Access Key ID
AWS Secret Access Key
AWS Region
Output Format
```

---

## kubectl

Verify installation

```bash
kubectl version --client
```

---

## eksctl

Verify installation

```bash
eksctl version
```

---

## Helm

Verify installation

```bash
helm version
```

---

## Docker

Verify installation

```bash
docker --version
```

Verify Docker is running

```bash
docker ps
```

---

# Run the Application Locally

Before deploying to Kubernetes, verify that the application works correctly on your local machine.

---

## Clone the Repository

```bash
git clone https://github.com/iam-veeramalla/Intent-classifier-model.git

cd Intent-classifier-model
```

---

## Create a Python Virtual Environment

Linux/macOS

```bash
python3 -m venv .venv
```

Activate

```bash
source .venv/bin/activate
```

Windows

```powershell
python -m venv .venv

.venv\Scripts\activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

Verify installation

```bash
pip list
```

---

## Train the Machine Learning Model

Run

```bash
python model/train.py
```

After successful execution, a trained model artifact will be created.

Expected directory

```text
model/

└── artifacts/
      └── intent_model.pkl
```

---

## Start the Flask Application

Run

```bash
python app.py
```

The application should start successfully.

Example

```text
* Running on http://127.0.0.1:6000
```

---

## Test the Prediction API

Open another terminal.

Execute

```bash
curl -X POST http://127.0.0.1:6000/predict \
-H "Content-Type: application/json" \
-d '{
"text":"I want to cancel my subscription"
}'
```

Expected response

```json
{
    "intent": "complaint",
    "probabilities": {
        "complaint": 0.85,
        "question": 0.05,
        "greeting": 0.03,
        "goodbye": 0.02,
        "order": 0.05
    }
}
```

If you receive a valid prediction, the application is ready to be containerized.

---

# Build and Push the Docker Image

The Kubernetes cluster will pull the application image from a container registry. In this project, Docker Hub is used.

---

## Login to Docker Hub

```bash
docker login
```

Enter your Docker Hub username and password.

Verify login

```bash
docker info
```

---

## Build the Docker Image

Replace `<dockerhub-username>` with your Docker Hub username.

```bash
docker build \
-t <dockerhub-username>/intent-classifier:latest .
```

---

## Verify the Image

```bash
docker images
```

Expected output

```text
REPOSITORY                                 TAG
<dockerhub-username>/intent-classifier     latest
```

---

## Tag the Docker Image

Create a versioned image.

```bash
docker tag \
<dockerhub-username>/intent-classifier:latest \
<dockerhub-username>/intent-classifier:v1
```

Verify

```bash
docker images
```

---

## Push the Latest Image

```bash
docker push <dockerhub-username>/intent-classifier:latest
```

---

## Push the Versioned Image

```bash
docker push <dockerhub-username>/intent-classifier:v1
```

---

## Verify the Image

Pull the image from Docker Hub.

```bash
docker pull <dockerhub-username>/intent-classifier:latest
```

If the image downloads successfully, it is ready to be deployed to Kubernetes.

---

At this point, the application has been:

- Trained
- Tested locally
- Containerized
- Uploaded to Docker Hub

The next step is to provision an Amazon EKS cluster and deploy the application.

# Deploy the Application to Amazon EKS

Now that the Docker image has been pushed to Docker Hub, the next step is to create an Amazon EKS cluster and deploy the application.

---

# Create an Amazon EKS Cluster

This guide uses **eksctl**, which automatically provisions all the required AWS infrastructure, including:

- Amazon EKS Control Plane
- Managed Worker Nodes
- VPC
- Public Subnets
- Security Groups
- IAM Roles
- CloudFormation Stacks

---

## Create the Cluster

```bash
eksctl create cluster \
  --name intent-classifier-cluster \
  --region us-east-1 \
  --version 1.32 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 3 \
  --managed
```

> **Note:** Cluster creation typically takes **15–20 minutes**.

---

## Verify the Cluster

List all EKS clusters.

```bash
eksctl get cluster
```

Expected output

```text
NAME                        REGION
intent-classifier-cluster   us-east-1
```

---

## Update kubeconfig

Configure kubectl to communicate with your EKS cluster.

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name intent-classifier-cluster
```

Expected output

```text
Added new context arn:aws:eks:...
```

---

## Verify kubectl Connectivity

List nodes.

```bash
kubectl get nodes
```

Expected output

```text
NAME                                         STATUS   ROLES    AGE
ip-192-168-xx-xx.ec2.internal                Ready    <none>   2m
ip-192-168-yy-yy.ec2.internal                Ready    <none>   2m
```

---

Verify Kubernetes system pods.

```bash
kubectl get pods -n kube-system
```

All pods should be in the **Running** state.

---

# Deploy the Application

Ensure the Kubernetes manifests reference the Docker image you pushed earlier.

Example Deployment image:

```yaml
image: <dockerhub-username>/intent-classifier:latest
```

---

## Deploy the Kubernetes Resources

Navigate to the Kubernetes manifests directory.

```bash
cd kubernetes
```

Deploy the application.

```bash
kubectl apply -f deployment.yaml
```

Deploy the service.

```bash
kubectl apply -f service.yaml
```

Deploy the ingress.

```bash
kubectl apply -f ingress.yaml
```

Alternatively, if all manifests are stored in the same directory:

```bash
kubectl apply -f .
```

---

# Verify the Deployment

---

## Verify Deployment

```bash
kubectl get deployments
```

Expected output

```text
NAME                  READY   UP-TO-DATE   AVAILABLE
intent-classifier     2/2     2            2
```

---

## Verify ReplicaSets

```bash
kubectl get rs
```

---

## Verify Pods

```bash
kubectl get pods
```

Expected output

```text
NAME                                     READY
intent-classifier-xxxxx                  1/1
intent-classifier-yyyyy                  1/1
```

---

## Describe a Pod

```bash
kubectl describe pod <pod-name>
```

Useful for troubleshooting image pull issues, CrashLoopBackOff errors, or scheduling failures.

---

## View Pod Logs

```bash
kubectl logs <pod-name>
```

Follow logs continuously.

```bash
kubectl logs -f <pod-name>
```

---

## Verify the Service

```bash
kubectl get svc
```

Expected output

```text
NAME                  TYPE         CLUSTER-IP
intent-classifier     ClusterIP    10.xx.xx.xx
```

---

## Verify the Ingress

```bash
kubectl get ingress
```

Initially, the ADDRESS field may be empty because no Ingress Controller is installed yet.

---

# Install Traefik Ingress Controller

Traefik routes external traffic to Kubernetes Services.

---

## Add the Helm Repository

```bash
helm repo add traefik https://helm.traefik.io/traefik
```

Update Helm repositories.

```bash
helm repo update
```

---

## Install Traefik

```bash
helm install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace
```

---

## Verify Installation

Check the namespace.

```bash
kubectl get ns
```

Verify pods.

```bash
kubectl get pods -n traefik
```

Expected output

```text
NAME                                 READY
traefik-xxxxxxxxxxxxx                1/1
```

---

Verify the service.

```bash
kubectl get svc -n traefik
```

Expected output

```text
NAME        TYPE           EXTERNAL-IP
traefik     LoadBalancer   a1b2c3d4.us-east-1.elb.amazonaws.com
```

---

# Verify the Application Ingress

Once Traefik has been installed, Kubernetes automatically provisions an AWS Load Balancer.

Verify the ingress.

```bash
kubectl get ingress
```

Expected output

```text
NAME                   CLASS
intent-classifier      traefik
```

Describe the ingress.

```bash
kubectl describe ingress intent-classifier
```

---

# Access the Application

Retrieve the Traefik LoadBalancer endpoint.

```bash
kubectl get svc -n traefik
```

Example

```text
a1b2c3d4.us-east-1.elb.amazonaws.com
```

The application will now be accessible through the Traefik Load Balancer.

---

# Test the Prediction Endpoint

Replace the hostname below with your Traefik LoadBalancer DNS name.

```bash
curl -X POST \
http://<LOAD_BALANCER_DNS>/predict \
-H "Content-Type: application/json" \
-d '{
"text":"I want to cancel my subscription"
}'
```

Expected response

```json
{
    "intent": "complaint",
    "probabilities": {
        "complaint": 0.85,
        "question": 0.05,
        "greeting": 0.03,
        "goodbye": 0.02,
        "order": 0.05
    }
}
```

If you receive a prediction response, the application has been successfully deployed to Amazon EKS.

---

# Verify Everything

Run the following commands to ensure all Kubernetes resources are healthy.

```bash
kubectl get nodes
```

```bash
kubectl get deployments
```

```bash
kubectl get pods
```

```bash
kubectl get svc
```

```bash
kubectl get ingress
```

```bash
kubectl get all
```

All resources should be in the **Running** or **Ready** state before proceeding.


# Cleanup AWS Resources

To avoid unnecessary AWS charges, delete all resources created during this deployment once you have finished testing.

---

## Delete the Application

Delete all Kubernetes resources.

```bash
kubectl delete -f kubernetes/
```

Or delete them individually.

```bash
kubectl delete -f deployment.yaml
kubectl delete -f service.yaml
kubectl delete -f ingress.yaml
```

Verify that everything has been removed.

```bash
kubectl get all
```

---

## Uninstall Traefik

```bash
helm uninstall traefik -n traefik
```

Delete the namespace.

```bash
kubectl delete namespace traefik
```

Verify.

```bash
kubectl get pods -A
```

---

## Delete the Amazon EKS Cluster

Deleting the cluster removes:

- EKS Control Plane
- Managed Node Groups
- EC2 Instances
- Security Groups
- CloudFormation Stacks
- VPC (created by eksctl)

Run:

```bash
eksctl delete cluster \
  --name intent-classifier-cluster \
  --region us-east-1
```

Cluster deletion may take 10–20 minutes.

Verify.

```bash
eksctl get cluster
```

No clusters should be listed.

---

# Useful Kubernetes Commands

## Cluster Information

View cluster information.

```bash
kubectl cluster-info
```

View all nodes.

```bash
kubectl get nodes
```

Describe a node.

```bash
kubectl describe node <node-name>
```

---

## Deployments

List deployments.

```bash
kubectl get deployments
```

Describe a deployment.

```bash
kubectl describe deployment intent-classifier
```

Scale replicas.

```bash
kubectl scale deployment intent-classifier \
--replicas=3
```

Restart deployment.

```bash
kubectl rollout restart deployment intent-classifier
```

View rollout status.

```bash
kubectl rollout status deployment intent-classifier
```

Rollback deployment.

```bash
kubectl rollout undo deployment intent-classifier
```

---

## Pods

List pods.

```bash
kubectl get pods
```

Watch pods.

```bash
kubectl get pods -w
```

Describe pod.

```bash
kubectl describe pod <pod-name>
```

Delete pod.

```bash
kubectl delete pod <pod-name>
```

View logs.

```bash
kubectl logs <pod-name>
```

Stream logs.

```bash
kubectl logs -f <pod-name>
```

Execute shell inside container.

```bash
kubectl exec -it <pod-name> -- /bin/bash
```

If bash is unavailable.

```bash
kubectl exec -it <pod-name> -- /bin/sh
```

---

## Services

List services.

```bash
kubectl get svc
```

Describe service.

```bash
kubectl describe svc intent-classifier
```

---

## Ingress

List ingress resources.

```bash
kubectl get ingress
```

Describe ingress.

```bash
kubectl describe ingress intent-classifier
```

---

## Namespaces

List namespaces.

```bash
kubectl get namespaces
```

Switch namespace.

```bash
kubectl config set-context --current --namespace=default
```

---

# Troubleshooting

## Pods are stuck in Pending

Possible reasons:

- Worker nodes are not ready.
- Insufficient CPU or memory.
- Incorrect node selector.
- Cluster Autoscaler has not provisioned a node.

Useful commands.

```bash
kubectl get nodes
```

```bash
kubectl describe pod <pod-name>
```

---

## ImagePullBackOff

Possible reasons:

- Incorrect Docker image name.
- Incorrect image tag.
- Private Docker repository.
- Image does not exist.

Verify image.

```bash
docker pull <dockerhub-username>/intent-classifier:latest
```

Check pod events.

```bash
kubectl describe pod <pod-name>
```

---

## CrashLoopBackOff

Possible reasons.

- Application startup failure.
- Missing model file.
- Python exception.
- Missing environment variables.

View logs.

```bash
kubectl logs <pod-name>
```

Follow logs.

```bash
kubectl logs -f <pod-name>
```

---

## Service Cannot Reach Pods

Verify service.

```bash
kubectl get svc
```

Verify endpoints.

```bash
kubectl get endpoints
```

Describe service.

```bash
kubectl describe svc intent-classifier
```

Ensure labels in the Deployment match the Service selector.

---

## Ingress Not Accessible

Verify Traefik.

```bash
kubectl get pods -n traefik
```

Verify LoadBalancer.

```bash
kubectl get svc -n traefik
```

Verify ingress.

```bash
kubectl get ingress
```

Describe ingress.

```bash
kubectl describe ingress intent-classifier
```

---

## Verify Complete Deployment

Run the following commands.

```bash
kubectl get nodes
kubectl get deployments
kubectl get replicasets
kubectl get pods
kubectl get svc
kubectl get ingress
kubectl get all
```

Everything should be in the **Running** or **Ready** state.

---

# Learning Outcomes

By completing this project, you will gain hands-on experience with:

- Training a Machine Learning model
- Building a Flask inference API
- Using Gunicorn for production serving
- Containerizing applications with Docker
- Publishing Docker images to Docker Hub
- Creating an Amazon EKS cluster
- Deploying applications using Kubernetes
- Managing Deployments and Services
- Installing applications using Helm
- Configuring Traefik Ingress Controller
- Exposing applications using Kubernetes Ingress
- Verifying and troubleshooting Kubernetes workloads

---

# Future Improvements

This project demonstrates the fundamentals of deploying a machine learning application on Kubernetes. The following enhancements can make it more production-ready:

- Use Amazon ECR instead of Docker Hub.
- Deploy using Helm charts instead of raw YAML manifests.
- Configure Horizontal Pod Autoscaler (HPA).
- Add CPU and memory resource requests and limits.
- Implement Liveness, Readiness, and Startup probes.
- Integrate Prometheus and Grafana for monitoring.
- Store models in Amazon S3 or MLflow instead of bundling them in the image.
- Automate deployments using GitHub Actions.
- Adopt GitOps using Argo CD or FluxCD.
- Secure sensitive configuration using Kubernetes Secrets.

---

# Repository

```text
Intent-classifier-model/
│
├── app.py
├── Dockerfile
├── requirements.txt
├── README.md
│
├── model/
│   ├── train.py
│   ├── artifacts/
│   │   └── intent_model.pkl
│   └── ...
│
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── ...
│
└── ...
```

---

# Summary

In this project, you successfully:

- Trained an Intent Classification model.
- Built a Flask-based inference API.
- Containerized the application using Docker.
- Published the Docker image to Docker Hub.
- Created an Amazon EKS cluster using `eksctl`.
- Deployed the application to Kubernetes.
- Exposed the application using Traefik Ingress Controller.
- Verified the deployment by sending prediction requests.
- Cleaned up AWS resources to avoid unnecessary charges.

This project provides a solid foundation for understanding how machine learning models can be deployed and served using Kubernetes on AWS.

---

## References

- Kubernetes Documentation: https://kubernetes.io/docs/
- Amazon EKS Documentation: https://docs.aws.amazon.com/eks/
- Helm Documentation: https://helm.sh/docs/
- Traefik Documentation: https://doc.traefik.io/traefik/
- Docker Documentation: https://docs.docker.com/

---

**Happy Learning!**