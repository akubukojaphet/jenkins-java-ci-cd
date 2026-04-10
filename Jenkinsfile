pipeline {
    agent any

    environment {
        APP_NAME = "jenkins-java-ci-cd"
        PROJECT_VERSION = "1.0-SNAPSHOT"
    }

    options {
        timeout(time: 10, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/akubukojaphet/jenkins-java-ci-cd.git'
            }
        }
        stage('Build') {
            steps {
                echo "Building ${APP_NAME} version ${PROJECT_VERSION}..."
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Test') {
            steps {
                echo "Running unit tests..."
                sh 'mvn test'
            }
        }
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
        stage('Deploy (Simulation)') {
            steps {
                echo "Deploying artifact to Staging environment..."
                // Real deployment command would go here, e.g., scp target/*.jar user@server:/app/
            }
        }
    }

    post {
        always {
            echo "Pipeline run completed."
        }
        success {
            echo "SUCCESS: ${APP_NAME} has been built and tested successfully!"
        }
        failure {
            echo "FAILURE: ${APP_NAME} build failed. Please check the logs."
        }
    }
}
