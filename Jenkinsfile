pipeline {
    agent any

    environment {
        SONAR_URL       = "https://sonarcloud.io/"
        SONAR_ORG       = "asgbuggywebapp"
        SONAR_PROJECT   = "asgbuggywebapp"
        SONAR_LOGIN     = "93f470b908a46156f5844"
    }

    stages {

        stage('Checkout') {
            steps {
                git url: "https://github.com/nzewunwa-app/testjenkinsfile.git", branch: "main"
            }
        }

        stage('Build') {
            steps {
                sh "mvn install"
            }
        }

        stage('Test') {
            steps {
                sh "mvn test"
            }
        }

        stage('SAST Scan - SonarCloud') {
            steps {
                sh """
                    mvn sonar:sonar \
                        -Dsonar.host.url=${SONAR_URL} \
                        -Dsonar.organization=${SONAR_ORG} \
                        -Dsonar.projectKey=${SONAR_PROJECT} \
                        -Dsonar.login=${SONAR_LOGIN}
                """
            }
        }
    }
}

