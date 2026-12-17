
pipeline {
    agent any
    
      tools {
        jdk 'JDK 25'
        maven 'Maven 3.10'
    }

    environment {
        IMAGE_NAME = 'second-ia'
    }

    stages {

        stage('GitHub Checkout') {
            steps {
                echo 'Checking out Second IA source code'
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Compiling Second IA Maven project'
                bat 'mvn -B clean compile'
            }
        }

        stage('JUnit Testing') {
            steps {
                echo 'Executing JUnit test cases'
                bat 'mvn -B test'
            }
        }

        stage('Maven Package') {
            steps {
                echo 'Creating Second IA JAR'
                bat 'mvn -B package -DskipTests'
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Second IA Docker image'
                bat 'docker build -t second-ia:latest .'
            }
        }

        
stage('SonarQube Analysis') {
    steps {
        echo 'Running Second IA SonarQube analysis'

        withSonarQubeEnv('SonarQube') {
            bat 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar -Dsonar.projectKey=second-ia -Dsonar.projectName="Second IA"'
        }
    }
}

    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: '**/target/surefire-reports/*.xml'
        }

        success {
            echo 'Second IA Pipeline completed successfully!'
        }

        failure {
            echo 'Second IA Pipeline failed. Check Console Output.'
        }
    }
}
