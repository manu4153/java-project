pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-cred')
        IMAGE_A = "supriyabhatte/service-a"
        IMAGE_B = "supriyabhatte/service-b"
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/manu4153/java-project.git'
            }
        }

        stage('Build & Test') {
            steps {
                sh 'echo "Run tests here"'
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t $IMAGE_A ./service-a'
                sh 'docker build -t $IMAGE_B ./service-b'
            }
        }

        stage('Push to DockerHub') {
            steps {
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh 'docker push $IMAGE_A'
                sh 'docker push $IMAGE_B'
            }
        }

        stage('Deploy using Docker Compose') {
            steps {
                sh 'docker-compose down'
                sh 'docker-compose up -d'
            }
        }
    }
}