pipeline {
    agent any

    stages {
        stage('Compile') {
            steps {
                script {
                    // Compile Java application
                    sh 'javac -d bin src/*.java'
                }
            }
        }

        stage('Run') {
            steps {
                script {
                    // Run the application
                    sh 'java -cp bin MainClass'
                }
            }
        }

        stage('Archive') {
            steps {
                // Archive build artifacts
                archiveArtifacts artifacts: 'bin/**/*', fingerprint: true
            }
        }
    }
}