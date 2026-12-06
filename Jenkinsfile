
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'nirmalahb/devops-web'
        DOCKER_TAG = 'v1'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checkout successful!'
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('docker') {
                    sh 'docker build -t $DOCKER_IMAGE:$DOCKER_TAG .'
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $DOCKER_IMAGE:$DOCKER_TAG
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    string(credentialsId: 'kubernetes-token', variable: 'K8S_TOKEN'),
                    file(credentialsId: 'kubernetes-ca', variable: 'K8S_CA')
                ]) {
                    sh '''
                        kubectl \
                          --server=https://192.168.49.2:8443 \
                          --certificate-authority="$K8S_CA" \
                          --token="$K8S_TOKEN" \
                          set image deployment/devops-web-deployment \
                          devops-web-container=$DOCKER_IMAGE:$DOCKER_TAG \
                          -n default

                        kubectl \
                          --server=https://192.168.49.2:8443 \
                          --certificate-authority="$K8S_CA" \
                          --token="$K8S_TOKEN" \
                          rollout status deployment/devops-web-deployment \
                          -n default
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }
    }
}

