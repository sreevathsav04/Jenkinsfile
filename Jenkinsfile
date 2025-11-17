pipeline {
    agent any

    triggers {
        // Trigger automatically when GitHub pushes a new commit
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/USERNAME/REPO.git'
            }
        }

        stage('Build') {
            steps {
                echo "Building the project..."
                // Add your build commands here
                // e.g., sh 'mvn clean install'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                // e.g., sh 'npm test'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying application..."
                // Add deploy commands here
            }
        }
    }
}
