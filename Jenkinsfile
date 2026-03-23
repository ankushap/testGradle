pipeline {
    agent any  

    tools {
        gradle 'Gradle'
        jdk 'JDK'  
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/ankushap/testGradle.git'
            }
        }

        stage('Build') {
            steps {
                sh 'gradle build'  
            }
        }

        stage('Test') {
            steps {
                sh 'gradle run' 
            }
        } 
    }

    post {
        success {
            echo 'Build and deployment successful!'
        }
        failure {
            echo 'Build failed!'
        }
    }
}
