# Create a DevOps pipeline with Jenkins, ACR and AKS for a Java project

### 1. **Setup jenkins** ([Official Link](https://www.jenkins.io/doc/book/installing/linux/))
1. Install Java in server
      ```
      sudo apt update
      sudo apt install fontconfig openjdk-21-jre
      java -version
      ```
2. Install Jenkins in server
      ```
      sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
        https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
      echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
        https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
        /etc/apt/sources.list.d/jenkins.list > /dev/null
      sudo apt-get update
      sudo apt-get install jenkins
      ```
3. Install Maven in server
      ```
      sudo apt update
      sudo apt install maven -y
      ```
4. Install Docker in server
      ```
      apt-get update
      curl -fsSL https://get.docker.com -o get-docker.sh
      sh get-docker.sh
      ```
5. Add Jenkins to docker Group
      ```
      sudo usermod -aG docker jenkins
      ```
6. Restart Jenkins
      ```
      sudo systemctl restart jenkins
      ```
7. Open 8080 port
8. Get password
      ```
      cat /var/lib/jenkins/secrets/initialAdminPassword
      ```

### 2. Username and Password create for Docker login to ACR
1. Go to `Manage Jenkins` > `Credentials` > `System` > `Global credentials (unrestricted)`
2. Add credentials
3. Id = `acr-login`
4. Add username and password from ACR admin credentials

### 3. Set up a pipeline project in Jenkins
1. Pipeline script: [pipeline script for project 1.groovy](https://github.com/ksarkar-devops/DevOps-Class-Documentation/blob/main/pipeline%20script%20for%20project%201.groovy)
2. Github project URL: `https://github.com/ksarkar-devops/spring-boot-hello-world.git`
2. Jenkins Project Name: `DeployJavaProject`
3. ACR server name: `ksarkar23987`
4. AKS name: `kube-cluster`

### 4. AKS Setup
1. Install `Azure CLI` in the server
      ```
      curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
      ```
2. Install `kubectl` in the server
      ```
      curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
      chmod +x kubectl
      sudo mv kubectl /usr/local/bin/
      kubectl version --client
      ```
3. Create `Managed Identity` for the Jenkins server
4. Add the `Managed Identity` in `Access Control` of AKS Cluster as `Azure Kubernetes Service Cluster User Role`
5. Run `az login`
6. Attach ACR to AKS for `ACRPull` request
      ```
      az aks update \
        --name kube-cluster \
        --resource-group rg \
        --attach-acr ksarkar23987
      ```
7. Delete pod, if deployment is unsuccessful
      ```
      kubectl delete pods -l app=java-app -n default
      ```

> [!TIP]
> If you want to use `yml` script for AKS deployment, here is the Jenkins pipeline file: [pipeline script for project 1 with yml deployment script.groovy](https://github.com/ksarkar-devops/DevOps-Class-Documentation/blob/main/pipeline%20script%20for%20project%201%20with%20yml%20deployment%20script.groovy) and deployment script: [AKSDeployment.yml](https://github.com/ksarkar-devops/spring-boot-hello-world/blob/main/AKSDeployment.yml)

> [!TIP]
> `ACR Login` step can be done by the following step, with `AcrPush` permission of the Jenkins server to be added to the ACR:
      
      
      stage('ACR Login') {
            steps {
				sh 'az login --identity'
				sh 'az acr login --name ${ACR_NAME}'
            }
        }
      