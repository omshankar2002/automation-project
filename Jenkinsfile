
pipeline {
    agent any

    environment {
        DOCKERHUB_REPO = 'omshankar2002/automation-website'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Validating website files'

                sh '''
                    test -f static/index.html
                    test -f static/Dockerfile
                    echo "Website files verified successfully"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('static') {
                    sh '''
                        docker build \
                        -t $DOCKERHUB_REPO:$BUILD_NUMBER \
                        -t $DOCKERHUB_REPO:latest .
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $DOCKERHUB_REPO:$BUILD_NUMBER
                        docker push $DOCKERHUB_REPO:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
    steps {
        sh '''
            kubectl apply -f k8s/deployment.yaml
            kubectl apply -f k8s/service.yaml

            kubectl set image deployment/automation-website \
            automation-website=$DOCKERHUB_REPO:$BUILD_NUMBER

            kubectl rollout status deployment/automation-website \
            --timeout=180s

            kubectl get services
        '''
    }
}
}

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}

