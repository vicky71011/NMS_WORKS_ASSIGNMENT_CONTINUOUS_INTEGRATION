```groovy
pipeline {
    agent any

    stages {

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
```
