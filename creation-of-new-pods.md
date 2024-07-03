In OpenShift, each deployment (or rollout) typically results in the creation of new pods. Here’s a detailed explanation of what happens during each deployment and how it relates to pod creation:

### Deployment Process in OpenShift

1. **Initial Deployment**:
   - When you deploy your application for the first time using `oc new-app` or a similar command, OpenShift creates a DeploymentConfig (DC) and the initial set of pods.
   - These pods are created based on the image specified during the deployment.

2. **Subsequent Deployments**:
   - When you update the application (e.g., by pushing a new Docker image and updating the DeploymentConfig), OpenShift will trigger a new deployment.
   - A new deployment involves creating a new ReplicaSet (or ReplicationController) with the updated configuration and image.
   - New pods are created according to the new ReplicaSet, and the old pods are gradually terminated as the new ones become ready.

### Continuous Deployment via Jenkins

When you deploy an updated application through Jenkins, the pipeline stages interact with OpenShift to ensure new pods are created for each new deployment. Here’s how it works in the Jenkins pipeline:

### Jenkinsfile Example

```groovy
pipeline {
    agent any

    environment {
        REGISTRY_CREDENTIALS_ID = 'docker-registry-credentials'
        DOCKER_IMAGE = 'my-spring-boot-app'
        DOCKER_REGISTRY = 'my-docker-registry'
        OPENSHIFT_PROJECT = 'my-openshift-project'
        OPENSHIFT_SERVER = 'https://openshift.example.com:8443'
        OPENSHIFT_CREDENTIALS = 'openshift-token'
    }

    stages {
        stage('Clone Repository') {
            steps {
                checkout scm
            }
        }
        stage('Build Gradle Project') {
            steps {
                sh './gradlew clean build'
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${env.BUILD_ID}")
                }
            }
        }
        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://your-docker-registry', "${REGISTRY_CREDENTIALS_ID}") {
                        docker.image("${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${env.BUILD_ID}").push()
                    }
                }
            }
        }
        stage('Deploy to OpenShift') {
            steps {
                script {
                    openshift.withCluster("${OPENSHIFT_SERVER}", "${OPENSHIFT_CREDENTIALS}") {
                        openshift.withProject("${OPENSHIFT_PROJECT}") {
                            def appName = "spring-boot-app"
                            def imageStreamName = "spring-boot-app"
                            def imageStreamTag = "${DOCKER_IMAGE}:${env.BUILD_ID}"
                            
                            // Tag the built image for OpenShift
                            openshift.tag("${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${env.BUILD_ID}", "${imageStreamName}:latest")

                            def dcExists = openshift.selector("dc", appName).exists()
                            if (!dcExists) {
                                // Create a new application in OpenShift, which creates the DeploymentConfig
                                // This DeploymentConfig will create pods based on the image
                                openshift.newApp("${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${env.BUILD_ID}", "--name=${appName}")
                            } else {
                                // Update the existing DeploymentConfig with the new image
                                openshift.set("image", "dc/${appName}", "${appName}=${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${env.BUILD_ID}")
                                // Trigger a new rollout to create new pods with the updated image
                                openshift.selector("dc", appName).rollout().latest()
                            }
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
        }
    }
}
```

### Explanation

1. **Initial Deployment (`openshift.newApp`)**:
   - When there is no existing DeploymentConfig, `openshift.newApp` creates it along with the initial pods.

2. **Subsequent Deployments (`openshift.set image` and `rollout latest`)**:
   - For subsequent deployments, `openshift.set image` updates the DeploymentConfig to use the new Docker image.
   - `openshift.selector("dc", appName).rollout().latest()` triggers a new rollout, which involves creating new pods based on the updated configuration.

### Summary

In OpenShift, each deployment typically results in the creation of new pods. The Jenkins pipeline automates this process by updating the DeploymentConfig and triggering new rollouts, ensuring that new pods are created for each deployment. This approach allows for seamless updates and minimal downtime, as new pods are created and old ones are terminated in a controlled manner.