pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/BK-KRISH/smart-campus-frontend-devops.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t smart-campus-ui .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                docker stop smart-campus || true
                docker rm smart-campus || true
                '''
            }
        }

        stage('Run New Container') {
            steps {
                sh 'docker run -d -p 80:80 --name smart-campus smart-campus-ui'
            }
        }
    }

    post {
        success {
            echo '✅ Deployment Successful'
        }
        failure {
            echo '❌ Deployment Failed'
        }
    }
}
