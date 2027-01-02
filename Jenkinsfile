pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Building job ${env.BUILD_NUMBER}"
                writeFile file: 'build-info.txt',
                          text: "Build number: ${env.BUILD_NUMBER}\n"
            }
        }

        stage('Test') {
            steps {
                sh 'cat build-info.txt'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'build-info.txt'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
        always {
            echo "Pipeline finished with status: ${currentBuild.currentResult}"
        }
    }
}
