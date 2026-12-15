pipeline {
    agent {
        label 'python-agent'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Jenkins CI/CD project'
                checkout scm
            }
        }

        stage('Environment Verification') {
            steps {
                sh 'python3 --version'
                sh 'git --version'
                sh 'docker --version'
                sh 'pwd'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --upgrade pip
                    pip install -r app/requirements.txt
                '''
            }
        }

        stage('Run Unit Tests') {
            steps {
                sh '''
                    . .venv/bin/activate
                    PYTHONPATH=. pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                        -f docker/Dockerfile \
                        -t jenkins-cicd-app:${BUILD_NUMBER} \
                        -t jenkins-cicd-app:latest \
                        .

                    docker image inspect jenkins-cicd-app:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully!'
        }
        failure {
            echo 'CI pipeline failed!'
        }
    }
}
