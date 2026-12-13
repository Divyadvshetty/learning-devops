
pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                git(
                    url: 'https://github.com/Divyadvshetty/learning-devops.git',
                    branch: 'main'
                )
            }
        }

        stage('Build') {
            steps {
                echo 'GitHub Push Detected'
                echo 'Starting Application Build'
            }
        }
    }
}
