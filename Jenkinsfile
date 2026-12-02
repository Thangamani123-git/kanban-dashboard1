pipeline {
  agent any

  environment {
    IMAGE = "thangamani30488/kanban"
  }

  stages {
    stage('Checkout Source') {
      steps {
        checkout scm
        script {
          env.GIT_SHA = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
          env.TAG = "${BUILD_NUMBER}-${env.GIT_SHA}"
        }
      }
    }

    stage('Docker Build + Tag') {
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

    stage('Deploy to EC2') {
      steps {
        sh '''
          docker inspect -f "{{.Config.Image}}" kanban > .prev_image 2>/dev/null || true
          docker rm -f kanban || true
          docker run -d --name kanban -p 80:8080 --memory=256m --memory-swap=256m --cpus=0.5 --restart unless-stopped $IMAGE:$TAG
        '''
        script { env.DEPLOYED = 'true' }
      }
    }

    stage('Health Check') {
      steps {
        sh '''
          for i in 1 2 3 4 5 6 7 8 9 10; do
            if curl -fs http://localhost:80 > /dev/null; then
              echo "Health check passed"; exit 0
            fi
            echo "Waiting for app... ($i)"; sleep 3
          done
          echo "Health check FAILED"; exit 1
        '''
      }
    }
  }

  post {
    success { echo "Deployment SUCCESS: $IMAGE:$TAG" }
    failure {
      echo "Deployment FAILED - rolling back"
      script {
        if (env.DEPLOYED == 'true' && fileExists('.prev_image')) {
          sh '''
            PREV=$(cat .prev_image)
            if [ -n "$PREV" ]; then
              docker rm -f kanban || true
              docker run -d --name kanban -p 80:8080 --memory=256m --memory-swap=256m --cpus=0.5 --restart unless-stopped "$PREV"
              echo "Rolled back to $PREV"
            else
              echo "No previous version to roll back to"
            fi
          '''
        }
      }
    }
    always { sh 'docker logout || true' }
  }
}