pipeline {
    agent any

    stages {

        stage('Clone Repo') {
            steps {
                git ' https://github.com/Kowsalya0936/Devops-Dashboard.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-dashboard .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop dashboard || true'
                sh 'docker rm dashboard || true'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 80:80 --name dashboard devops-dashboard'
            }
        }

    }
}
