Deploying a Spring Boot Docker project on OpenShift using Jenkins involves several steps, including setting up Jenkins, creating a Jenkins pipeline, configuring OpenShift, and deploying your Dockerized Spring Boot application. Here's a detailed guide:

### Prerequisites
1. **Jenkins**: Jenkins installed and running.
2. **OpenShift**: OpenShift cluster set up and accessible.
3. **Docker**: Docker installed on the Jenkins server (or agents) to build the Docker images.
4. **Git Repository**: Source code of your Spring Boot application stored in a Git repository.
5. **Jenkinsfile**: A Jenkinsfile in your repository to define the pipeline.

### Steps

#### 1. Set Up Jenkins

1. **Install Jenkins Plugins**:
   - Kubernetes plugin
   - OpenShift Client Plugin
   - Docker Pipeline Plugin
   - Git Plugin

2. **Configure Jenkins**:
   - Add credentials for your Git repository.
   - Add OpenShift API token as a secret text credential.

#### 2. Create Jenkins Pipeline

Create a `Jenkinsfile` in the root of your repository to define the pipeline stages. Here’s an example `Jenkinsfile`:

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
                git 'https://github.com/your-repo/spring-boot-app.git'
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
                            openshift.selector('dc', 'spring-boot-app').rollout().status()
                            openshift.tag("${DOCKER_REGISTRY}/${DOCKER_IMAGE}:${env.BUILD_ID}", 'spring-boot-app:latest')
                            openshift.selector('dc', 'spring-boot-app').rollout().latest()
                        }
                    }
                }
            }
        }
    }
}
```

#### 3. Configure OpenShift

1. **Create a New Project**:
   - Create a new project in OpenShift to host your application.
   - `oc new-project my-openshift-project`

2. **Create Deployment Configuration**:
   - Create a deployment configuration (DC) for your Spring Boot application if not already existing.

```yaml
apiVersion: v1
kind: DeploymentConfig
metadata:
  name: spring-boot-app
spec:
  replicas: 1
  selector:
    app: spring-boot-app
  template:
    metadata:
      labels:
        app: spring-boot-app
    spec:
      containers:
      - name: spring-boot-app
        image: your-docker-registry/spring-boot-app:latest
        ports:
        - containerPort: 8080
```

#### 4. Run the Jenkins Pipeline

1. **Create a New Jenkins Job**:
   - Create a new pipeline job in Jenkins.
   - Link it to your Git repository containing the `Jenkinsfile`.

2. **Build and Deploy**:
   - Run the Jenkins job to start the pipeline.
   - Jenkins will clone the repository, build the Docker image, push it to the registry, and deploy it to OpenShift.

### Summary

These steps will help you set up a Jenkins pipeline to deploy a Spring Boot Docker project on OpenShift. The pipeline will handle cloning the source code, building the Docker image, pushing it to a Docker registry, and deploying it to OpenShift. Ensure you have the necessary permissions and credentials configured correctly for both Jenkins and OpenShift.