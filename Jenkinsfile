pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/BadisBeji/Jenkins-Pipeline-with-Maven-4SSA10.git'
            }
        }

        stage('Compile') {
            steps {
                sh 'mvn compile'
            }
        }
    }

    post {
        success {
            echo 'Compilation Maven réussie : SUCCESS'
        }
        failure {
            echo 'Échec du pipeline'
        }
    }
}
