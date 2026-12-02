pipeline {
  agent any
  options { timestamps() }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Install')  { steps { sh 'npm ci' } }
    stage('Test')     { steps { sh 'npm test' } }
    stage('Run & Verify') {
      steps {
        sh '''
          nohup node app.js > app.log 2>&1 &
          echo $! > app.pid
          sleep 3
          curl -f http://localhost:3000/health
        '''
      }
    }
  }
  post {
    always {
      sh 'kill $(cat app.pid) || true'
      archiveArtifacts artifacts: 'app.log', allowEmptyArchive: true
    }
  }
}