# Jenkins Pipelines 🔨

> CI/CD con Jenkins: pipelines declarativos y scripted.

---

## Declarative Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent any
    
    environment {
        DOCKER_REGISTRY = 'registry.example.com'
        APP_NAME = 'myapp'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Test') {
            steps {
                sh 'pip install -r requirements.txt'
                sh 'pytest tests/ --junitxml=reports/test-results.xml'
            }
            post {
                always {
                    junit 'reports/test-results.xml'
                }
            }
        }
        
        stage('Build') {
            steps {
                sh "docker build -t ${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} ."
            }
        }
        
        stage('Deploy Staging') {
            when { branch 'develop' }
            steps {
                sh "docker push ${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER}"
                sh "kubectl set image deployment/${APP_NAME} ${APP_NAME}=${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} -n staging"
            }
        }
        
        stage('Deploy Production') {
            when { branch 'main' }
            input { message "Deploy to production?" }
            steps {
                sh "kubectl set image deployment/${APP_NAME} ${APP_NAME}=${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} -n production"
            }
        }
    }
    
    post {
        success { slackSend color: 'good', message: "Build ${BUILD_NUMBER} passed" }
        failure { slackSend color: 'danger', message: "Build ${BUILD_NUMBER} failed" }
    }
}
```

---

## Conceptos Relacionados

- [[Harness CI/CD]] - Harness alternativa
- [[Docker Multi-Stage Builds]] - Docker
- [[Kubernetes Deployments]] - K8s deploys

---

*"Jenkins: the OG of CI/CD."*
