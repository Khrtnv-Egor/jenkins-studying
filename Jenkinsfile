pipeline {
  agent any
  stages {
    stage('Variables Demo') {
      steps {
	script {
	  def appName = "MyApplication"
	  def port = 8080
	  def isProduction = false
	  echo "$appName"
	  echo "$port"
	  echo "$isProduction"
	}	  
      }
    }
    stage('String Operations') {
      steps {
	script {
	  def message = "Jenkins Pipeline Tutorial"
	  echo "${message.length()}"
	  echo "${message.toUpperCase()}"
	  echo "${message.toLowerCase()}"
	  def new_message = "${message.replace('Tutorial', 'Course')}"
	  echo "$message"
	  echo "$new_message"
	}
      }
    }
    stage('Build Version') {
      steps{
	script {
	  def major = '1'
	  def minor = '0'
	  env.APP_VERSION = "$major" + "." + "$minor" + "." + "$env.BUILD_NUMBER"
	  echo "Application version: $env.APP_VERSION"
	}
      }
    }
    stage ("Display Version") {
      steps {
	script {
	  echo "Using version $env.APP_VERSION"
	  def imageName = "myapp:1.0.X"
	  echo "Docker image would be: $imageName"
	}
      }
    }
    stage ("Jenkins Info") {
      steps {
	script {
	  echo "Beuatiful output: $env.BUILD_NUMBER"
	  echo "Two: $env.BUILD_ID"
	  echo "FREE: $env.JOB_NAME"
	  echo "$env.WORKSPACE"
	  echo "$env.BUILD_URL"
	}
      }
    }
    stage('Generate Config') {
    steps {
        script {
            def config = """
app:
  name: ${env.APP_VERSION}
  port: 8080

build:
  number: ${env.BUILD_NUMBER}
  date: ${new Date()}
"""
            echo "Generated config:"
            echo config

            writeFile file: 'config.yaml', text: config
            sh 'cat config.yaml'
        }
    }
}
  }
} 

