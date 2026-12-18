pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }
    triggers {
        pollSCM('H/2 * * * *')
    }
    stages {
        stage('Install') {
            steps {
                bat '''
                npm.cmd config set registry shturl.cc/ebfMiVwkgH6gWYOB1t7R
                npm.cmd install --prefer-offline
                '''
            }
        }
        stage('Build') {
            steps {
                bat 'npm.cmd run build'
            }
        }
        stage('API tests') {
            steps {
                bat 'npm.cmd test'
            }
            post {
                always {
                    junit testResults: 'reports/newman.xml', allowEmptyResults: true
                }
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'dist/**', fingerprint: true, allowEmptyArchive: true
            }
        }
        stage('Deploy to staging') {
            steps {
                bat 'npm.cmd run deploy'
            }
        }
    }
}
