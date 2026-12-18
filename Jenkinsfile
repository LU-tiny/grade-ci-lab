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
                npm.cmd config set registry https://registry.npmmirror.com
                npm.cmd ci
                '''
            }
        }
        stage('Build') {
            steps {
                bat 'npm.cmd run build'
            }
        }
        stage('API tests') {
            steps { bat 'npm.cmd test' }
            post {
                always { junit 'reports/newman.xml' allowEmptyResults: true }
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'dist/**,revision.txt', fingerprint: true, allowEmptyArchive: true
            }
        }
        stage('Deploy to staging') {
            steps { bat 'npm.cmd run deploy' }
        }
    }
}
