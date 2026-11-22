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
    stage('System Details') {
      agent any
      steps {
	sh 'uname -a'
	sh 'whoami'
	sh 'pwd'
 	sh 'ls -la'
	echo 'Memory check skipped'
	sh 'date'
      }
    }
  }
} 
