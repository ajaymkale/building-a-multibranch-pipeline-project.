pipeline {
    agent any

    environment {
        CI = 'true'
    }

    stages {
        stage('Build') {
            steps {
                sh 'npm install'
                sh 'echo "build complete" > build-output.txt'
            }
        }

        stage('Test') {
            steps {
                sh './jenkins/scripts/test.sh | tee test-report.txt'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*.txt', fingerprint: true
        }
    }
}
