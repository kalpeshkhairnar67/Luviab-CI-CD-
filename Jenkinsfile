pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '10'))
    timeout(time: 90, unit: 'MINUTES')
  }

  environment {
    DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Test backend') {
      steps {
        sh '''
          set -eu
          NET="laviab-ci-$BUILD_NUMBER"
          DB="$NET-db"
          RUNNER="$NET-test"

          cleanup() {
            docker rm -f -v "$RUNNER" "$DB" >/dev/null 2>&1 || true
            docker network rm "$NET" >/dev/null 2>&1 || true
          }
          trap cleanup EXIT

          # Throwaway database; it never touches the production volume.
          docker network create "$NET"
          docker run -d --name "$DB" --network "$NET" \\
            -e MYSQL_ROOT_PASSWORD=ci-only -e MYSQL_DATABASE=laviab_test mysql:8.4

          tries=0
          until docker exec "$DB" mysqladmin ping -h127.0.0.1 -uroot -pci-only --silent; do
            tries=$((tries + 1))
            [ "$tries" -lt 60 ] || { docker logs "$DB"; exit 1; }
            sleep 2
          done

          # docker cp instead of a volume mount, so this also works if Jenkins runs in a container.
          docker create --name "$RUNNER" --network "$NET" -w /workspace \\
            -e DB_URL="jdbc:mysql://$DB:3306/laviab_test?useSSL=false&allowPublicKeyRetrieval=true" \\
            -e DB_USERNAME=root -e DB_PASSWORD=ci-only \\
            -e JWT_SECRET=Y2ktb25seS1zZWNyZXQtbm90LWZvci1wcm9kdWN0aW9uLTAxMjM0NTY3ODk= \\
            -e JWT_EXPIRATION_MS=28800000 \\
            maven:3.9.9-eclipse-temurin-21 mvn -B test
          docker cp backend/. "$RUNNER":/workspace
          docker start -a "$RUNNER"
        '''
      }
    }

    stage('Build, Push and Deploy') {
      steps {
        withCredentials([file(credentialsId: 'laviab-env', variable: 'LAVIAB_ENV_FILE')]) {
          sh '''
            set -eu
            cp "$LAVIAB_ENV_FILE" .env.production
            chmod 600 .env.production
            export DOCKERHUB_USER="$DOCKERHUB_CREDENTIALS_USR"
            export IMAGE_TAG="$BUILD_NUMBER"

            cleanup() {
              rm -f .env.production
              docker logout || true
            }
            trap cleanup EXIT

            echo "$DOCKERHUB_CREDENTIALS_PSW" | docker login --username "$DOCKERHUB_CREDENTIALS_USR" --password-stdin

            docker compose --env-file .env.production build
            docker compose --env-file .env.production push

            # Update containers in place. Named MySQL and uploads volumes are preserved.
            docker compose --env-file .env.production up -d --remove-orphans
            docker compose --env-file .env.production ps
          '''
        }
      }
    }
  }

  post {
    success {
      echo 'Laviab deployment completed.'
    }
    failure {
      echo 'Pipeline failed. Check the stage logs before retrying.'
    }
  }
}
