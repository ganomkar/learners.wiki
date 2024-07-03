In the provided Jenkins pipeline, the pod creation is implicitly handled by OpenShift when you create or update the DeploymentConfig or use `oc new-app`. Here’s a more explicit breakdown of how the pod is created:

1. **Creating an OpenShift DeploymentConfig**:
   When you use the `oc new-app` command or update the DeploymentConfig with `oc set image`, OpenShift will automatically handle the creation of pods based on the DeploymentConfig. This is where the actual pod creation happens.

2. **Jenkins Pipeline**:
   The pipeline uses OpenShift CLI commands to interact with OpenShift and manage the application deployment.

### Step-by-Step Breakdown

Here’s the refined Jenkinsfile with detailed comments to show where the pod creation is handled:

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

1. **openshift.tag**:
   - Tags the Docker image so it can be used by OpenShift.

2. **openshift.newApp**:
   - If the DeploymentConfig (dc) does not exist, this command creates a new application.
   - This command creates the DeploymentConfig, which in turn creates pods based on the specified image.
   - OpenShift automatically handles the creation of the necessary resources (like pods) when a new application is created.

3. **openshift.set("image", "dc/${appName}", "${appName}=${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${env.BUILD_ID}")**:
   - Updates the DeploymentConfig to use the new image.

4. **openshift.selector("dc", appName).rollout().latest()**:
   - Triggers a new rollout, which creates new pods based on the updated DeploymentConfig.

### Summary

In this pipeline, the creation and management of pods are handled by OpenShift through the DeploymentConfig. The Jenkins pipeline interacts with OpenShift to create or update the DeploymentConfig, which in turn ensures the pods are created and managed correctly. The commands `openshift.newApp` and `openshift.set image` are key to this process, as they handle the deployment and updating of the application, leading to the creation of pods.