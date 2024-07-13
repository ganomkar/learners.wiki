The steps to use a Spring Boot code from GitHub in your CI/CD pipeline setup using Jenkins and OpenShift on AWS. 

### 1. Setting Up OpenShift on AWS

Since setting up a full-fledged OpenShift cluster on AWS using ROSA can be costly, we'll use a more cost-effective alternative like OpenShift 4.x using Kubernetes on EC2 instances. This won't be a managed OpenShift service but will allow you to work with OpenShift-like features on AWS.

#### Steps to Set Up OpenShift 4.x on AWS EC2:

1. **Launch EC2 Instances**:
   - **Instance Type**: Use t2.medium or t3.medium (better for Kubernetes/OpenShift components) for the master and worker nodes.
   - **Operating System**: Choose Ubuntu 20.04 LTS or Amazon Linux 2.
   - **Spot Instances**: Request Spot Instances to reduce costs.

2. **Prepare Instances**:
   - Install Docker:
     ```bash
     sudo apt-get update
     sudo apt-get install -y docker.io
     sudo systemctl start docker
     sudo systemctl enable docker
     ```

3. **Install Kubernetes**:
   - Set up Kubernetes following the [official Kubernetes documentation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/).

4. **Deploy OKD (OpenShift Origin)**:
   - OKD is the community distribution of Kubernetes that powers Red Hat OpenShift. Follow the [OKD installation guide](https://github.com/openshift/okd).

### 2. Setting Up Jenkins on AWS

#### Steps to Set Up Jenkins:

1. **Launch a Jenkins EC2 Instance**:
   - **Instance Type**: Use t2.micro (Free Tier eligible).
   - **Operating System**: Choose Amazon Linux 2 or Ubuntu 20.04 LTS.
   - **Spot Instance**: Request Spot Instances to reduce costs.

2. **Install Jenkins**:
   - Connect to your EC2 instance via SSH.
   - Run the following commands to install Jenkins:
     ```bash
     sudo yum update -y
     sudo amazon-linux-extras install java-openjdk11 -y
     sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat/jenkins.repo
     sudo rpm --import https://pkg.jenkins.io/redhat/jenkins.io.key
     sudo yum install jenkins -y
     sudo systemctl start jenkins
     sudo systemctl enable jenkins
     ```

3. **Access Jenkins**:
   - Open port 8080 in your security group to access Jenkins from your browser.
   - Retrieve the initial admin password:
     ```bash
     sudo cat /var/lib/jenkins/secrets/initialAdminPassword
     ```
   - Open Jenkins in your browser: `http://<your-ec2-public-ip>:8080`

### 3. Deploying Spring Boot Application from GitHub

#### Steps to Set Up CI/CD Pipeline:

1. **Install OpenShift CLI on Jenkins Instance**:
   - SSH into the Jenkins instance.
   - Download and install the OpenShift CLI:
     ```bash
     wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable/openshift-client-linux.tar.gz
     tar -xvf openshift-client-linux.tar.gz
     sudo mv oc /usr/local/bin/
     sudo mv kubectl /usr/local/bin/
     ```

2. **Configure Jenkins Pipeline**:

   **Jenkins Pipeline Script**:
   ```groovy
   pipeline {
       agent any
       stages {
           stage('Clone Repository') {
               steps {
                   git 'https://github.com/<your-username>/<your-repo>.git'
               }
           }
           stage('Build') {
               steps {
                   script {
                       // Build Spring Boot application
                       sh 'mvn clean install'
                   }
               }
           }
           stage('Build Docker Image') {
               steps {
                   script {
                       // Build Docker image
                       sh 'docker build -t spring-boot-app:latest .'
                   }
               }
           }
           stage('Push Docker Image to OpenShift Registry') {
               steps {
                   script {
                       // Log in to OpenShift
                       sh 'oc login -u developer -p developer --server=https://api.crc.testing:6443'
                       // Tag and push Docker image to OpenShift registry
                       sh '''
                       docker tag spring-boot-app:latest default-route-openshift-image-registry.apps-crc.testing/default/spring-boot-app:latest
                       docker push default-route-openshift-image-registry.apps-crc.testing/default/spring-boot-app:latest
                       '''
                   }
               }
           }
           stage('Deploy to OpenShift') {
               steps {
                   script {
                       // Deploy to OpenShift
                       sh '''
                       oc new-app default/spring-boot-app:latest
                       oc expose svc/spring-boot-app
                       '''
                   }
               }
           }
       }
   }
   ```

### Cost Management Tips:

1. **Spot Instance Interruption**: Be aware that Spot Instances can be interrupted. Ensure you save your work frequently and consider using persistent volumes for any critical data.
2. **Monitor Usage**: Use AWS Cost Explorer to monitor your usage and ensure you stay within your budget.
3. **Shutdown Instances When Not in Use**: Stop your EC2 instances when you are not actively using them to save costs.

### Summary

By using Spot Instances on AWS, you can significantly reduce costs while setting up Jenkins and OpenShift for learning purposes. This approach leverages the cost-saving benefits of Spot Instances while providing a robust environment to gain hands-on experience. Using a combination of these methods ensures you can learn and experiment with OpenShift, Jenkins, and Spring Boot deployments within a reasonable budget.