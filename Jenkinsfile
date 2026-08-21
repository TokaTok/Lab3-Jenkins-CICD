pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    tools {
        nodejs 'node'
    }

    environment {
        IMAGE_TAG = 'v1.0'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        env.IMAGE_NAME = 'nodemain'
                        env.CONTAINER_NAME = 'node-main'
                        env.HOST_PORT = '3000'
                    } else if (env.BRANCH_NAME == 'dev') {
                        env.IMAGE_NAME = 'nodedev'
                        env.CONTAINER_NAME = 'node-dev'
                        env.HOST_PORT = '3001'
                    } else {
                        error "Unsupported branch: ${env.BRANCH_NAME}"
                    }

                    env.FULL_IMAGE = "${env.IMAGE_NAME}:${env.IMAGE_TAG}"
                }

                echo "Branch: ${env.BRANCH_NAME}"
                echo "Docker image: ${env.FULL_IMAGE}"
                echo "Container: ${env.CONTAINER_NAME}"
                echo "Port mapping: ${env.HOST_PORT}:3000"

                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                sh 'CI=true npm test -- --runInBand'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t "$FULL_IMAGE" .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f "$CONTAINER_NAME" 2>/dev/null || true

                    docker run -d \
                        --name "$CONTAINER_NAME" \
                        --restart unless-stopped \
                        -e HOST=0.0.0.0 \
                        -p "$HOST_PORT":3000 \
                        "$FULL_IMAGE"
                '''
            }
        }
    }
}
