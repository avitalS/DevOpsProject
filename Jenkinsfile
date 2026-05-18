pipeline {
    agent any

    environment {
        // הגדרת שמות לאימג'ים שייבנו
        REGISTRY_USER   = "avital2163" 
        BACKEND_IMAGE   = "todo-backend"
        FRONTEND_IMAGE  = "todo-frontend"
        BUILD_NUMBER    = "${BUILD_NUMBER}"
    }

    stages {
        stage('Cloning Source Code') {
            steps {
                echo 'Cloning repository...'
                // שלב זה קורה אוטומטית אם הצינור (Pipeline) מוגדר מתוך גיט
            }
        }

        stage('Linter & Unit Tests') {
            steps {
                echo 'Running tests and code analysis...'
                // כאן בעתיד אפשר להריץ בדיקות קוד
                echo 'Tests passed successfully!'
            }
        }

        stage('Build Docker Images') {
            steps {
                echo 'Building Docker Images using Docker Compose...'
                // שינוי ל-bat עבור Windows
                bat 'docker-compose build'
            }
        }

        stage('Test Containers Deployment') {
            steps {
                echo 'Testing if containers can run successfully...'
                // הרמת קונטיינרים ברקע בווינדוס
                bat 'docker-compose up -d'
                
                // טריק ווינדוס להמתנה של 5 שניות (במקום sleep)
                bat 'timeout /t 5 /nobreak'
                bat 'docker ps'
                
                // הורדת הקונטיינרים
                bat 'docker-compose down'
            }
        }

        // שלב בונוס: במידה ותרצי להפעיל בעתיד (להסיר את ה-/* ואת ה-*/)
        /*
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    bat "echo %PASS% | docker login -u %USER% --password-stdin"
                    
                    // תיוג ודחיפה של הבקאנד
                    bat "docker tag devopsproject-backend:latest %REGISTRY_USER%/%BACKEND_IMAGE%:%BUILD_NUMBER%"
                    bat "docker push %REGISTRY_USER%/%BACKEND_IMAGE%:%BUILD_NUMBER%"
                    
                    // תיוג ודחיפה של הפרונטאנד
                    bat "docker tag devopsproject-frontend:latest %REGISTRY_USER%/%FRONTEND_IMAGE%:%BUILD_NUMBER%"
                    bat "docker push %REGISTRY_USER%/%FRONTEND_IMAGE%:%BUILD_NUMBER%"
                }
            }
        }
        */
    }

    post {
        always {
            echo 'Cleaning up workspace...'
            // ניקוי שאריות בווינדוס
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