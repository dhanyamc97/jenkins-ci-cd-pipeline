
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'jenkins-flask-app'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh '''
                    docker rm -f flask-app-ci || true

                    docker run -d \
                        --name flask-app-ci \
                        ${IMAGE_NAME}:${BUILD_NUMBER}

                    sleep 3

                    docker exec flask-app-ci python -c "
import urllib.request
response = urllib.request.urlopen(
    'http://localhost:5000/health'
)
print(response.read().decode())
"
                 '''
            }
        }

        
        stage('Push to Docker Hub') {
           steps {
              withCredentials([
                 usernamepassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER' ,
                    passwordVariable: 'DOCKER_PASS'
                 )
             ]) {
                 sh '''
                   echo "$DOCKER_PASS" | docker login \
                    -u "$DOCKER_USER" --password-stdin

                docker tag ${IMAGE_NAME}:${BUILD_NUMBER} \
                    "$DOCKER_USER/jenkins-flask-app:${BUILD_NUMBER}"

                docker tag ${IMAGE_NAME}:${BUILD_NUMBER} \
                    "$DOCKER_USER/jenkins-flask-app:latest"

                docker push "$DOCKER_USER/jenkins-flask-app:${BUILD_NUMBER}"

                docker push "$DOCKER_USER/jenkins-flask-app:latest"

                docker logout
            '''
            }

        }
     }           
        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f flask-app-ci || true

                    docker rm -f flask-app-deployed || true

                    docker run -d \
                        --name flask-app-deployed \
                        -p 5001:5000 \
                        ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        always {
            sh '''
                docker rm -f flask-app-ci || true
            '''
        }

        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check console output.'
        }
    }
}
