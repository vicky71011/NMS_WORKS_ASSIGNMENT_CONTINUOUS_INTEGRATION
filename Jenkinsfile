pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git branch: 'main',
                url: 'https://github.com/vicky71011/NMS_WORKS_ASSIGNMENT_CONTINUOUS_INTEGRATION.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean install -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t student-system .'
            }
        }

    }
}