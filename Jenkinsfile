pipeline {
    agent any

    environment {
        AWS_REGION = "us-east-1"
        AWS_ACCOUNT_ID = "759896056893"
        DOCKER_IMAGE = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/python-flask-app"
        AWS_CREDENTIALS = 'aws-creds'   // Jenkins ID for AWS
    }

    stages {
        stage('Login to AWS ECR') {
            steps {
                echo "🔑 Logging into AWS ECR..."
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding', 
                    credentialsId: "${AWS_CREDENTIALS}"
                ]]) {
                    sh """
                        aws ecr get-login-password --region ${AWS_REGION} | \
                        docker login --username AWS --password-stdin ${DOCKER_IMAGE}
                    """
                }
            }
        }

        stage('Pull Docker Image') {
            steps {
                echo "⬇️ Pulling Docker image from AWS ECR..."
                sh "docker pull ${DOCKER_IMAGE}:latest"
            }
        }

        stage('Run Docker Container') {
            steps {
                echo "▶️ Running Docker container on port 5000..."
                sh """
                    docker stop python-flask-app || true
                    docker rm python-flask-app || true
                    docker run -d --name python-flask-app -p 5000:5000 ${DOCKER_IMAGE}:latest
                """
            }
        }
    }

    post {
        success {
            echo "✅ Flask app is running at port 5000!"
        }
        failure {
            echo "❌ Deployment failed. Check Jenkins logs."
        }
    }
}
