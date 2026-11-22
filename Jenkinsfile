// Jenkinsfile
// Мой первый пайплайн

pipeline {
  agent none
  stages {
    stage('Check Agent') {
      agent any
      steps {
        echo 'Running on agent...'
        sh 'hostname'
        sh 'echo $WORKSPACE'
	sh 'echo $NODE_NAME'
      }
    }
    stage('Build Info') {
      agent any
      steps {
        echo 'Build information...'
	sh 'echo $BUILD_NUMBER'
	sh 'echo $BUILD_ID'
	sh 'echo $BUILD_URL'
      }
    }
  }
} 
