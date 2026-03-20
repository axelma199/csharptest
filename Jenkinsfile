pipeline {
    agent any

    tools {
        // Make sure Jenkins knows your dotnet path
        // Or use "dotnet" installed in PATH
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/axelma199/csharptest.git'
            }
        }

        stage('Restore') {
            steps {
                // Restore NuGet packages
                sh 'dotnet restore'
            }
        }

        stage('Build') {
            steps {
                // Build solution in Debug mode
                sh 'dotnet build --configuration Debug'
            }
        }

        stage('Test') {
            steps {
                // Run unit tests
                sh 'dotnet test --no-build --verbosity normal'
            }
        }

        stage('Lint / Format Check') {
            steps {
                // Optional: install dotnet-format for code style checks
                sh 'dotnet tool install -g dotnet-format || true'
                sh 'dotnet format --verify-no-changes'
            }
        }
    }

    post {
        success {
            echo 'Build and tests passed!'
        }
        failure {
            echo 'Something failed, check Jenkins logs!'
        }
    }
}
