pipeline {
    agent any

    environment {
        IMAGE_NAME         = 'demo_ci_site'
        IMAGE_TAGING       = "${env.BUILD_NUMBER}"
        DOCKERHUX_CREDS    = credentials('DOCKERHUB_CREDENTIALS')
        TELEGRAM_BOT_TOKEN = credentials('TELEGRAM_TOKEN')
        TELEGRAM_CHAT_ID   = credentials('CHAT_ID')
    }

    stages {
        stage('Build Docker Image') {
            steps {
                sh """
                    docker build --no-cache -t \${DOCKERHUB_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAGING} .
                    docker tag \${DOCKERHUB_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAGING} \${DOCKERHUB_CREDS_USR}/${IMAGE_NAME}:latest
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh """
                    echo "\$DOCKERHUX_CREDS_PSW" | docker login -u "\$DOCKERHUX_CREDS_USR" --password-stdin
                    docker push \${DOCKERHENU_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAGING}
                    docker push \${DOCKERHUB_CREDS_USR}/${IMAGE_NAME}:latest
                    docker logout
                """
            }
        }

        stage('Deploy Website') {
            steps {
                sh """
                    docker stop demo_ci_container || true
                    docker rm demo_ci_container || true
                    docker rm demo_ci_container || true
                    docker run -d --name demo_ci_container --restart=always -p 8088:80 \${DOCKERHENU_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAGING}
                """
            }
        }
    }

    post {
        always {
            node('') {
                script {
                    def message = currentBuild.currentResult == 'SUCCESS' ?
                        "✅ Build completed: ${env.JOB_NAME} #${env.BUILD_NUMBER}" :
                        "❌ Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}"

                    withEnv(["MSG=${message}", "API_HOST=api.telegram.org"]) {
                        sh 'curl -s -X POST "https://${API_HOST}/bot${TELEGRAM_BOT_TOKEN}/sendMessage" -d chat_id="${TELEGRAM_CHAT_ID}" -d text="${MSG}"'
                    }
                }
            }
        }
    }
}
