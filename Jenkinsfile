pipeline {
  agent any
  environment { APP_NAME = 'demo-app' }
  options { timestamps() }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Build')    { steps { sh 'npm install' } }
    stage('Test')     { steps { sh 'npm test' } }
    stage('Package')  { steps { sh 'tar -czf app.tar.gz app.js package.json' } }
    stage('Deploy')   { steps { echo "Deploying ${APP_NAME}..." } }
  }
  post {
    success { echo 'Pipeline succeeded' }
    failure { echo 'Pipeline failed' }
    always  { archiveArtifacts artifacts: 'app.tar.gz', allowEmptyArchive: true }
  }
}