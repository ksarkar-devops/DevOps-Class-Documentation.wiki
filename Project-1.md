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
5. Open 8080 port
6. Get password
      ```
      cat /var/lib/jenkins/secrets/initialAdminPassword
      ```
7. Add Jenkins User to docker Group
      ```
      sudo usermod -aG docker jenkins
      ```
8. Restart Jenkins
      ```
      sudo systemctl restart jenkins
      ```

### 2. Setup pipeline project in Jenkins
1. Pipeline script: [pipeline script for project 1.js](https://github.com/ksarkar-devops/DevOps-Class-Documentation/blob/main/pipeline%20script%20for%20project%201.js)
2. Github project URL: `https://github.com/ksarkar-devops/spring-boot-hello-world.git`
2. Jenkins Project Name: `DeployJavaProject`
3. ACR server name: `ksarkar23987`
