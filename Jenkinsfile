
pipeline {
    agent any

    stages {
        stage('Checkout Source Code') {
            steps {
                echo 'Pulling code from Git repository...'
                checkout scm
            }
        }

        stage('Build & Execute Script') {
            steps {
                echo 'Running Python script...'
                bat 'python name.py'
            }
        }

        stage('Code Stability Check') {
            steps {
                echo 'Verifying pipeline execution...'
                bat 'echo Python script executed successfully!'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Pipeline executed successfully!'
        }

        failure {
            echo 'FAILURE: Check build logs!'
        }
    }
}
