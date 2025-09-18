pipeline {
    agent any

    stages {
        stage('Hello World') {
            steps {
                echo 'Hello world !'
            }
        }
        stage('Git Checkout') {
            steps {
                git url: 'https://github.com/mayssakammoun2002/microservice_mayssa.git', branch: 'main'
            }
        }
        stage('Maven Build - Student Service') {
            steps {
                dir('student') {
                    sh 'mvn clean install -DskipTests'
                }
            }
        }
    }

    post {
        success {
            echo '✅ Build réussi !'
            archiveArtifacts artifacts: 'student/target/*.jar', fingerprint: true
        }
        failure {
            echo '❌ Build échoué ! Vérifie les logs Maven.'
        }
    }
}
