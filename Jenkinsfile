pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Show Workspace') {
            steps {
                sh '''
                echo "Current user:"
                whoami

                echo "Current workspace:"
                pwd

                echo "Files:"
                ls -la
                '''
            }
        }

        stage('Run Script') {
            steps {
                sh '''
                chmod +x hello.sh
                ./hello.sh
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }
    }
}
