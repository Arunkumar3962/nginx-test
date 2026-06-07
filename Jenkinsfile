pipeline {
    agent any

    environment {
        AWS_REGION     = 'ap-south-1'
        ECR_REGISTRY   = '382736934045.dkr.ecr.ap-south-1.amazonaws.com'
        ECR_REPOSITORY = 'nginx-test'
        IMAGE_TAG      = "build-${env.BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo '>>> Checking out source code...'
                checkout scm
            }
        }

        stage('Test') {
            steps {
                echo '>>> Running tests...'
                sh '''
                    test -f Dockerfile     && echo "Dockerfile found"  || exit 1
                    test -f src/index.html && echo "index.html found"  || exit 1
                    echo "All tests passed!"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo '>>> Building Docker image...'
                sh '''
                    docker build -t $ECR_REPOSITORY:$IMAGE_TAG .
                    docker tag $ECR_REPOSITORY:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
                    docker tag $ECR_REPOSITORY:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPOSITORY:latest
                    echo "Image built successfully!"
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                echo '>>> Pushing to ECR...'
                withAWS(credentials: 'aws-ecr-creds', region: "${AWS_REGION}") {
                    sh '''
                        aws ecr get-login-password --region $AWS_REGION \
                          | docker login --username AWS \
                          --password-stdin $ECR_REGISTRY
                        docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
                        docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest
                        echo "Image pushed to ECR!"
                    '''
                }
            }
        }

        stage('Deploy Nginx') {
            steps {
                echo '>>> Deploying Nginx container...'
                sh '''
                    docker stop my-web-app || true
                    docker rm   my-web-app || true
                    docker pull $ECR_REGISTRY/$ECR_REPOSITORY:latest
                    docker run -d \
                        --name my-web-app \
                        --restart always \
                        -p 80:80 \
                        $ECR_REGISTRY/$ECR_REPOSITORY:latest
                    echo "Deployment successful!"
                '''
            }
        }
    }

    post {
        success { echo "Pipeline SUCCESS! App live at http://13.202.137.209" }
        failure { echo "Pipeline FAILED! Check logs above." }
    }
}
