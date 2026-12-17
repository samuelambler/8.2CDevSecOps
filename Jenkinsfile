pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/samuelambler/8.2CDevSecOps.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    def rc = sh(script: '#!/bin/bash\nnpm test 2>&1 | tee test-stage.log; exit ${PIPESTATUS[0]}', returnStatus: true)
                    env.TEST_STATUS = (rc == 0) ? 'SUCCESS' : 'FAILURE'
                }
            }
            post {
                always {
                    emailext(
                        to: 'samuel.lee.ambler@gmail.com',
                        subject: "Jenkins [${env.JOB_NAME} #${env.BUILD_NUMBER}] Stage: Run Tests - ${env.TEST_STATUS}",
                        body: """Pipeline: ${env.JOB_NAME}
Build Number: #${env.BUILD_NUMBER}
Stage: Run Tests
Stage Status: ${env.TEST_STATUS}
Build URL: ${env.BUILD_URL}

The stage log is attached (test-stage.log).""",
                        attachmentsPattern: 'test-stage.log'
                    )
                }
            }
        }

        stage('Generate Coverage Report') {
            steps {
                sh 'npm run coverage || true'
            }
        }

        stage('NPM Audit (Security Scan)') {
            steps {
                script {
                    def rc = sh(script: '#!/bin/bash\nnpm audit 2>&1 | tee security-scan-stage.log; exit ${PIPESTATUS[0]}', returnStatus: true)
                    env.SCAN_STATUS = (rc == 0) ? 'SUCCESS' : 'FAILURE'
                }
            }
            post {
                always {
                    emailext(
                        to: 'samuel.lee.ambler@gmail.com',
                        subject: "Jenkins [${env.JOB_NAME} #${env.BUILD_NUMBER}] Stage: NPM Audit (Security Scan) - ${env.SCAN_STATUS}",
                        body: """Pipeline: ${env.JOB_NAME}
Build Number: #${env.BUILD_NUMBER}
Stage: NPM Audit (Security Scan)
Stage Status: ${env.SCAN_STATUS}
Build URL: ${env.BUILD_URL}

The security scan log is attached (security-scan-stage.log).""",
                        attachmentsPattern: 'security-scan-stage.log'
                    )
                }
            }
        }
    }
}
