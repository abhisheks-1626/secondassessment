
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    stages {

        // Stage 1: GitHub Checkout
        stage('GitHub Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'
                checkout scm
            }
        }

        // Stage 2: Maven Validation
        stage('Maven Validation') {
            steps {
                echo 'Validating Maven project...'
                bat 'mvn validate'
            }
        }

        // Stage 3: Compilation and Unit Testing
        stage('Compilation and Unit Testing') {
            steps {
                echo 'Compiling Java code and running JUnit tests...'
                bat 'mvn clean verify'
            }

            post {
                always {
                    echo 'Publishing JUnit test results...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        // Stage 4: SonarQube Code Analysis
        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube code analysis...'

                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=secondassessment -Dsonar.projectName=secondassessment'
                }
            }
        }

        // Stage 5: SonarQube Quality Gate
        stage('Quality Gate') {
            steps {
                echo 'Waiting for SonarQube Quality Gate result...'

                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }

    // Final Pipeline Status
    post {
        success {
            echo 'Build, Unit Testing and SonarQube Analysis completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins Console Output.'
        }
    }
}
