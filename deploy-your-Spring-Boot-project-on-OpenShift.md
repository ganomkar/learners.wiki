Given your setup with a Spring Boot Docker project using Gradle for builds, Jenkins for continuous integration, Kubernetes, and OpenShift on AWS, here is a detailed guide to deploy your Spring Boot project on OpenShift as a pod using Jenkins. We'll assume the Jenkin library is providing additional pipeline utilities.

### Prerequisites

1. **Jenkins**: Installed and running.
2. **OpenShift**: Cluster set up and accessible.
3. **Docker**: Installed on the Jenkins server (or agents) to build Docker images.
4. **Git Repository**: Contains the source code of your Spring Boot application.
5. **Jenkinsfile**: Defined in Groovy with the use of the `roi-jenkins` library.
6. **OpenShift CLI (`oc`)**: Installed on the Jenkins server.

### Steps

#### 1. Install Jenkins Plugins

Ensure you have the necessary plugins installed:
- Kubernetes plugin
- OpenShift Client Plugin
- Docker Pipeline Plugin
- Git Plugin

#### 2. Configure Jenkins

- **Add credentials** for your Git repository.
- **Add Docker registry credentials**.
- **Add OpenShift API token** as a secret text credential.

#### 3. Create a Jenkinsfile

This `Jenkinsfile` will define the pipeline stages for your build and deployment process. Here’s an example using Groovy and assuming the `roi-jenkins` library is providing some custom steps.

```groovy
@Library('roi-jenkins') _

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
                            
                            openshift.tag("${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${env.BUILD_ID}", "${imageStreamName}:latest")

                            def dcExists = openshift.selector("dc", appName).exists()
                            if (!dcExists) {
                                openshift.newApp("${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${env.BUILD_ID}", "--name=${appName}")
                            } else {
                                openshift.set("image", "dc/${appName}", "${appName}=${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${env.BUILD_ID}")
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

### Detailed Explanation

1. **Pipeline Block**: Defines the pipeline and stages.
2. **Agent**: Specifies that the pipeline can run on any available agent.
3. **Environment**: Sets environment variables for the Docker image, registry, and OpenShift project details.
4. **Stages**:
   - **Clone Repository**: Checks out the source code from the Git repository.
   - **Build Gradle Project**: Runs the Gradle build (`./gradlew clean build`).
   - **Build Docker Image**: Builds the Docker image for the Spring Boot application.
   - **Push Docker Image**: Pushes the Docker image to the Docker registry.
   - **Deploy to OpenShift**: Deploys the Docker image to OpenShift.
     - **openshift.withCluster**: Connects to the OpenShift cluster.
     - **openshift.withProject**: Switches to the specified OpenShift project.
     - **openshift.tag**: Tags the Docker image.
     - **openshift.newApp**: Creates a new application if it doesn’t exist.
     - **openshift.set**: Updates the deployment configuration if the app exists.
     - **openshift.selector**: Manages the deployment rollout.

### Summary

This setup will enable you to automate the deployment of your Spring Boot Docker project on OpenShift using Jenkins. The Jenkins pipeline defined in the `Jenkinsfile` will handle cloning the source code, building the Docker image, pushing it to the Docker registry, and deploying it as a pod on OpenShift. Ensure that your Jenkins server and agents have the necessary permissions and credentials configured correctly for both Docker and OpenShift.