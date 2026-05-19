pipeline {
  agent any

  environment {
    IMAGE_NAME = "myapp"
    REGISTRY   = "docker.io/kubes1598"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build') {
      steps {
        sh 'mvn clean package -DskipTests'
      }
    }

    stage('SAST — SonarQube') {
      steps {
        withSonarQubeEnv('sonarqube') {
          sh 'mvn sonar:sonar'
        }
        timeout(time: 5, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: true
        }
      }
    }

    stage('Docker Build') {
      steps {
        sh "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
      }
    }

    stage('Trivy — Container Scan') {
      steps {
        sh """
          trivy image \
            --exit-code 1 \
            --severity CRITICAL \
            --no-progress \
            ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}
        """
      }
    }

    stage('Push') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: 'docker-hub',
          usernameVariable: 'DOCKER_USER',
          passwordVariable: 'DOCKER_PASS'
        )]) {
          sh "docker login -u $DOCKER_USER -p $DOCKER_PASS"
          sh "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        }
      }
    }

    stage('Deploy — Kubernetes') {
      steps {
        sh """
          kubectl set image deployment/${IMAGE_NAME} \
            app=${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} \
            --record
          kubectl rollout status deployment/${IMAGE_NAME} --timeout=120s
        """
      }
    }

    stage('Smoke Test') {
      steps {
        sh """
          sleep 10
          curl -f http://\$(kubectl get svc ${IMAGE_NAME} -o jsonpath='{.status.loadBalancer.ingress[0].ip}')/health
        """
      }
    }
  }

  post {
    failure {
      echo "Pipeline failed — no deploy occurred."
    }
    success {
      echo "Deployed ${IMAGE_NAME}:${BUILD_NUMBER} successfully."
    }
  }
}
