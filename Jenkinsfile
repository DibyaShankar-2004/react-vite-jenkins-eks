pipeline {
    agent any

    tools {
        nodejs 'NodeJS-22'
    }

    environment {
        AWS_REGION = 'ap-south-2'
        AWS_ACCOUNT_ID = '640053196871'

        EKS_CLUSTER_NAME = 'react-eks-cluster'
        ECR_REPOSITORY = 'react-vite-app'

        KUBECONFIG = '/var/lib/jenkins/.kube/config'

        K8S_NAMESPACE = 'react-app'
        K8S_DEPLOYMENT = 'react-vite-deployment'
        K8S_CONTAINER = 'react-vite-container'
        K8S_SERVICE = 'react-vite-service'

        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        IMAGE_TAG = "${BUILD_NUMBER}"
        IMAGE_URI = "${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}"
        LATEST_IMAGE_URI = "${ECR_REGISTRY}/${ECR_REPOSITORY}:latest"
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 40, unit: 'MINUTES')
    }

    stages {
        stage('Checkout Source Code') {
            steps {
                checkout scm
            }
        }

        stage('Display Build Information') {
            steps {
                echo "Build Number: ${BUILD_NUMBER}"
                echo "AWS Account ID: ${AWS_ACCOUNT_ID}"
                echo "AWS Region: ${AWS_REGION}"
                echo "EKS Cluster: ${EKS_CLUSTER_NAME}"
                echo "ECR Repository: ${ECR_REPOSITORY}"
                echo "Image Tag: ${IMAGE_TAG}"
                echo "Image URI: ${IMAGE_URI}"

                sh '''
                    echo "Current Git branch:"
                    git branch --show-current || true

                    echo "Latest Git commit:"
                    git log -1 --oneline
                '''
            }
        }

        stage('Verify Required Tools') {
            steps {
                sh '''
                    echo "Checking installed tools..."

                    node --version
                    npm --version
                    git --version
                    docker --version
                    aws --version
                    kubectl version --client
                '''
            }
        }

        stage('Verify AWS Identity') {
            steps {
                sh '''
                    echo "AWS identity used by Jenkins:"
                    aws sts get-caller-identity
                '''
            }
        }

        stage('Verify ECR Repository') {
            steps {
                sh '''
                    echo "Checking Amazon ECR repository..."

                    aws ecr describe-repositories \
                        --repository-names ${ECR_REPOSITORY} \
                        --region ${AWS_REGION}
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    echo "Installing Node.js dependencies..."
                    npm ci
                '''
            }
        }

        stage('Build React Application') {
            steps {
                sh '''
                    echo "Building React Vite application..."
                    npm run build

                    echo "Checking dist directory..."
                    test -d dist

                    echo "React production build files:"
                    ls -la dist
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    echo "Building Docker image..."

                    docker build \
                        --tag ${ECR_REPOSITORY}:${IMAGE_TAG} \
                        --tag ${ECR_REPOSITORY}:latest \
                        .
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    echo "Docker images created by this pipeline:"

                    docker images \
                        ${ECR_REPOSITORY}
                '''
            }
        }

        stage('Authenticate with Amazon ECR') {
            steps {
                sh '''
                    echo "Authenticating Docker with Amazon ECR..."

                    aws ecr get-login-password \
                        --region ${AWS_REGION} | \
                    docker login \
                        --username AWS \
                        --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        stage('Tag Docker Image') {
            steps {
                sh '''
                    echo "Tagging Docker image with ECR repository URI..."

                    docker tag \
                        ${ECR_REPOSITORY}:${IMAGE_TAG} \
                        ${IMAGE_URI}

                    docker tag \
                        ${ECR_REPOSITORY}:latest \
                        ${LATEST_IMAGE_URI}
                '''
            }
        }

        stage('Push Docker Image to ECR') {
            steps {
                sh '''
                    echo "Pushing build-number image to Amazon ECR..."
                    docker push ${IMAGE_URI}

                    echo "Pushing latest image to Amazon ECR..."
                    docker push ${LATEST_IMAGE_URI}
                '''
            }
        }

        stage('Verify ECR Image') {
            steps {
                sh '''
                    echo "Verifying pushed ECR image..."

                    aws ecr describe-images \
                        --repository-name ${ECR_REPOSITORY} \
                        --image-ids imageTag=${IMAGE_TAG} \
                        --region ${AWS_REGION}
                '''
            }
        }

        stage('Configure EKS Access') {
            steps {
                sh '''
                    echo "Updating Jenkins kubeconfig..."

                    aws eks update-kubeconfig \
                        --region ${AWS_REGION} \
                        --name ${EKS_CLUSTER_NAME} \
                        --kubeconfig ${KUBECONFIG}

                    echo "Current Kubernetes context:"
                    kubectl config current-context

                    echo "Kubernetes cluster information:"
                    kubectl cluster-info

                    echo "EKS worker nodes:"
                    kubectl get nodes -o wide
                '''
            }
        }

        stage('Create Kubernetes Namespace') {
            steps {
                sh '''
                    echo "Creating or updating Kubernetes namespace..."

                    kubectl apply \
                        -f k8s/namespace.yaml
                '''
            }
        }

        stage('Deploy Kubernetes Deployment') {
            steps {
                sh '''
                    echo "Replacing IMAGE_PLACEHOLDER with:"
                    echo "${IMAGE_URI}"

                    sed "s|IMAGE_PLACEHOLDER|${IMAGE_URI}|g" \
                        k8s/deployment.yaml | \
                    kubectl apply -f -
                '''
            }
        }

        stage('Deploy Kubernetes Service') {
            steps {
                sh '''
                    echo "Creating or updating Kubernetes service..."

                    kubectl apply \
                        -f k8s/service.yaml
                '''
            }
        }

        stage('Update Deployment Image') {
            steps {
                sh '''
                    echo "Updating Kubernetes Deployment image..."

                    kubectl set image \
                        deployment/${K8S_DEPLOYMENT} \
                        ${K8S_CONTAINER}=${IMAGE_URI} \
                        --namespace ${K8S_NAMESPACE}
                '''
            }
        }

        stage('Verify Deployment Rollout') {
            steps {
                sh '''
                    echo "Waiting for Kubernetes Deployment rollout..."

                    kubectl rollout status \
                        deployment/${K8S_DEPLOYMENT} \
                        --namespace ${K8S_NAMESPACE} \
                        --timeout=300s
                '''
            }
        }

        stage('Verify Kubernetes Resources') {
            steps {
                sh '''
                    echo "Kubernetes Deployment:"
                    kubectl get deployment \
                        ${K8S_DEPLOYMENT} \
                        --namespace ${K8S_NAMESPACE}

                    echo "Kubernetes Pods:"
                    kubectl get pods \
                        --namespace ${K8S_NAMESPACE} \
                        -o wide

                    echo "Kubernetes Service:"
                    kubectl get service \
                        ${K8S_SERVICE} \
                        --namespace ${K8S_NAMESPACE}

                    echo "Currently deployed Docker image:"
                    kubectl get deployment \
                        ${K8S_DEPLOYMENT} \
                        --namespace ${K8S_NAMESPACE} \
                        -o jsonpath='{.spec.template.spec.containers[0].image}'

                    echo
                '''
            }
        }

        stage('Display Application URL') {
            steps {
                sh '''
                    echo "Waiting for AWS Load Balancer hostname..."

                    for attempt in $(seq 1 30)
                    do
                        LOAD_BALANCER_HOSTNAME=$(kubectl get service \
                            ${K8S_SERVICE} \
                            --namespace ${K8S_NAMESPACE} \
                            -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' \
                            2>/dev/null || true)

                        if [ -n "${LOAD_BALANCER_HOSTNAME}" ]
                        then
                            echo "Application URL:"
                            echo "http://${LOAD_BALANCER_HOSTNAME}"
                            exit 0
                        fi

                        echo "Load Balancer is not ready. Attempt ${attempt}/30"
                        sleep 10
                    done

                    echo "The application deployment succeeded."
                    echo "The Load Balancer hostname is still being provisioned."

                    kubectl get service \
                        ${K8S_SERVICE} \
                        --namespace ${K8S_NAMESPACE}
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully.'
            echo "Deployed image: ${IMAGE_URI}"

            sh '''
                echo "Application service details:"

                kubectl get service \
                    ${K8S_SERVICE} \
                    --namespace ${K8S_NAMESPACE}

                LOAD_BALANCER_HOSTNAME=$(kubectl get service \
                    ${K8S_SERVICE} \
                    --namespace ${K8S_NAMESPACE} \
                    -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' \
                    2>/dev/null || true)

                if [ -n "${LOAD_BALANCER_HOSTNAME}" ]
                then
                    echo "Application URL: http://${LOAD_BALANCER_HOSTNAME}"
                else
                    echo "Load Balancer hostname is still pending."
                fi
            '''
        }

        failure {
            echo 'CI/CD pipeline failed.'

            sh '''
                echo "Checking Kubernetes resources for troubleshooting..."

                kubectl get namespaces || true

                kubectl get deployments \
                    --namespace ${K8S_NAMESPACE} || true

                kubectl get pods \
                    --namespace ${K8S_NAMESPACE} \
                    -o wide || true

                kubectl get services \
                    --namespace ${K8S_NAMESPACE} || true

                kubectl describe deployment \
                    ${K8S_DEPLOYMENT} \
                    --namespace ${K8S_NAMESPACE} || true

                kubectl get events \
                    --namespace ${K8S_NAMESPACE} \
                    --sort-by=.metadata.creationTimestamp || true
            '''
        }

        always {
            echo 'Cleaning Jenkins workspace and local Docker images.'

            sh '''
                docker logout ${ECR_REGISTRY} || true

                docker image rm \
                    ${IMAGE_URI} || true

                docker image rm \
                    ${LATEST_IMAGE_URI} || true

                docker image rm \
                    ${ECR_REPOSITORY}:${IMAGE_TAG} || true

                docker image rm \
                    ${ECR_REPOSITORY}:latest || true

                docker image prune -f || true
            '''

            cleanWs()
        }
    }
}