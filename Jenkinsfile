pipeline {
    agent any

    parameters {
        booleanParam(
            name: 'DEPLOY_TO_KUBERNETES',
            defaultValue: false,
            description: 'Appliquer le deploiement Horizon dans Minikube'
        )
    }

    environment {
        APP_IMAGE = "horizon-app"
        DOCKER_CONTAINER = "horizon-app"
        DOCKER_PORT = "8083"
        KUBECONFIG = "/var/jenkins_home/.kube/config"
    }

    stages {
        stage('Verification') {
            steps {
                sh '''
                    test -f app/index.html
                    test -f app/style.css
                    test -f app/app.js
                    test -f app/Dockerfile
                    test -f k8s/horizon-app.yaml
                '''
            }
        }

        stage('Construction') {
            steps {
                sh '''
                    docker build --pull \
                        -t "${APP_IMAGE}:${BUILD_NUMBER}" \
                        -t "${APP_IMAGE}:latest" \
                        app
                '''
            }
        }

        stage('Deploiement Docker') {
            steps {
                sh '''
                    if docker ps -a --format '{{.Names}}' | grep -qx "${DOCKER_CONTAINER}"; then
                        docker rm -f "${DOCKER_CONTAINER}"
                    fi
                    docker run -d \
                        --name "${DOCKER_CONTAINER}" \
                        --restart unless-stopped \
                        -p "${DOCKER_PORT}:80" \
                        "${APP_IMAGE}:latest"
                    curl --fail --retry 10 --retry-delay 2 \
                        "http://host.docker.internal:${DOCKER_PORT}/" >/dev/null
                '''
            }
        }

        stage('Deploiement Kubernetes') {
            when {
                expression { return params.DEPLOY_TO_KUBERNETES }
            }
            steps {
                sh '''
                    kubectl apply -f k8s/horizon-app.yaml
                    kubectl set image deployment/horizon-app \
                        horizon-app="${APP_IMAGE}:${BUILD_NUMBER}" \
                        --local=false
                    kubectl rollout status deployment/horizon-app --timeout=120s
                '''
            }
        }
    }

    post {
        success {
            echo "Application disponible sur http://192.168.56.10:${DOCKER_PORT}"
        }
    }
}
