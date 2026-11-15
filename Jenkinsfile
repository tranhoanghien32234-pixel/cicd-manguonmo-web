pipeline {
    agent any
    stages {
        stage('Kéo mã nguồn') {
            steps {
                echo 'Dang lay ma nguon tu GitHub...'
            }
        }
        stage('Xây dựng Docker Image') {
            steps {
                sh 'docker build -t web-app-image .'
            }
        }
        stage('Khởi chạy Container') {
            steps {
                sh 'docker rm -f web-app-container || true'
                sh 'docker run -d -p 8080:80 --name web-app-container web-app-image'
            }
        }
    }
}
