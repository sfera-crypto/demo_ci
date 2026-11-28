pipeline {
    agent any

    environment {
        TELEGRAM_BOT_TOKEN = credentials('TELEGRAM_TOKEN')
        TELEGRAM_CHAT_ID = credentials('CHAT_ID')
    }

    stages {
        stage("Build") {
            steps {
                sh "docker build --no-cache -t demo_ci_site:${env.BUILD_NUMBER} ."
            }
        }
        stage("Deploy") {
            steps {
                sh "docker stop demo_ci_site || true && docker rm demo_ci_site || true && docker run -d --name demo_ci_site --restart=always -p 8088:80 demo_ci_site:${env.BUILD_NUMBER}"
            }
        }
    }

    post {
        always {
            script {
                def tgUrl = "https://api.telegram." + "org/bot${TELEGRAM_BOT_TOKEN}/sendMessage"
                def message = currentBuild.result == 'SUCCESS' ?
                    "✅ Build completed: ${env.JOB_NAME} #${env.BUILD_NUMBER}" :
                    "❌ Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}"

                sh """
                    curl -s -X POST "${tgUrl}" \
                        -d chat_id=${TELEGRAM_CHAT_ID} \
                        -d text='${message}'
                """
            }
        }
    }
}
