
pipeline {
    agent any

    stages {
        stage('Run Python') {
            steps {
                bat '''
                    "C:\\Users\\DELL\\AppData\\Local\\Programs\\Python\\Python312\\python.exe" --version

                    "C:\\Users\\DELL\\AppData\\Local\\Programs\\Python\\Python312\\python.exe" first.py
                '''
            }
        }
    }
}
