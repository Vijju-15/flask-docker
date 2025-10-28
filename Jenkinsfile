pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')   // Jenkins credentials ID
        IMAGE_NAME = 'vijju15/flask-docker'
        GIT_REPO = 'https://github.com/Vijju-15/flask-docker.git' 
        BRANCH = 'main' 
    }

    stages {
        stage('Checkout Source') {
            steps {
                echo '📦 Cloning repository from GitHub...'
                git branch: "${BRANCH}", url: "${GIT_REPO}"
            }
        }

        stage('Build Docker Image') {
            steps {
                echo '🐳 Building Docker image...'
                bat "docker build -t ${IMAGE_NAME} ."
            }
        }

        stage('Login to Docker Hub') {
            steps {
                echo '🔐 Logging into Docker Hub...'
                bat "docker login -u ${DOCKERHUB_CREDENTIALS_USR} -p ${DOCKERHUB_CREDENTIALS_PSW}"
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                echo '📤 Pushing image to Docker Hub...'
                bat "docker push ${IMAGE_NAME}"
            }
        }

        stage('Cleanup') {
            steps {
                echo '🧹 Cleaning up local Docker images...'
                bat "docker rmi ${IMAGE_NAME}"
            }
        }
    }

    post {
        success {
            echo '✅ Docker image built and pushed successfully!'
        }
        failure {
            echo '❌ Build failed. Check logs for details.'
        }
    }
}
