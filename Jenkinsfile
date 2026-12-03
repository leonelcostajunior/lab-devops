pipeline {
  agent any

  environment {
    IMAGE_NAME = "lab-devops-app"
    IMAGE_TAG = "${BUILD_NUMBER}"
    KIND_CLUSTER = "lab-cicd"
  }

  stages {
    stage("Build Docker Image") {
      steps {
        sh """
          docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${IMAGE_NAME}:latest .
        """
      }
    }

    stage("Load Image into Kind") {
      steps {
        sh """
          kind load docker-image ${IMAGE_NAME}:${IMAGE_TAG} --name ${KIND_CLUSTER}
        """
      }
    }

    stage("Deploy to Kubernetes") {
      steps {
        sh """
          kubectl apply -f k8s/deployment.yaml
          kubectl set image deployment/lab-devops-app lab-devops-app=${IMAGE_NAME}:${IMAGE_TAG}
          kubectl rollout status deployment/lab-devops-app --timeout=120s
        """
      }
    }
  }
}
