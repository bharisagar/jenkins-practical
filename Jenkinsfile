pipeline {
    agent any

    stages {
        stage('Dev Branch Build') {
            steps {
                sh '''
                echo "This is DEV branch pipeline"
                echo "Current branch is dev"
                pwd
                ls -la
                chmod +x hello.sh
                ./hello.sh
                '''
            }
        }
    }

    post {
        success {
            echo 'Dev branch pipeline completed successfully'
        }

        failure {
            echo 'Dev branch pipeline failed'
        }
    }
}
