pipeline {
    agent any

    environment {
        VENV = 'venv'
    }

    stages {
        stage('Create Virtualenv') {
            steps {
                sh 'python3 -m venv $VENV'
            }
        }
        stage('Install Dependencies') {
            steps {
                sh '. $VENV/bin/activate && pip install -r requirements.txt'
            }
        }
        stage('Run Tests') {
            steps {
                sh '. $VENV/bin/activate && pytest'
            }
        }
        stage('Build Wheel') {
            steps {
                sh '. $VENV/bin/activate && python setup.py bdist_wheel'
            }
        }
    }

    post {
        always {
            echo "Pipeline execution completed"
        }
    }
}

