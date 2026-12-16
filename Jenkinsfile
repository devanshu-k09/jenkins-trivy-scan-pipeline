pipeline {
    agent any

    environment {
        IMAGE_NAME  = 'trivy-flask-demo'
        REPORT_TXT  = 'trivy-report.txt'
        REPORT_JSON = 'trivy-report.json'
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest .
                """
            }
        }

        stage('Trivy Security Scan') {
            steps {
                script {
                    def exitCode = sh(
                        script: """
                            set +e
                            trivy image --severity HIGH --exit-code 1 --format table -o ${REPORT_TXT} ${IMAGE_NAME}:${BUILD_NUMBER}
                            CODE=\$?
                            trivy image --severity HIGH --exit-code 0 --format json -o ${REPORT_JSON} ${IMAGE_NAME}:${BUILD_NUMBER} >/dev/null 2>&1 || true
                            cat ${REPORT_TXT} || true
                            exit \$CODE
                        """,
                        returnStatus: true
                    )

                    echo "Trivy scan exit code: ${exitCode}"

                    if (exitCode != 0) {
                        error("Failing pipeline: Trivy detected HIGH-severity vulnerabilities (exit code ${exitCode}).")
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: "${REPORT_TXT}, ${REPORT_JSON}", allowEmptyArchive: true
        }
    }
}
