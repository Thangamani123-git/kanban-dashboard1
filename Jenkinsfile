pipeline {
  agent any

  environment {
    IMAGE = "thangamani30488/kanban"
    PROXY_DIR = "/var/lib/jenkins/kanban-proxy"
  }

  stages {
    stage('Checkout Source2') {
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

    stage('Blue-Green Deploy2') {
      steps {
        sh '''
          docker network inspect kanban-net >/dev/null 2>&1 || docker network create kanban-net
          mkdir -p $PROXY_DIR
          CONF=$PROXY_DIR/default.conf

          write_conf() {
            { echo "server {"; echo " listen 80;"; echo " location / { proxy_pass http://kanban-$1:8080; }"; echo "}"; } > "$CONF"
          }

          OLD=none
          [ -f $PROXY_DIR/active ] && OLD=$(cat $PROXY_DIR/active)
          if [ "$OLD" = "blue" ]; then NEW=green; else NEW=blue; fi
          echo "Active: $OLD -> New: $NEW"

          docker rm -f kanban-$NEW || true
          docker run -d --name kanban-$NEW --network kanban-net \
            --memory=256m --memory-swap=256m --cpus=0.5 --restart unless-stopped $IMAGE:$TAG

          echo "== Waiting for new container to be healthy =="
          S=starting
          for i in $(seq 1 20); do
            S=$(docker inspect -f '{{.State.Health.Status}}' kanban-$NEW)
            echo "Health: $S"
            [ "$S" = "healthy" ] && break
            sleep 3
          done
          if [ "$S" != "healthy" ]; then
            echo "New container unhealthy - old version keeps serving"
            docker logs kanban-$NEW
            docker rm -f kanban-$NEW
            exit 1
          fi

          echo "== Switching traffic to $NEW =="
          write_conf $NEW
          if docker ps --format '{{.Names}}' | grep -qx kanban-proxy; then
            docker exec kanban-proxy nginx -s reload
          else
            docker rm -f kanban || true
            docker rm -f kanban-proxy || true
            docker run -d --name kanban-proxy --network kanban-net -p 80:80 \
              -v $CONF:/etc/nginx/conf.d/default.conf:ro --restart unless-stopped nginx:alpine
            sleep 3
          fi

          if ! curl -fs http://localhost:80 > /dev/null; then
            echo "Verification through proxy FAILED - switching back"
            if [ "$OLD" != "none" ]; then write_conf $OLD; docker exec kanban-proxy nginx -s reload; fi
            docker rm -f kanban-$NEW
            exit 1
          fi

          echo $NEW > $PROXY_DIR/active
          if [ "$OLD" != "none" ]; then docker rm -f kanban-$OLD || true; fi
          echo "Deployed $IMAGE:$TAG on $NEW"
        '''
      }
    }

    stage('Validate2') {
      steps {
        sh '''
          docker ps
          CODE=$(curl -s -o /tmp/resp.html -w '%{http_code}' http://localhost:80)
          echo "HTTP status: $CODE"
          [ "$CODE" = "200" ] || exit 1
          grep -qi 'id="root"' /tmp/resp.html || { echo "Expected content missing"; exit 1; }
          echo "All checks passed"
        '''
      }
    }
  }

  post {
    success { echo "Deployment SUCCESS: ${IMAGE}:${TAG}" }
    failure { echo "Deployment FAILED - previous version left running" }
    always { sh 'docker logout || true' }
  }
}
