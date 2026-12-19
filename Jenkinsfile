pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Projet de test récupéré'
            }
        }
        stage('Build Maven') {
            steps {
                bat 'mvn -B clean package'
            }
        }
    }
}