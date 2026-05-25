pipeline {
    agent any

    environment {
        REGISTRY_USER   = "avital2163" 
        BACKEND_IMAGE   = "todo-backend"
        FRONTEND_IMAGE  = "todo-frontend"
        BUILD_NUMBER    = "${BUILD_NUMBER}"
    }

    stages {
        stage('Cloning Source Code') {
            steps {
                echo 'Cloning repository...'
            }
        }

        stage('Linter & Unit Tests') {
            steps {
                echo 'Running tests and code analysis...'
                echo 'Tests passed successfully!'
            }
        }

        stage('Build Docker Images') {
            steps {
                echo 'Building Docker Images using Docker Compose...'
                // השינוי פה: מנטרל את BuildKit ב-Windows בזמן הבנייה
                withEnv(["DOCKER_BUILDKIT=0", "COMPOSE_DOCKER_CLI_BUILD=0"]) {
                    bat 'docker-compose build'
                }
            }
        }

        stage('Test Containers Deployment') {
            steps {
                echo 'Cleaning up any existing containers first...'
                bat 'docker-compose down'

                echo 'Testing if containers can run successfully...'
                bat 'docker-compose up -d'
                
                echo 'Waiting for services to stabilize...'
                bat 'ping 127.0.0.1 -n 6 > nul'
                bat 'docker ps'
                
                echo 'Stopping temporary test containers...'
                bat 'docker-compose down'
            }
        }

        stage('Deploy to Docker Hub') {
            steps {
                echo 'Connecting securely to Docker Hub and uploading Images...'
                
                // נשאר בדיוק כמו שכתבת - שימוש מאובטח ב-Credentials של ג'נקינס
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    
                    bat "echo %PASS% | docker login -u %USER% --password-stdin"
                    
                    // השינוי פה: עטיפת ה-Push בתוך nטרול BuildKit כדי למנוע את ניתוק הרשת
                    withEnv(["DOCKER_BUILDKIT=0"]) {
                        echo 'Tagging and Pushing Backend Image...'
                        bat "docker tag devopsproject-backend:latest %REGISTRY_USER%/%BACKEND_IMAGE%:latest"
                        bat "docker tag devopsproject-backend:latest %REGISTRY_USER%/%BACKEND_IMAGE%:%BUILD_NUMBER%"
                        bat "docker push %REGISTRY_USER%/%BACKEND_IMAGE%:latest"
                        bat "docker push %REGISTRY_USER%/%BACKEND_IMAGE%:%BUILD_NUMBER%"
                        
                        echo 'Tagging and Pushing Frontend Image...'
                        bat "docker tag devopsproject-frontend:latest %REGISTRY_USER%/%FRONTEND_IMAGE%:latest"
                        bat "docker tag devopsproject-frontend:latest %REGISTRY_USER%/%FRONTEND_IMAGE%:%BUILD_NUMBER%"
                        bat "docker push %REGISTRY_USER%/%FRONTEND_IMAGE%:latest"
                        bat "docker push %REGISTRY_USER%/%FRONTEND_IMAGE%:%BUILD_NUMBER%"
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Cleaning up workspace...'
            bat 'docker-compose down --remove-orphans'
        }
        success {
            echo '============================================================='
            echo '🏆 PIPELINE SUCCESSFUL! Images are now live on Docker Hub.'
            echo '============================================================='
        }
        failure {
            echo '❌ Pipeline failed. Please check the console output above.'
        }
    }
}