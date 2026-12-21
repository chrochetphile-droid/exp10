pipeline {
    agent any

    environment {
        IMAGE = "localhost:5000/anil-demo-app"
        PATH = "C:\\Users\\RAKSHA M P\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Tag') {
            steps {
                bat 'docker build -t %IMAGE%:%BUILD_NUMBER% -t %IMAGE%:latest .'
            }
        }

        stage('Test') {
            steps {
                bat 'docker run --rm %IMAGE%:%BUILD_NUMBER%'
            }
        }

        stage('Push') {
            steps {
                bat 'docker push %IMAGE%:%BUILD_NUMBER%'
                bat 'docker push %IMAGE%:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'
        }
    }
}
