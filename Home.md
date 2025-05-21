Welcome to the classdevops wiki!

# Git and GitHub
![image](https://github.com/user-attachments/assets/7a5e5299-089f-4f85-9fb1-33fb42584ad1)

### Jenkins server setup in Linux:
![image](https://github.com/user-attachments/assets/0941df4e-55d7-435c-b0aa-f1163505257a)
![image](https://github.com/user-attachments/assets/945f9dde-cf3f-4c73-81cd-d47134c16d9d)

### Jenkins server setup in Windows:
1. Install IIS
1. Windows firewall off
3.	Install Java 17
4.	Install Git
5.	Install Jenkins
6.	Open localhost:8080
7.	Setup Jenkins with vm’s public ip
8.	Manage jenins > Tool > Git. Set proper path for git.exe
9.	In azure portal, create inbound network rule for port 8080
10.	Open <public ip>:8080 on outside

# Automated build configuration
1.	Create new item > proj1
2.	Go to proj1 > Configure > Triggers > Check “GitHub hook trigger for GITScm polling”
3.	Go to github web
4.	Settings > Webhooks > add webhook
5.	Payload URL > http://<jenkins-server-ip>:8080/github-webhook/
6.	Push new files in git
7.	There should be an auto build in Jenkins

# Pipeline configuration
1.	Create a pipeline project in new item
2.	In pipeline script, add the stages skeleton from hello template
3.	Build
4.	In stages, there will be stages with steps

[Pipeline-Script-for-Linux](https://github.com/ksarkar-devops/classdevops/wiki/Pipeline-Script-for-Linux)

