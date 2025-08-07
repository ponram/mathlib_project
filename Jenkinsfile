pipeline {
    agent any

    stages {
        stage('Setup Python Environment') {
            steps {
                sh 'python3 -m venv venv'
                sh './venv/bin/pip install --upgrade pip'
                sh './venv/bin/pip install -r requirements.txt'
            }
        }

        stage('Build Wheel') {
            steps {
                sh './venv/bin/python setup.py bdist_wheel'
            }
        }

        stage('Run Unit Tests') {
            steps {
                sh './venv/bin/python -m pytest tests'
            }
        }
    }
}

