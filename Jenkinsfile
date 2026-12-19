
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = 'ghcr.io/harikrishna-k2004/sonora'
        REGISTRY = 'ghcr.io'
        NAMESPACE = 'cloudops'
        DEPLOYMENT = 'sonora'
        CONTAINER = 'sonora'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Kubernetes Access') {
            steps {
                sh '''
                    kubectl get deployment ${DEPLOYMENT} \
                      -n ${NAMESPACE}
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build --pull \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker image inspect ${IMAGE_NAME}:${BUILD_NUMBER}'
            }
        }

        stage('Login to GHCR') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'ghcr-token',
                    usernameVariable: 'GHCR_USERNAME',
                    passwordVariable: 'GHCR_TOKEN'
                )]) {
                    sh '''
                        set +x
                        echo "$GHCR_TOKEN" | docker login ${REGISTRY} \
                          -u "$GHCR_USERNAME" --password-stdin
                    '''
                }
            }
        }

        stage('Push to GHCR') {
            steps {
                sh '''
                    docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                    docker push ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl set image deployment/${DEPLOYMENT} \
                      ${CONTAINER}=${IMAGE_NAME}:${BUILD_NUMBER} \
                      -n ${NAMESPACE}

                    kubectl rollout status deployment/${DEPLOYMENT} \
                      -n ${NAMESPACE} \
                      --timeout=180s
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get deployment ${DEPLOYMENT} \
                      -n ${NAMESPACE}

                    kubectl get pods \
                      -n ${NAMESPACE} \
                      -l app=sonora
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout ghcr.io || true'
        }

        success {
            echo 'Sonora successfully built, pushed and deployed to Kubernetes!'
        }

        failure {
            echo 'Sonora pipeline failed. Check the build logs.'
        }
    }
}
