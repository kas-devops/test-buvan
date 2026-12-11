pipeline {
    agent any
    environment {
        BUCKET = 'buvanesh-demo-host'
        AWS_DEFAULT_REGION = 'ap-south-1'
    }
    stages {
        stage('Build Image') {
            steps {
                sh 'docker build -t hello-app:${BUILD_NUMBER} .'
            }
        }
        stage('Test') {
            steps {
                sh 'grep -q "Hello" index.html'
            }
        }
        stage('Deploy to S3') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-key',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    sh 'aws s3 cp index.html s3://$BUCKET/index.html'
                }
            }
        }
    }
}