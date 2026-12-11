pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t mywebsite:latest .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f mywebsite || true'
                sh 'docker run -d --name mywebsite -p 8081:80 mywebsite:latest'
        
            }
        }
    }
}
