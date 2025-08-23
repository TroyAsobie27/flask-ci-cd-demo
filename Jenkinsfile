pipeline {
    agent any

    environment {
        APP_NAME = "app:app"
        VENV_PATH = "${WORKSPACE}/venv"
    }

    stages {
        stage('Clone Repo') {
            steps {
                echo 'Cloning the repo...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv $VENV_PATH
                    . $VENV_PATH/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Run with Gunicorn') {
            steps {
                sh '''
                    . $VENV_PATH/bin/activate
                    gunicorn --bind 0.0.0.0:5000 $APP_NAME
                '''
            }
        }
    }
}

