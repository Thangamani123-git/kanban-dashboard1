pipeline {
  agent any

  environment {
    IMAGE = "thangamani30488/kanban"
    TAG = "${BUILD_NUMBER}"
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Docker Build') {
      steps { sh 'docker build -t $IMAGE:$TAG .' }
    }

    stage('Registry Login + Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'docker-registry-creds',
                                          usernameVariable: 'DH_USER',
                                          passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push $IMAGE:$TAG'
        }
      }
    }

    stage('Deploy') {
      steps {
        sh 'docker rm -f kanban || true'
        sh 'docker run -d --name kanban -p 80:8080 --restart unless-stopped $IMAGE:$TAG'
      }
    }

    stage('Verify') {
      steps {
        sh 'sleep 5'
        sh 'curl -f http://localhost:80'
      }
    }
  }

  post {
    always { sh 'docker logout || true' }
  }
}