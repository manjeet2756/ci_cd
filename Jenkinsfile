pipeline {
    agent any
    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/manjeet2756/ci_cd'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-app .'
            }
        }
        stage('Run Container') {
            steps {
                sh 'docker stop flask-container || true && docker rm flask-container || true'
                sh 'docker run -d --name flask-container -p 5000:5000 flask-app'
            }
        }
    }
}

