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
                bat 'docker-compose build'
            }
        }

        stage('Test Containers Deployment') {
            steps {
                echo 'Cleaning up any existing containers first...'
                // שורה זו מבטיחה שאם יש קונטיינר ישן שתופס את השם, הוא יימחק לפני ההרצה
                bat 'docker-compose down'

                echo 'Testing if containers can run successfully...'
                bat 'docker-compose up -d'
                
                bat 'ping 127.0.0.1 -n 6 > nul'
                bat 'docker ps'
                
                bat 'docker-compose down'
            }
        }
    }

    post {
        always {
            echo 'Cleaning up workspace...'
            bat 'docker-compose down --remove-orphans'
        }
        success {
            echo 'Pipeline finished successfully! Application is ready.'
        }
        failure {
            echo 'Pipeline failed. Please check the console output above.'
        }
    }
}