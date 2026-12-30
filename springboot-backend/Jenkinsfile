pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        // DockerHub
        DOCKERHUB_REPO = 'muralikallem/front-backend'

        // AWS ECR
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '600138214497'

        // ECR_REPO = 'devops25/backend-java'
        // ECR_REGISTRY = '600138214497.dkr.ecr.ap-south-1.amazonaws.com'

        // Docker Image
        DOCKER_IMAGE = 'java-spring'
        IMAGE_TAG = "v${BUILD_NUMBER}"

        // SonarQube
        SONAR_PROJECT_KEY = 'springboot-backend'
        SONAR_SERVER_NAME = 'SonarQube'
    }

    stages {

        // 1. SonarQube Code Analysis
        stage('SonarQube Code Analysis') {
            steps {
                withSonarQubeEnv("${SONAR_SERVER_NAME}") {
                    sh '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                            -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                            -Dsonar.projectName=${SONAR_PROJECT_KEY}
                    '''
                }
            }
        }

        // 2. SonarQube Quality Gate
        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // 3. Docker Image Build
        stage('Docker Image Build') {
            steps {
                sh '''
                    docker build --pull \
                        -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                        -f Dockerfile_multi_stage \
                        .
                '''
            }
        }

        /*
        // 4. Trivy Docker Image Scan
        stage('Trivy Docker Image Scan') {
            steps {
                sh '''
                    trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        ${DOCKER_IMAGE}:${IMAGE_TAG}
                '''
            }
        }
        */

        // 5. DockerHub Login Check
        stage('DockerHub Login Check') {
            steps {
                sh '''
                    echo "Using existing DockerHub authentication"
                    docker info > /dev/null
                '''
            }
        }

        // 6. DockerHub Tagging
        stage('DockerHub Tagging') {
            steps {
                sh '''
                    docker tag \
                        ${DOCKER_IMAGE}:${IMAGE_TAG} \
                        ${DOCKERHUB_REPO}:spring-${IMAGE_TAG}
                '''
            }
        }

        // 7. Push Image to DockerHub
        stage('Push Image to DockerHub') {
            steps {
                sh '''
                    docker push \
                        ${DOCKERHUB_REPO}:spring-${IMAGE_TAG}
                '''
            }
        }

        /*
        // 8. AWS ECR Login
        stage('AWS ECR Login') {
            steps {
                sh '''
                    aws ecr get-login-password \
                        --region ${AWS_REGION} | \
                    docker login \
                        --username AWS \
                        --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        // 9. ECR Image Tagging
        stage('ECR Image Tagging') {
            steps {
                sh '''
                    docker tag \
                        ${DOCKER_IMAGE}:${IMAGE_TAG} \
                        ${ECR_REGISTRY}/${ECR_REPO}:spring-${IMAGE_TAG}
                '''
            }
        }

        // 10. Push Image to AWS ECR
        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker push \
                        ${ECR_REGISTRY}/${ECR_REPO}:spring-${IMAGE_TAG}
                '''
            }
        }
        */
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }

        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check Jenkins console output.'
        }

        aborted {
            echo 'CI/CD Pipeline was aborted.'
        }

        cleanup {
            cleanWs()
        }
    }
}
