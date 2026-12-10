pipeline {
  agent any
  environment {
    IMAGE = 'bentleyhub/jenkins-web:latest'   // replace with your Docker Hub username, lowercase
  }
  stages {
    stage('Docker Build') {
      steps {
        sh 'docker build -t $IMAGE .'
      }
    }
    stage('Docker Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'Docker', passwordVariable: 'dockerPassword', usernameVariable: 'dockerUser')]) {
          sh 'echo "$dockerPassword" | docker login -u "$dockerUser" --password-stdin'
          sh 'docker push $IMAGE'
        }
      }
    }
  }
}