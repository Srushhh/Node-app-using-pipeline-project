## NODE APP USING PIPELINE

### INTRODUCTION
 This project involves developing a Node.js application and automating its build, test, and deployment processes using a Jenkins pipeline. Jenkins serves as the CI/CD automation server, enabling smooth integration of code changes, running automated tests, and deploying updates efficiently.

### WHY WE USE JENKINS PIPELINE
 We use a Jenkins pipeline to build a Node.js app because it automates the entire development-to-deployment process, ensuring speed, consistency, and reliability.

 Automation of Repetitive Tasks – Builds, tests, and deployments happen automatically without manual intervention.

 Continuous Integration (CI) – Every code change is automatically tested and merged, reducing integration issues.

 Continuous Delivery/Deployment (CD) – Enables quick and reliable delivery of application updates to production.

### OBJECTIVE
 To develop and deploy a Node.js application using a Jenkins pipeline that automates the build, test, and deployment processes, ensuring faster delivery, improved code quality, and consistent releases with minimal manual intervention.

### STEPS TO BUILD NODE.JS APP USING JENKINS PIPELINE

### STEP-1: We already setup jenkins server

![project screenshot](./images/ss1-jenkins%20server.png)

### STEP-2: Launch EC2 instance for Node-app

* Go to AWS interfece and click on 'Launch Instance'
    
    * Give name -> node-app
    * select AMI -> ubuntu
    * Select key pair -> jenkins.pem 

       (Select same key-pair which we give to jenkins server)
    * Select Security group -> Select security group same as we give to jenkins server
    
       (select security group as per our project need)

    * Click on launch instance


![project screenshot](./images/ss1-%20launching%20instance.png)

* Go to node-app security-group and add port no. 3000 and 22

![project screenshot](./images/ss2-%20adding%20security%20group.png)


### SREP-3: We have to install node , npm , pm2 in node-app server manually

* Change Hostname - 

    * command - 'sudo hostnamectl hostname node-app'

![project screenshot](./images/ss3-changing%20hostname.png)

* Install nodejs-

    * command - 'sudo apt-get install nodejs -y'

![project screenshot](./images/ss4-nodejs%20installation.png)

* Check version of nodejs -

    * command - 'node -v'

![project screenshot](./images/ss5-nodejs%20version%20check.png)


* Install npm -

    * command - 'sudo apt-get install npm -y'

![project screenshot](./images/ss6-npm%20installation.png)

* Check version of npm

    * command - 'npm -v'

![project screenshot](./images/ss7-npm%20version%20check.png)

* Install pm2 -

    * command - 'sudo npm install -g pm2'

![project screenshot](./images/ss8-pm2%20installation.png)

* Check version of pm2 -

    * command - 'pm2 -v'

![project screenshot](./images/ss9-pm2%20version%20check.png)


### STEP-4: Take our private key from local machine to jenkins server

* command -> scp -i jenkins.pem jenkins.pem ubuntu@3.3.3.3:/home/ubuntu

* We store private key in jenkins server because jenkins act as client and client initiate request 

![project screenshot](./images/ss10-scp%20private%20key.png)

* check inside jenkins server private IP is stored 

![project screenshot](./images/ss11-check%20private%20key%20in%20jenkins%20server.png)


### STEP-5: We have to install three plugins 
1. Pipeline
2. SSH-agent
3. Github

* Go to jenkins interface 
    * Click on setting 
    * Click on plugins
    * Click on available plugins
    * Search 'pipeline'
    * Click on install
    * After installation click on restart jenkins
![project screenshot](./images/ss12-pipeline%20plugin%20installation.png)

    * Search 'ssh-agent'
    * Click on install
    * After installation click on restart jenkins
![project screenshot](./images/ss13-ssh%20agent%20plugin%20installation.png)

    * Search 'github'
    * Click on install
    * After installation click on restart jenkins
     ![project screenshot](./images/ss14-github%20plugin%20installation.png)


### STEP-6: Create Job for node-app

* Go to jenkins interfece
    * Click on 'New Item'
    * Give name -> 'node-app-deployment'
    * Select 'Pipeline'
    * Click on 'ok'

![project screenshot](./images/ss15-creatinf%20job%20using%20pipeline.png)

    * Select 'github webhook'

    ![project screenshot](./images/ss16-check%20github%20hook%20for%20automation%20in%20process%20of%20creating%20job.png)

    * Click on 'save'

    ![project screenshot](./images/ss17-successfully%20job%20created.png)


### STEP-7: Create , Update and push jenkinsfile on github

* command -> 'git add .'
* command -> 'git commit -m "added jenkinsfile"'
* command -> git push

![project screenshot](./images/ss18-update%20and%20push%20file%20to%20github.png)


### STEP-8 : Configure node-app-deployment Job

* Go to jenkins interface and click on node-app-deployment job
* Click on 'Configure'

![project screenshot](./images/ss19-configuration%20of%20job.png)

* Select 'SCM'
* Click on 'Git'
* Paste URL of node-app-deployment
* Branch -> main
* Click on 'save'

![project screenshot](./images/ss20-process%20of%20config.png)

### STEP-9 : Click On Build Now

![project screenshot](./images/ss21-build%20successful.png)

* Go to browser 
*Type public ip of node-app and port no. 3000 and see nodejs page

![project screenshot](./images/ss22-nodejs%20page.png)


### STEP-10 : Add Webhook for automation

* Go to github 
    * Click on 'repository'
    * Click on 'Webhook'
    * Click on 'add webhook'
    * Type URL - http://jenkins server public ip:8080/github-webhook/
    * Click on 'Add webhook'

![project screenshot](./images/ss23-created%20webhook.png)

### STEP-11 : Do changes in jenkins file 

* Go to Jenkinsfile 
* Do some changes 

![project screenshot](./images/ss24-do%20changes.png)


* Check changes is automatically done without clicking on build now

![project screenshot](./images/ss25-using%20webhook%20changes%20are%20done.png)































