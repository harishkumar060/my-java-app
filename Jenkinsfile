pipeline {
    agent any
    stages {
        stage('SCM') {
            steps {
                git branch: 'main', url: 'https://github.com/harishkumar060/my-java-app.git'
            }
        }
        stage('Build and Unit test') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Done') {
            steps {
                echo 'Pipeline steps completed!'
            }
        }
    } // This closes stages
} // This closes pipeline
