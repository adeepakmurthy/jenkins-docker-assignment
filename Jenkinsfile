pipeline {
    agent any
    environment {
        IMAGE_NAME = "my-web-app"
        CONTAINER_NAME = "web-container"
    }
    stages {
        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:latest ."
            }
        }
        stage('Deploy Container') {
            steps {
                // Stops the old container if it is already running, then starts the new one
                sh "docker stop ${CONTAINER_NAME} || true"
                sh "docker rm ${CONTAINER_NAME} || true"
                sh "docker run -d --name ${CONTAINER_NAME} -p 8080:80 ${IMAGE_NAME}:latest"
            }
        }
    }
}