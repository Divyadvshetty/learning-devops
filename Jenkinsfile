
pipeline {
    agent any

    parameters {
        choice(
            name: 'BRANCH',
            choices: ['main', 'geetha', 'merge'],
            description: 'Select application branch'
        )
    }

    environment {
        APP_NAME = 'BankingApplication'
    }

    stages {
        stage('Checkout') {
            steps {
                git(
                    url: 'https://github.com/Divyadvshetty/learning-devops.git',
                    branch: params.BRANCH
                )
            }
        }

        stage('Build') {
            steps {
                echo "Building ${APP_NAME}"
                sh 'bash build.sh'
            }
        }

        stage('Deployment Simulation') {
            steps {
                script {
                    if (params.BRANCH == 'main') {
                        echo 'Production Deployment Selected'
                    } else if (params.BRANCH == 'geetha') {
                        echo 'Development Deployment Selected'
                    } else {
                        echo 'Feature Branch Validation'
                    }
                }
            }
        }
    }
}
