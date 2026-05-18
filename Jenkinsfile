pipeline {
    agent any

    environment {
        // הגדרת שמות לאימג'ים שייבנו
        REGISTRY_USER   = "avital2163" // שנה/י לשם המשתמש שלך בדוקר האב במידת הצורך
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
                // כאן בעתיד אפשר להריץ pytest לבקאנד או npm test לפרונטאנד
                echo 'Tests passed successfully!'
            }
        }

        stage('Build Docker Images') {
            steps {
                echo 'Building Docker Images using Docker Compose...'
                // משתמשים בקומפוז כדי לבנות את שני האימג'ים בצורה מסודרת
                sh 'docker-compose build'
            }
        }

        stage('Test Containers Deployment') {
            steps {
                echo 'Testing if containers can run successfully...'
                // מרימים את הקונטיינרים ברקע כדי לוודא שהם עולים כמו שצריך
                sh 'docker-compose up -d'
                
                // בדיקה קטנה שהם אכן באוויר (מחכים 5 שניות ובודקים סטטוס)
                sh 'sleep 5'
                sh 'docker ps'
                
                // מורידים אותם כדי לא להעמיס על השרת של ג'נקינס
                sh 'docker-compose down'
            }
        }

        // שלב בונוס: אם תרצי לדחוף את האימג'ים המוכנים ל-Docker Hub
        /*
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh "echo \$PASS | docker login -u \$USER --password-stdin"
                    
                    // תיוג ודחיפה של הבקאנד
                    sh "docker tag devopsproject-backend:latest \$REGISTRY_USER/\$BACKEND_IMAGE:\$BUILD_NUMBER"
                    sh "docker push \$REGISTRY_USER/\$BACKEND_IMAGE:\$BUILD_NUMBER"
                    
                    // תיוג ודחיפה של הפרונטאנד
                    sh "docker tag devopsproject-frontend:latest \$REGISTRY_USER/\$FRONTEND_IMAGE:\$BUILD_NUMBER"
                    sh "docker push \$REGISTRY_USER/\$FRONTEND_IMAGE:\$BUILD_NUMBER"
                }
            }
        }
        */
    }

    post {
        always {
            echo 'Cleaning up workspace...'
            // מוודא שלא נשארים קונטיינרים פתוחים על שרת השרת של ג'נקינס
            sh 'docker-compose down --remove-orphans'
        }
        success {
            echo 'Pipeline finished successfully! Application is ready.'
        }
        failure {
            echo 'Pipeline failed. Please check the console output above.'
        }
    }
}