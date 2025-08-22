pipeline {
  agent any

  stages {
    stage('Clone Repo') {
      steps {
        echo 'Cloning the repo...'
        checkout scm
      }
    }

    stage('Install Dependencies') {
      steps {
        sh 'pip install -r requirements.txt'
      }
    }

    stage('Deploy') {
      steps {
        echo 'Deploy step goes here...'
      }
    }
  }
}

