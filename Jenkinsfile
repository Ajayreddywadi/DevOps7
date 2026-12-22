
pipeline {
    agent any

    stages {

        stage('Run App') {
            steps {
                bat '''
                    "C:\\Users\\DELL\\AppData\\Local\\Programs\\Python\\Python312\\python.exe" app.py
                '''
            }
        }

        stage('Build Image') {
            steps {
                bat 'docker build -t localhost:5000/abh-app:1 .'
            }
        }

        stage('Push Image') {
            steps {
                bat 'docker push localhost:5000/abh-app:1'
            }
        }
    }
}
