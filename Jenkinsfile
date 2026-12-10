
pipeline {

    agent any

    triggers {
        githubPush()
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out source code from GitHub'

                checkout scm
            }
        }

        stage('Verify Java and Maven') {
            steps {
                echo 'Checking Java and Maven versions'

                sh 'java -version'
                sh 'mvn -version'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building the Maven application'

                sh 'mvn clean package'
            }
        }

        stage('SonarQube Code Analysis') {
            steps {
                echo 'Starting SonarQube analysis'

                withSonarQubeEnv('SonarQube') {

                    sh '''
                       mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                       -Dsonar.projectKey=ec2demo \
                       -Dsonar.projectName=ec2demo
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {

                timeout(time: 10, unit: 'MINUTES') {

                    script {

                        def qualityGate = waitForQualityGate()

                        if (qualityGate.status != 'OK') {

                            error "Quality Gate Failed: ${qualityGate.status}"

                        } else {

                            echo 'Quality Gate Passed Successfully!'
                        }
                    }
                }
            }
        }
    }

    post {

        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed. Please check Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}

