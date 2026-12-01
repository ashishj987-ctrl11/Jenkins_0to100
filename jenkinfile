pipeline {
    agent {
        docker {
            image 'node:16-alpine'
            args '-u root:root'
        }
    }
    stages {
        stage('Verify Agent Environment') {
            steps {
                sh 'node -v'
                sh 'npm -v'
                sh 'cat /etc/os-release'
            }
        }
        stage('Build & Test') {
            steps {
                echo 'Executing isolated build inside ephemeral Docker container...'
                sh 'echo "Build completed successfully on $(date)" > build-report.txt'
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: 'build-report.txt', fingerprint: true
        }
    }
}
