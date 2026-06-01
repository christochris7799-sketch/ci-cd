pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/christochris7799-sketch/ci-cd.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Test Successful'
            }
        }

        stage('Deploy') {
            steps {
                sh 'chmod +x deploy.sh'
                sh './deploy.sh'
            }
        }
    }
}
