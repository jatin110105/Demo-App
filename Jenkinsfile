pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/jatin110105/Demo-App.git'
      }
    }
    stage('Build') {
      steps {
        sh 'node --version && npm --version'
        sh 'npm install'
      }
    }
  }
}