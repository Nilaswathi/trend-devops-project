pipeline {
    agent any

    environment {
        DOCKERHUB_REPO = 'nilavarasan/trend-app'
        AWS_REGION = 'us-east-1'
        EKS_CLUSTER = 'trend-devops-eks'
        K8S_NAMESPACE = 'default'
        DEPLOYMENT_NAME = 'trend-app'
        CONTAINER_NAME = 'trend-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t ${DOCKERHUB_REPO}:${BUILD_NUMBER} \
                    -t ${DOCKERHUB_REPO}:latest .
                '''
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKERHUB_REPO}:${BUILD_NUMBER}
                        docker push ${DOCKERHUB_REPO}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Configure EKS') {
            steps {
                sh '''
                    aws eks update-kubeconfig \
                    --region ${AWS_REGION} \
                    --name ${EKS_CLUSTER}
                '''
            }
        }

        stage('Deploy to EKS') {
            steps {
                sh '''
                    kubectl set image deployment/${DEPLOYMENT_NAME} \
                    ${CONTAINER_NAME}=${DOCKERHUB_REPO}:${BUILD_NUMBER} \
                    -n ${K8S_NAMESPACE}

                    kubectl rollout status deployment/${DEPLOYMENT_NAME} \
                    -n ${K8S_NAMESPACE} --timeout=300s
                '''
            }
        }
    }

    post {
        success {
            echo 'Trend application successfully deployed to AWS EKS!'
        }
        failure {
            echo 'Trend CI/CD pipeline failed. Check the Jenkins console output.'
        }
    }
}
