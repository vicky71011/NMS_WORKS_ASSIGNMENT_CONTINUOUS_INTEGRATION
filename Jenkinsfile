pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/vicky71011/NMS_WORKS_ASSIGNMENT_CONTINUOUS_INTEGRATION.git'
            }
        }

        stage('Build') {
            steps {
                dir('student-result-system') {
                    bat 'mvn clean install -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('student-result-system') {
                    bat 'docker build -t student-result .'
                }
            }
        }
    }
}
