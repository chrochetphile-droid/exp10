pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
        PATH = "C:\\Users\\RAKSHA M P\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Application Build & Test') {
            steps {
                bat 'docker run --rm -v "%CD%:/app" -w /app python:3.11-slim python -m py_compile app.py'
            }
        }

        stage('Build & Tag Docker Image') {
            steps {
                bat 'docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

        stage('Push Image to Registry') {
            steps {
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'
        }
    }
}
