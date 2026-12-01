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
          docker run -d --name kanban -p 80:8080 --restart unless-stopped $IMAGE:$TAG
        '''
        script { env.DEPLOYED = 'true' }
      }
    }

    stage('Health Check & Validation') {
      steps {
        sh '''
           echo "== 1. Container running =="
           RUNNING=$(docker inspect -f '{{.State.Running}}' kanban)
           if [ "$RUNNING" != "true" ]; then
             echo "Container is not running"; docker logs kanban; exit 1
           fi
           docker ps --filter name=kanban

           echo "== 2. Docker HEALTHCHECK status =="
           STATUS="starting"
           for i in $(seq 1 20); do
             STATUS=$(docker inspect -f '{{.State.Health.Status}}' kanban)
             echo "Health: $STATUS"
             if [ "$STATUS" = "healthy" ]; then break; fi
             if [ "$STATUS" = "unhealthy" ]; then docker logs kanban; exit 1; fi
             sleep 3
           done
           if [ "$STATUS" != "healthy" ]; then echo "Never became healthy"; exit 1; fi

           echo "== 3. HTTP endpoint =="
           CODE=$(curl -s -o /tmp/resp.html -w '%{http_code}' http://localhost:80)
           echo "HTTP status: $CODE"
           if [ "$CODE" != "200" ]; then exit 1; fi
           grep -qi 'id="root"' /tmp/resp.html || { echo "Expected content missing"; exit 1; }
           echo "All checks passed"
         '''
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
              docker run -d --name kanban -p 80:8080 --restart unless-stopped "$PREV"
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