# Intent Classification Model Deployment on AWS

## Overview

This project demonstrates how to deploy a Machine Learning inference application on AWS using a production-style architecture.

The application is built using **Flask**, served by **Gunicorn**, reverse proxied using **Nginx**, and deployed behind an **AWS Application Load Balancer (ALB)**. The deployment is highly available using an **Auto Scaling Group** and **Launch Templates**, allowing automatic recovery and scaling of EC2 instances.

The entire infrastructure is provisioned using the AWS CLI, making the deployment repeatable and automation-friendly.

---

# Objectives

- Deploy a Machine Learning inference API on AWS
- Use a production-ready web server stack
- Configure an Application Load Balancer
- Perform health checks on backend instances
- Automatically replace unhealthy instances
- Automatically bootstrap new EC2 instances using User Data
- Understand production deployment architecture used in MLOps environments

---

# Technologies Used

| Category | Technology |
|-----------|------------|
| Programming Language | Python |
| ML Framework | Scikit-Learn |
| API Framework | Flask |
| WSGI Server | Gunicorn |
| Reverse Proxy | Nginx |
| Cloud Platform | AWS |
| Compute | EC2 |
| Networking | VPC |
| Scaling | Auto Scaling Group |
| Load Balancing | Application Load Balancer |
| Version Control | Git |
| Source Repository | GitHub |
| Operating System | Ubuntu 20.04 |

---

# Architecture

```text
                                    Internet
                                        │
                                        │
                          ┌─────────────▼─────────────┐
                          │ Application Load Balancer │
                          └─────────────┬─────────────┘
                                        │
                           Health Checks │
                                        ▼
                           ┌────────────────────────┐
                           │      Target Group      │
                           └────────────┬───────────┘
                                        │
                          ┌─────────────┴─────────────┐
                          │      Auto Scaling Group    │
                          └─────────────┬─────────────┘
                                        │
                 ┌──────────────────────┴──────────────────────┐
                 │                                             │
        ┌──────────────────────┐                   ┌──────────────────────┐
        │      EC2 Instance    │                   │      EC2 Instance    │
        │──────────────────────│                   │──────────────────────│
        │ Ubuntu               │                   │ Ubuntu               │
        │ Flask                │                   │ Flask                │
        │ Gunicorn             │                   │ Gunicorn             │
        │ Nginx                │                   │ Nginx                │
        │ Intent ML Model      │                   │ Intent ML Model      │
        └─────────────┬────────┘                   └─────────────┬────────┘
                      │                                          │
                      └──────────────────┬───────────────────────┘
                                         │
                                   GitHub Repository
```

---

# Request Flow

```text
Client

   │
   ▼

Application Load Balancer

   │
   ▼

Nginx (Port 80)

   │
   ▼

Gunicorn (127.0.0.1:6000)

   │
   ▼

Flask API

   │
   ▼

Intent Classification Model

   │
   ▼

Prediction Response
```

---

# Health Check Flow

```text
Application Load Balancer

        │

    GET /health

        │

        ▼

      Nginx

        │

        ▼

      Flask

        │

    HTTP 200 OK
```

---

# Project Structure

```text
intent-classifier/
│
├── app.py
├── wsgi.py
├── requirements.txt
├── userdata.sh
├── README.md
│
├── model/
│   ├── train.py
│   ├── intent_model.py
│   ├── preprocessing.py
│   └── ...
│
└── artifacts/
```

---

# Deployment Overview

The deployment consists of the following phases.

```
Networking

    ↓

Security

    ↓

Launch Template

    ↓

Application Load Balancer

    ↓

Target Group

    ↓

Auto Scaling Group

    ↓

EC2 Bootstrapping

    ↓

Application Deployment

    ↓

Health Checks

    ↓

Application Testing
```

---

# Prerequisites

Before beginning the deployment ensure the following are available.

- AWS Account
- AWS CLI Installed
- IAM User with EC2 permissions
- Existing AWS Key Pair
- GitHub Repository
- Ubuntu AMI
- Python knowledge
- Basic Linux knowledge

---

# Environment Variables

```bash
export AWS_REGION=ap-south-1

export VPC_NAME=mlops-vpc

export SUBNET1_CIDR=10.10.1.0/24
export SUBNET2_CIDR=10.10.2.0/24

export INSTANCE_TYPE=t3.micro

export KEY_NAME=key-pair

export LAUNCH_TEMPLATE_NAME=mlops-template
```

---

# Step 1 - Create VPC

## Purpose

The VPC provides an isolated network where all AWS resources will reside.

## Command

```bash
aws ec2 create-vpc \
--cidr-block 10.10.0.0/16 \
--region $AWS_REGION
```

## Verify

```bash
aws ec2 describe-vpcs \
--region $AWS_REGION
```

---

# Step 2 - Create Internet Gateway

## Purpose

Allows resources inside the VPC to communicate with the Internet.

## Create

```bash
aws ec2 create-internet-gateway \
--region $AWS_REGION
```

## Attach

```bash
aws ec2 attach-internet-gateway \
--internet-gateway-id $IGW_ID \
--vpc-id $VPC_ID \
--region $AWS_REGION
```

---

# Step 3 - Create Public Subnets

## Purpose

Deploy EC2 instances across multiple Availability Zones for High Availability.

### Subnet 1

```bash
aws ec2 create-subnet \
--vpc-id $VPC_ID \
--cidr-block 10.10.1.0/24 \
--availability-zone ap-south-1a \
--region $AWS_REGION
```

### Subnet 2

```bash
aws ec2 create-subnet \
--vpc-id $VPC_ID \
--cidr-block 10.10.2.0/24 \
--availability-zone ap-south-1b \
--region $AWS_REGION
```

Enable automatic public IP assignment.

```bash
aws ec2 modify-subnet-attribute \
--subnet-id $SUBNET_ID1 \
--map-public-ip-on-launch
```

```bash
aws ec2 modify-subnet-attribute \
--subnet-id $SUBNET_ID2 \
--map-public-ip-on-launch
```

---

# Step 4 - Create Route Table

## Purpose

Routes Internet traffic through the Internet Gateway.

## Create Route Table

```bash
aws ec2 create-route-table \
--vpc-id $VPC_ID \
--region $AWS_REGION
```

## Create Internet Route

```bash
aws ec2 create-route \
--route-table-id $ROUTE_TABLE_ID \
--destination-cidr-block 0.0.0.0/0 \
--gateway-id $IGW_ID \
--region $AWS_REGION
```

## Associate Route Table

```bash
aws ec2 associate-route-table \
--route-table-id $ROUTE_TABLE_ID \
--subnet-id $SUBNET_ID1
```

```bash
aws ec2 associate-route-table \
--route-table-id $ROUTE_TABLE_ID \
--subnet-id $SUBNET_ID2
```

---

# Step 5 - Create Security Group

## Purpose

Controls inbound and outbound traffic to EC2 instances.

## Create

```bash
aws ec2 create-security-group \
--group-name mlops-sg \
--description "MLOps Security Group" \
--vpc-id $VPC_ID
```

## Allow SSH

```bash
aws ec2 authorize-security-group-ingress \
--group-id $SG_ID \
--protocol tcp \
--port 22 \
--cidr 0.0.0.0/0
```

## Allow HTTP

```bash
aws ec2 authorize-security-group-ingress \
--group-id $SG_ID \
--protocol tcp \
--port 80 \
--cidr 0.0.0.0/0
```

---

# Step 6 - Prepare User Data

The EC2 User Data script automatically configures every new EC2 instance.

The script performs the following tasks.

```
Update Packages

    ↓

Install Git

    ↓

Install Python

    ↓

Install Nginx

    ↓

Clone GitHub Repository

    ↓

Create Virtual Environment

    ↓

Install Dependencies

    ↓

Train ML Model

    ↓

Configure Gunicorn

    ↓

Configure Nginx

    ↓

Enable Services
```

The complete User Data script will be covered later in this document.

---

# Step 7 - Create Launch Template

## Purpose

The Launch Template acts as the blueprint used by the Auto Scaling Group to launch new EC2 instances.

It contains

- Ubuntu AMI
- Instance Type
- Key Pair
- Security Group
- User Data

## Create Launch Template

```bash
aws ec2 create-launch-template \
  --launch-template-name "$LAUNCH_TEMPLATE_NAME" \
  --version-description "v1" \
  --launch-template-data "{
      \"ImageId\":\"$AMI_ID\",
      \"InstanceType\":\"$INSTANCE_TYPE\",
      \"KeyName\":\"$KEY_NAME\",
      \"SecurityGroupIds\":[\"$SG_ID\"],
      \"UserData\":\"$USER_DATA\"
  }" \
  --region "$AWS_REGION"
```

## Verify

```bash
aws ec2 describe-launch-template-versions \
--launch-template-name $LAUNCH_TEMPLATE_NAME
```

---

At this point, the networking infrastructure is complete and we have created a reusable Launch Template capable of provisioning fully configured EC2 instances.

In the next section, we will build the production deployment by creating the Target Group, Application Load Balancer, Listener, Auto Scaling Group, and complete the end-to-end deployment and testing workflow.


# Step 8 - Create Target Group

## Purpose

A Target Group contains the backend EC2 instances that receive traffic from the Application Load Balancer.

It also continuously performs health checks to determine whether instances are healthy.

---

## Create Target Group

```bash
aws elbv2 create-target-group \
--name mlops-target-group \
--protocol HTTP \
--port 80 \
--target-type instance \
--vpc-id $VPC_ID \
--health-check-protocol HTTP \
--health-check-path /health \
--health-check-port traffic-port \
--matcher HttpCode=200 \
--region $AWS_REGION
```

---

## Verify

```bash
aws elbv2 describe-target-groups \
--region $AWS_REGION
```

---

# Step 9 - Create Application Load Balancer

## Purpose

The ALB distributes incoming traffic across all healthy EC2 instances.

```
  Internet
     │
     ▼
Application Load Balancer
     │
     ▼
Target Group
```

---

## Create ALB

```bash
aws elbv2 create-load-balancer \
--name model-deployment \
--type application \
--scheme internet-facing \
--subnets $SUBNET_ID1 $SUBNET_ID2 \
--security-groups $SG_ID \
--region $AWS_REGION
```

---

## Verify

```bash
aws elbv2 describe-load-balancers \
--region $AWS_REGION
```

---

# Step 10 - Create Listener

## Purpose

A Listener accepts incoming requests and forwards them to the Target Group.

```
HTTP Request

      │

      ▼

Application Load Balancer

      │

      ▼

Target Group
```

---

## Create Listener

```bash
aws elbv2 create-listener \
--load-balancer-arn $LOAD_BALANCER_ARN \
--protocol HTTP \
--port 80 \
--default-actions Type=forward,TargetGroupArn=$TARGET_GROUP_ARN \
--region $AWS_REGION
```

---

## Verify

```bash
aws elbv2 describe-listeners \
--load-balancer-arn $LOAD_BALANCER_ARN \
--region $AWS_REGION
```

---

# Step 11 - Create Auto Scaling Group

## Purpose

The Auto Scaling Group automatically

- launches EC2 instances
- replaces unhealthy instances
- launches replacement instances after failures
- scales based on demand

---

## Create Auto Scaling Group

```bash
aws autoscaling create-auto-scaling-group \
--auto-scaling-group-name mlops-autoscaling \
--launch-template LaunchTemplateName=mlops-template,Version=1 \
--min-size 1 \
--max-size 3 \
--desired-capacity 1 \
--vpc-zone-identifier "$SUBNET_ID1,$SUBNET_ID2" \
--target-group-arns $TARGET_GROUP_ARN \
--region $AWS_REGION
```

---

## Verify

```bash
aws autoscaling describe-auto-scaling-groups \
--auto-scaling-group-names mlops-autoscaling \
--region $AWS_REGION
```

---

# EC2 Bootstrapping

When the Auto Scaling Group launches a new instance, cloud-init automatically executes the User Data script.

The bootstrap process is completely automated.

```
    Launch Template

        │

        ▼

    EC2 Starts

        │

        ▼

    cloud-init

        │

        ▼

    User Data Executes

        │

        ▼

    Application Ready
```

---

# Complete User Data Workflow

```
apt update

    ↓

Install Git

    ↓

Install Python

    ↓

Install Nginx

    ↓

Clone Repository

    ↓

Create Virtual Environment

    ↓

Install Requirements

    ↓

Train ML Model

    ↓

Configure Gunicorn

    ↓

Configure Nginx

    ↓

Enable Services

    ↓

Application Ready
```

---

# Gunicorn Configuration

Gunicorn serves the Flask application.

```
  Flask

    ↓

 Gunicorn

    ↓

  Nginx

    ↓

Application Load Balancer
```

Example systemd service

```ini
[Unit]
Description=Gunicorn Intent API

[Service]
WorkingDirectory=/opt/intent-app
ExecStart=/opt/intent-app/.venv/bin/gunicorn --workers 3 --bind 127.0.0.1:6000 wsgi:app

[Install]
WantedBy=multi-user.target
```

---

# Nginx Configuration

One of the most important lessons learned during deployment was the correct Nginx routing configuration.

Final working configuration:

```nginx
server {
    listen 80;
    server_name _;

    location /health {
        proxy_pass http://127.0.0.1:6000/health;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /predict {
        proxy_pass http://127.0.0.1:6000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

---

# Request Flow

```
Client

POST /predict

        │

        ▼

Application Load Balancer

        │

        ▼

      Nginx

        │

        ▼

    Gunicorn

        │

        ▼

      Flask

        │

        ▼

Intent Classification Model

        │

        ▼

    Prediction
```

---

# Health Check Flow

```
ALB

GET /health

      │

      ▼

    Nginx

      │

      ▼

    Gunicorn

      │

      ▼

    Flask

      │

    HTTP 200 OK
```

---

# Testing

## Health Check

```bash
curl http://<ALB-DNS>/health
```

Expected output

```json
{
    "status":"ok"
}
```

---

## Prediction

```bash
curl -X POST http://<ALB-DNS>/predict \
-H "Content-Type: application/json" \
-d '{"text":"Hi"}'
```

Expected output

```json
{
    "intent":"greeting"
}
```

---

# Useful Verification Commands

## Describe VPC

```bash
aws ec2 describe-vpcs
```

---

## Describe Subnets

```bash
aws ec2 describe-subnets
```

---

## Describe Security Groups

```bash
aws ec2 describe-security-groups
```

---

## Describe Launch Template

```bash
aws ec2 describe-launch-template-versions \
--launch-template-name mlops-template
```

---

## Describe Auto Scaling Group

```bash
aws autoscaling describe-auto-scaling-groups
```

---

## Describe Target Health

```bash
aws elbv2 describe-target-health \
--target-group-arn $TARGET_GROUP_ARN
```

---

## Describe Load Balancer

```bash
aws elbv2 describe-load-balancers
```

---

## Describe Target Group

```bash
aws elbv2 describe-target-groups
```

---

# Updating the Launch Template

Whenever the User Data, instance type, or key pair changes, create a new Launch Template version.

```bash
aws ec2 create-launch-template-version \
--launch-template-name "$LAUNCH_TEMPLATE_NAME" \
--source-version '$Latest' \
--launch-template-data '{
    ...
}'
```

Update the Auto Scaling Group to use the latest version.

```bash
aws autoscaling update-auto-scaling-group \
--auto-scaling-group-name mlops-autoscaling \
--launch-template LaunchTemplateName=mlops-template,Version='$Latest'
```

Replace the running instance by starting an instance refresh or terminating the current instance so the ASG launches a replacement using the updated launch template.

---

# Troubleshooting

## 502 Bad Gateway

### Cause

- Gunicorn service not running
- Flask application crashed
- Nginx unable to reach Gunicorn

### Resolution

```bash
sudo systemctl status intent_gunicorn

sudo journalctl -u intent_gunicorn -n 100

sudo ss -tlnp | grep 6000
```

---

## 404 Not Found

### Cause

Incorrect URI rewriting caused by the Nginx `proxy_pass` configuration.

### Resolution

Use:

```nginx
location /predict {
    proxy_pass http://127.0.0.1:6000;
}
```

instead of forwarding every request directly to `/predict`.

---

## 405 Method Not Allowed

### Cause

The original Nginx configuration forwarded `GET /health` requests to the `/predict` endpoint, which only accepts `POST` requests.

### Resolution

Create a dedicated `/health` location that proxies to the Flask `/health` endpoint.

---

## Unhealthy Target

### Cause

The Application Load Balancer health checks failed.

### Verify

```bash
aws elbv2 describe-target-health \
--target-group-arn $TARGET_GROUP_ARN
```

Ensure:

- Nginx is running
- Gunicorn is running
- `/health` returns HTTP 200
- Security Groups allow HTTP traffic

---

## Launch Template User Data Not Updating

### Cause

Creating a new Launch Template version while only changing the instance type or key pair copies the existing User Data from the source version.

### Resolution

Regenerate the Base64-encoded User Data and include it explicitly when creating the new Launch Template version.

---

# Lessons Learned

During this project, several real-world deployment issues were encountered and resolved:

- Correctly configuring ALB health checks is critical for target availability.
- Nginx `proxy_pass` behavior changes depending on whether a URI is included.
- Launch Templates are immutable; updates require creating a new version.
- Updating an Auto Scaling Group affects only newly launched instances.
- EC2 User Data runs only on the first boot of an instance.
- Base64 encoding of User Data differs between macOS and Linux.
- Incremental verification at each deployment step greatly simplifies troubleshooting.

---

# Future Improvements

- Provision infrastructure using Terraform.
- Containerize the application with Docker.
- Push container images to Amazon ECR.
- Deploy on Amazon ECS or Amazon EKS.
- Enable HTTPS using AWS Certificate Manager (ACM).
- Configure a custom domain with Route 53.
- Integrate GitHub Actions for CI/CD.
- Monitor the application using Amazon CloudWatch.
- Implement AWS WAF for additional security.
- Integrate MLflow for model versioning and experiment tracking.
- Implement blue/green or canary deployments.

---

# Conclusion

This project demonstrates a production-style deployment of a Machine Learning inference service on AWS using core cloud-native services.

By combining EC2, Launch Templates, Auto Scaling Groups, an Application Load Balancer, Nginx, Gunicorn, and Flask, the application achieves:

- Automated provisioning
- High availability
- Health monitoring
- Automatic recovery
- Scalable deployment
- Repeatable infrastructure

The implementation also highlights common deployment challenges and their resolutions, providing practical experience with debugging production-style systems. This architecture forms a strong foundation for evolving toward containerized and fully automated MLOps platforms using Docker, Terraform, Kubernetes, and CI/CD pipelines.