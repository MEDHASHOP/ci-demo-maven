pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Projet de test récupéré'
            }
        }
        stage('Vérification POM') {
            steps {
                bat 'findstr /C:"<artifactId>" pom.xml && echo Build OK'
            }
        }
    }
}