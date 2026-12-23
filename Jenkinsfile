pipeline {
    agent any

    stages{
             
        stage('checkout') {
            steps {
                echo 'Getting code from GitHub'
            }
        }
        stage('Build') {
            steps {
                sh 'python3 --version'
            }
        }   
            stage('Install'){
            steps {
                sh 'pip3 install -r requirements.txt'
            }
        }
        stage('Test') {
            steps {
                sh 'python3 -m pytest -v'
            }
        }
        stage('Docker Build'){
            steps {
                sh 'docker build -t my-app:latest .'
            }
        }
    }
    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}
