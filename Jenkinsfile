 pipeline {
       agent any
       environment {
           IMAGE_NAME = "my-devops-web-app"
       }
       stages {
           stage('Checkout') {
               steps {
                   checkout scm
               }
           }
           stage('Build Docker Image') {
               steps {
                   sh "docker build -t ${IMAGE_NAME}:latest ."
               }
           }
           stage('Deploy Container') {
               steps {
                   sh """
                   docker stop web-app || true
                   docker rm web-app || true
                   docker run -d --name web-app -p 8081:80 ${IMAGE_NAME}:latest
                   """
               }
           }
       }
   }


