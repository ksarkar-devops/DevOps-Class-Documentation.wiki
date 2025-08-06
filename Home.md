Welcome to the classdevops wiki!

# Git and GitHub
![image](https://github.com/user-attachments/assets/7a5e5299-089f-4f85-9fb1-33fb42584ad1)

### Jenkins server setup in Linux
![image](https://github.com/user-attachments/assets/0941df4e-55d7-435c-b0aa-f1163505257a)
![image](https://github.com/user-attachments/assets/945f9dde-cf3f-4c73-81cd-d47134c16d9d)

### Jenkins server setup in Windows
1. Install IIS
1. Windows firewall off
3.	Install Java 17
4.	Install Git
5.	Install Jenkins
6.	Open localhost:8080
7.	Setup Jenkins with vm’s public ip
8.	Manage jenins > Tool > Git. Set proper path for git.exe
9.	In azure portal, create inbound network rule for port 8080
10.	Open [public ip]:8080 on outside

# Automated build configuration
1.	Create new item > proj1
2.	Go to proj1 > Configure > Triggers > Check “GitHub hook trigger for GITScm polling”
3.	Go to github web
4.	Settings > Webhooks > add webhook
5.	Payload URL > http://[jenkins-server-ip]:8080/github-webhook/
6.	Push new files in git
7.	There should be an auto build in Jenkins

# Pipeline configuration
1.	Create a pipeline project in new item
2.	In pipeline script, add the stages skeleton from hello template
3.	Build
4.	In stages, there will be stages with steps

[Pipeline-Script-for-Linux](/ksarkar-devops/DevOps-Class-Documentation/blob/main/Pipeline%20Script%20for%20Linux.groovy)

[Pipeline-Script-for-Windows](/ksarkar-devops/DevOps-Class-Documentation/blob/main/Pipeline%20Script%20for%20Windows.groovy)

# Java project installation in Jenkins server
1.	Manage Jenkins > Plugins > Available Plugins > Serach ‘Maven’ > Install ‘Maven Integration’
2.	Manage Jenkins > Tools > Maven installations > Add Maven > Type a project name and save

# Docker Installation
  ```
  apt-get update
  curl -fsSL https://get.docker.com -o get-docker.sh
  sh get-docker.sh
  ```

### To access jenkins to run sudo commands
```
nano /etc/sudoers
jenkins ALL=(ALL) NOPASSWD: ALL
```

Ctrl+o > save

Ctrl+x > exit

# Maven project CI create
(same as normal project creation)

### In the post-step of configure, add a post-build step and add below commands
```
cd /var/lib/jenkins/workspace/[project-name]
sudo docker build -t [image-name] .
sudo docker images
sudo docker rmi [image-name]
```

# Docker image customization
### nginx project customization in docker
1.	Install docker
2.	https://hub.docker.com/_/nginx
      ```
      docker pull nginx
      docker run -p 80:80 nginx
      ```
3.	Open public ip of the server.

### Custom project customization in docker
1.	Fork and clone this repo: `https://github.com/devclass1/classwebsite`
2.	Build docker image
3.	Run docker
      ```
      docker run -p 80:80 [image-name]
      ```

# Azure Container Registry (ACR)
1. Create a container registry.
2. Enable `admin` in access keys.
3. Push to docker
      ```
      docker login [acr-server]
      docker tag [image-name] [acr-server]/[repo-name]:[tag]
      docker push [acr-server]/[repo-name]:[tag]
      ```
4. Check in the repo in ACR.

# AKS

## Deploy image from container registry to AKS cluster

### Create AKS cluster
1. Change node
1. Select any one availability zone
1. Select d2s series
1. Node number: 1-2
1. Update and create

### Deployment
1. Connect to the aks-cluster through the shell
1. Check nodes:
      ```
      kubectl get nodes
      ```

3. Create deployment script yml file: [nginx-Image-Deployment-Script](/ksarkar-devops/DevOps-Class-Documentation/blob/main/nginx.yml) (1-19 lines)
      ```
      nano nginx.yml
      ```
4. Deploy:
      ```
      kubectl apply -f nginx.yml
      ```
5. The output will be the deployment container name

6. Check pods:
      ```
      kubectl get pods
      ```
7. Check the description of the deployment:
      ```
      kubectl describe [deployment-container-name]
      ```
# Terraform

[Terraform Tutorial for Beginners](https://azuretraining.in/terraform-tutorial-for-beginners/)

[Terraform Github sample repo](https://github.com/devclass1/terraform-azure-devops-class/)

## Lab 1 - VNet Creation & Peering

Create 2 VPC HO (172.16.0.0/16) and Branch (172.20.0.0).

Create one subnet in each network as HO_subnet (172.16.10.0/24) and Branch_subnet (172.20.10.0/24).

Create peering between two networks.

[ANSWER](https://github.com/ksarkar-devops/DevOps-Class-Documentation/blob/main/terraform-lab-1.tf)

## Lab 2 - VM Creation

[ANSWER](https://github.com/ksarkar-devops/DevOps-Class-Documentation/blob/main/terraform-lab-2-vm-creation.tf)

## Lab 3 - Combine Lab 1 & 2

Create 2 VPC HO (172.16.0.0/16) and Branch (172.20.0.0).

Create one subnet in each network as HO_subnet (172.16.10.0/24) and Branch_subnet (172.20.10.0/24).

Create peering between two networks.

Create 1 VM under each VNet. Try to SSH with one VM's private id inside one VM.

[ANSWER](https://github.com/ksarkar-devops/DevOps-Class-Documentation/blob/main/terraform-lab-3.tf)

## Lab 4

Create a storage account and a blob container, and make that container public.

Create a file share.

Create a static website.

[ANSWER](https://github.com/ksarkar-devops/DevOps-Class-Documentation/blob/main/terraform-lab-4.tf)

# Azure DevOps

```
kubectl get svc
```
### Create a web app

![image](https://github.com/user-attachments/assets/481fba5d-1def-4186-8cfd-aab285318556)

https://github.com/ksarkar-devops/dotnetapp-ks

# Deploy through Azure DevOps release pipeline in server hosted application
### Manual Deployment and Hosting
* Create a Windows VM
* Install IIS with the .NET Framework 3.5 feature
* Install [dotnet hosting 9](https://dotnet.microsoft.com/permalink/dotnetcore-current-windows-runtime-bundle-installer)
* Install .NET SDK 9
* Clone or paste .net application in the D drive folder
* publish with `dotnet publish --configuration Release`
* Copy the release contents (`wwwroot` folder and outside contents) and paste it in `web2` folder.
* Host `web2` in IIS

### Auto deployment through pipeline
* Create a deployment group
* Copy the script and paste in the server's Windows PowerShell in admin mode
* Press Enter all the time 
* Now the agent is added