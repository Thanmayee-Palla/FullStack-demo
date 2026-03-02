pipeline {
    agent any

    options {
        buildDiscarder(logRotator(
            daysToKeepStr: '7',
            numToKeepStr: '10'
        ))
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t fullstack-demo .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker stop fullstack-demo || true'
                sh 'docker rm fullstack-demo || true'
                sh 'docker run -d -p 3000:3000 --name fullstack-demo fullstack-demo'
            }
        }
    }
}