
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
            }
        }

        stage('Test') {
            steps {
                echo 'Testing website files'

                sh '''
                    test -f index.html
                    test -d assets
                    test -d images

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

