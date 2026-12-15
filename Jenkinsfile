pipeline {
    agent any

    environment {
        APP_NAME       = 'node-demo-app'
        CONTAINER_PORT = '3000'
        HOST_PORT      = '80'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'docker run --rm -v "$PWD":/app -w /app node:20-alpine npm test'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t ${APP_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker stop ${APP_NAME} || true
                    docker rm ${APP_NAME} || true
                    docker run -d --name ${APP_NAME} --restart unless-stopped \
                      -p ${HOST_PORT}:${CONTAINER_PORT} \
                      ${APP_NAME}:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f'
        }
    }
}
