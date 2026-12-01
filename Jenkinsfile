pipeline {
    agent any

    environment {
        // Crée automatiquement DOCKERHUB_USR et DOCKERHUB_PSW
        DOCKERHUB  = credentials('dockerhub-creds')
        IMAGE_NAME = 'emnabenayed_4ssa4_gestionprojet'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }
        stage('Tests') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }
        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t $DOCKERHUB_USR/$IMAGE_NAME:$BUILD_NUMBER -t $DOCKERHUB_USR/$IMAGE_NAME:latest .'
                }
            }
        }
        stage('Docker Push') {
            steps {
                sh 'echo $DOCKERHUB_PSW | docker login -u $DOCKERHUB_USR --password-stdin'
                sh 'docker push $DOCKERHUB_USR/$IMAGE_NAME:$BUILD_NUMBER'
                sh 'docker push $DOCKERHUB_USR/$IMAGE_NAME:latest'
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
