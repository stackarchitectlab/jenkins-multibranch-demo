pipeline {
    agent any

    environment {
        APP_NAME = "python-demo"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Branch Info') {
            steps {
                echo "Branch Name: ${env.BRANCH_NAME}"
                echo "PR ID: ${env.CHANGE_ID}"
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                python3 -m venv venv
                . venv/bin/activate
                pip install -r requirements.txt
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                . venv/bin/activate
                python -m unittest test_app.py
                '''
            }
        }

        stage('Package (Main Only)') {
            when {
                branch 'main'
            }
            steps {
                sh 'tar -cvf app.tar app.py'
            }
        }

        stage('PR Validation') {
            when {
                changeRequest()
            }
            steps {
                echo "Running Pull Request validation"
            }
        }
    }

    post {
        success {
            echo "Build Success"
        }
        failure {
            echo "Build Failed"
        }
    }
}
