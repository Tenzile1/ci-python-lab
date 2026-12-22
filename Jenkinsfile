
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install') {
            steps {
                bat 'python -m pip install --upgrade pip'
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                bat 'if not exist reports mkdir reports'
                bat 'python -m pytest -v --junitxml=reports/pytest.xml'
            }

            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: 'reports/pytest.xml'
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'reports/**',
                             allowEmptyArchive: true
        }
    }
}
