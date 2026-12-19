pipeline {
    agent any
    options { disableConcurrentBuilds(); skipDefaultCheckout(true) }
    triggers { pollSCM('H/5 * * * *') }
    environment { IMAGE = "library-management-platform:ci-${BUILD_NUMBER}" }
    stages {
        stage('Checkout') { steps { checkout scm } }
        stage('Install') {
            steps {
                sh 'python3 -m venv .venv && .venv/bin/python -m pip install -r requirements.txt'
            }
        }
        stage('Lint') {
            steps { sh '.venv/bin/flake8 app database --select=E9,F63,F7,F82 --show-source --statistics' }
        }
        stage('Tests') {
            steps { sh '.venv/bin/python -m pytest -v --cov=app --junitxml=reports/test-results.xml tests/' }
            post { always { junit 'reports/test-results.xml' } }
        }
        stage('Docker') {
            steps { sh 'docker build -t "$IMAGE" .' }
        }
        stage('Deploy to Minikube') {
            steps {
                sh '''
                    set -eu
                    minikube -p minikube image load "$IMAGE"
                    sed "s|library-management-platform:v1.0.0|$IMAGE|" k8s/deployment.yaml > ci-deployment.yaml
                    minikube -p minikube kubectl -- apply -f ci-deployment.yaml
                    minikube -p minikube kubectl -- apply -f k8s/service.yaml
                    minikube -p minikube kubectl -- rollout status deployment/library-deployment --timeout=180s
                '''
            }
        }
    }
}
