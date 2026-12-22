pipeline {
    agent any

    stages {
        stage('Run Python') {
            steps {
                bat '''
                    python --version
                    python first.py
                '''
            }
        }
    }
}
