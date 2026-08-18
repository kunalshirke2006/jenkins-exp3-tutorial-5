pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t tut5 .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker stop containertut5 || true'
                sh 'docker rm containertut5 || true'
                sh 'docker run -d -p 5400:5000 --name containertut5 tut5'
            }
        }
    }
}