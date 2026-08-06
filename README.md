# React Vite CI/CD on AWS EKS

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-Pipeline-D24939?logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-ECR%20%7C%20EKS-FF9900?logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Deployment-326CE5?logo=kubernetes&logoColor=white)

A complete CI/CD implementation that builds a React Vite frontend, packages it as an Nginx Docker image, pushes uniquely tagged images to Amazon ECR, and deploys them to Amazon EKS through a Jenkins declarative pipeline.

This repository contains the working application, infrastructure-facing configuration files, Kubernetes manifests, implementation evidence, architecture diagram, and the final project report.

## Architecture

![Jenkins CI/CD Architecture](docs/architecture/architecture-diagram.png)

### Deployment flow

```text
Developer
   |
   | git push
   v
GitHub Repository
   |
   | webhook
   v
Jenkins on Amazon EC2
   |
   | npm ci -> npm run build -> docker build
   v
Amazon ECR
   |
   | image pull + kubectl update
   v
Amazon EKS
   |
   | Kubernetes LoadBalancer Service
   v
React Application in Browser
```

## Implemented components

| Area | Implementation |
|---|---|
| Frontend | React 19 application created with Vite |
| Web server | Nginx serving the production Vite build |
| CI/CD | Jenkins declarative pipeline stored in `Jenkinsfile` |
| Source integration | GitHub repository with push webhook |
| Containerization | Multi-stage Docker build |
| Registry | Amazon ECR repository `react-vite-app` |
| Kubernetes | Namespace, Deployment and LoadBalancer Service |
| Cluster | Amazon EKS cluster `react-eks-cluster` in `ap-south-2` |
| Deployment strategy | Two replicas with rolling updates |
| Image versioning | Jenkins build number and `latest` tags |
| Verification | Rollout checks, pod status, service status and browser validation |

## Pipeline stages

The Jenkins pipeline performs the following operations:

1. Checkout source code.
2. Display build information.
3. Verify required tools and AWS identity.
4. Verify the ECR repository.
5. Install Node.js dependencies.
6. Build the React application.
7. Build and verify the Docker image.
8. Authenticate with Amazon ECR.
9. Tag and push the image using the Jenkins build number.
10. Configure access to Amazon EKS.
11. Apply the namespace, Deployment and Service manifests.
12. Update the Deployment image.
13. Wait for the Kubernetes rollout.
14. Verify Deployments, Pods, Services and the active image.
15. Display the Load Balancer application URL.
16. Clean the Jenkins workspace and local Docker images.

## Repository structure

```text
react-vite-jenkins-eks/
├── docs/
│   ├── architecture/
│   │   └── architecture-diagram.png
│   ├── report/
│   │   ├── Jenkins-CICD-Project-Report.docx
│   │   └── Jenkins-CICD-Project-Report.pdf
│   └── screenshots/
│       ├── 01-aws-iam/
│       ├── 02-ec2-jenkins/
│       ├── 03-ecr/
│       ├── 04-eks/
│       ├── 05-jenkins-config/
│       ├── 06-pipeline/
│       ├── 07-kubernetes/
│       ├── 08-webhook/
│       └── 09-application/
├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── public/
├── src/
├── .dockerignore
├── .gitignore
├── Dockerfile
├── Jenkinsfile
├── nginx.conf
├── package.json
└── README.md
```

## Application setup

```bash
npm install
npm run dev
```

The Vite development server is normally available at:

```text
http://localhost:5173
```

## Production build

```bash
npm run build
npm run preview
```

## Local Docker validation

```bash
docker build -t react-vite-app:local .
docker run -d --name react-vite-container -p 8080:80 react-vite-app:local
```

Open:

```text
http://localhost:8080
```

Stop and remove the container:

```bash
docker stop react-vite-container
docker rm react-vite-container
```

## Kubernetes resources

The manifests are stored in `k8s/`:

- `namespace.yaml` creates the `react-app` namespace.
- `deployment.yaml` creates two React application replicas and uses rolling updates.
- `service.yaml` exposes the application through an AWS Load Balancer.

Manual verification commands:

```bash
kubectl get nodes -o wide
kubectl get namespaces
kubectl get deployments -n react-app
kubectl get pods -n react-app -o wide
kubectl get services -n react-app
kubectl rollout status deployment/react-vite-deployment -n react-app
```

## Continuous deployment demonstration

The repository evidence shows two deployed application states:

| Version | Screenshot |
|---|---|
| Initial EKS deployment | [Application Version 1](docs/screenshots/09-application/01-eks-application-version-1.png) |
| Deployment after GitHub push | [Application Version 2](docs/screenshots/09-application/02-eks-application-version-2.png) |

The second version was triggered through the configured GitHub webhook and completed successfully through Jenkins.

## Selected implementation screenshots

### AWS and Jenkins server

- [IAM role permissions](docs/screenshots/01-aws-iam/01-jenkins-iam-role-permissions.png)
- [Jenkins EC2 instance](docs/screenshots/02-ec2-jenkins/01-jenkins-ec2-instance.png)
- [Jenkins dashboard](docs/screenshots/02-ec2-jenkins/06-jenkins-dashboard.png)

### ECR and EKS

- [ECR repository](docs/screenshots/03-ecr/01-ecr-repository.png)
- [ECR image tags](docs/screenshots/03-ecr/02-ecr-images.png)
- [EKS cluster](docs/screenshots/04-eks/01-eks-cluster-overview.png)
- [EKS worker nodes ready](docs/screenshots/04-eks/03-kubectl-nodes-ready.png)

### Jenkins and Kubernetes

- [Successful pipeline stage view](docs/screenshots/06-pipeline/03-pipeline-stage-view-success.png)
- [GitHub-triggered Jenkins build](docs/screenshots/06-pipeline/05-github-triggered-build.png)
- [Kubernetes Pods](docs/screenshots/07-kubernetes/03-kubernetes-pods.png)
- [Kubernetes rollout](docs/screenshots/07-kubernetes/04-rollout-success.png)
- [GitHub webhook delivery](docs/screenshots/08-webhook/02-webhook-delivery-success.png)

The full screenshot set is organized under [`docs/screenshots`](docs/screenshots).

## Project report

- [Project report - PDF](docs/report/Jenkins-CICD-Project-Report.pdf)
- [Project report - DOCX](docs/report/Jenkins-CICD-Project-Report.docx)

## Security notes

- AWS secret access keys, GitHub tokens, private keys and credential CSV files are excluded from the repository.
- Jenkins credentials are stored through the Jenkins Credentials system rather than committed to source control.
- The `.gitignore` excludes environment files, private key formats and credential exports.
- Production environments should use least-privilege IAM policies, HTTPS for Jenkins and restricted security-group sources.

## Author

**Dibya Shankar**

Project completed as a practical implementation of a Jenkins-based CI/CD workflow for deploying a React application to Amazon EKS.
