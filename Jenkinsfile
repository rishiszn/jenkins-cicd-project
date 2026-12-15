pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Jenkins CI/CD project'
                checkout scm
            }
        }

        stage('Repository Verification') {
            steps {
                sh 'pwd'
                sh 'ls -la'
                echo 'Repository checkout successful!'
            }
        }
    }

    post {
        success {
            echo 'Jenkins pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
    }
}