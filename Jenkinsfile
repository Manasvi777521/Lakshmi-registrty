pipeline{
  agent any
  environment{
    REGISTRY="localhost:5000"
    IMAGE_NAME="student-demo-app"
  }
  stages{
    stage('1.checkout scm'){
      steps{
        checkout scm
      }
    }
    stage('2. appliaction build and test'){
      steps{
        echo "Verfying python synatx...."
        bat '"C:\\Users\\manasvi\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m py_compile app.py'
      }
    }
    stage('3. docker build and test'){
      steps{
        echo "building image tagged with build..."
        bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
      }
    }
    stage('4.push'){
      steps{
        echo "pushing image to local registry"
        bat "docker push  ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        bat "docker push  ${REGISTRY}/${IMAGE_NAME}:latest"
      }
    }
  }
  post{
    success{
      echo "ci pipeline success!image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} added to registry"
    }
  }
}
