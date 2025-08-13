pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Set up Python venv') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                    pip install pytest
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    . venv/bin/activate
                    # Run tests directly from the source without building/installing a package
                    pytest --maxfail=1 --disable-warnings -q
                '''
            }
        }
    }

    post {
        always {
            junit '**/test-results/*.xml' // Optional if using pytest-junitxml
            cleanWs()
        }
    }
}
