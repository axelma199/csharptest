pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Checkout your Git repo
                git 'https://github.com/yourusername/CSharpApp.git'
            }
        }

        stage('Restore') {
            steps {
                // Restore NuGet packages
                bat 'dotnet restore'
            }
        }

        stage('Build') {
            steps {
                // Build solution in Debug mode
                bat 'dotnet build --configuration Debug'
            }
        }

        stage('Test') {
            steps {
                // Run all unit tests
                bat 'dotnet test --no-build --verbosity normal'
            }
        }

        stage('Run App') {
            steps {
                // Run your main .cs project (console app)
                // Replace CSharpApp/CSharpApp.csproj with your path
                bat 'dotnet run --project CSharpApp/CSharpApp.csproj'
            }
        }

        stage('Lint / Format Check') {
            steps {
                // Optional: check code formatting
                bat 'dotnet tool install -g dotnet-format || echo Already installed'
                bat 'dotnet format --verify-no-changes'
            }
        }
    }

    post {
        success {
            echo '✅ Build, tests, and run completed successfully!'
        }
        failure {
            echo '❌ Something failed! Check the logs.'
        }
    }
}
