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
                '''
            }
        }

stage('Trivy Security Scan') {
            steps {
                sh '''
                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v trivy-cache:/root/.cache/ \
                        aquasec/trivy:0.77.0 image \
                        --severity HIGH,CRITICAL \
                        --exit-code 0 \
                        --format json \
                        jenkins-cicd-app:${BUILD_NUMBER} \
                        > trivy-report.json
                '''
            }
        }
stage('Vulnerability Gate') {
            steps {
                sh '''
                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v trivy-cache:/root/.cache/ \
                        aquasec/trivy:0.77.0 image \
                        --severity HIGH,CRITICAL \
                        --ignore-unfixed \
                        --exit-code 1 \
                        jenkins-cicd-app:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
    always {
        archiveArtifacts artifacts: 'trivy-report.json',
                         fingerprint: true,
                         allowEmptyArchive: true
    }

    success {
        echo 'Pipeline completed successfully!'
    }

    failure {
        echo 'Pipeline failed. Check the logs.'
    }
}
}
