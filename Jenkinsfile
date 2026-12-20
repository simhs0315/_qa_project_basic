pipeline {
    agent any

    environment {
        PATH = "C:\\Python;C:\\Python\\Scripts;C:\\Program Files\\nodejs;C:\\Users\\tlago\\AppData\\Roaming\\npm;${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Environment') {
            steps {
                bat 'python --version'
                bat 'node --version'
                bat 'npm --version'
                bat 'newman --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Web UI Test') {
            steps {
                bat 'python -m pytest pytest_pom_tests/test_pytest_cart_pom.py -v'
            }
        }

        stage('API Test') {
            steps {
                bat 'newman run "api_tests/JSONPlaceholder API Test.postman_collection.json"'
            }
        }

        stage('Verify CI Failure Detection') {
            steps {
             bat 'exit /b 1'
            }
}
    }
}