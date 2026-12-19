
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out application source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building website'
                sh 'ls -la'
                sh 'ls -la static'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing website files'

                sh '''
                    test -f static/index.html
                    echo "Website files verified successfully"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}

