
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
                bat '''
                    "C:\\Users\\DELL\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t localhost:5000/abh-app:1 .
                '''
            }
        }

        stage('Push Image') {
            steps {
                bat '''
                    "C:\\Users\\DELL\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/abh-app:1
                '''
            }
        }
    }
}
