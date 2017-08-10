
# CI/CD PIPELINE - draft
Continuous Integration and Continuous Delivery  
Jenkins  automatically trigger build. Automatically build image.
Docker  containers to run images  

https://codefresh.io/blog/java_docker_pipeline/  

Base Docker image: Ubuntu? OpenJDK *.war  
Java application server:  

## Possible Tools for CI/CD Pipeline
GitHub  code repository  
Jenkins automation server    
Docker containers  
  
### Alternatives

For code:  SourceForge https://sourceforge.net/ . Bitbucket, https://bitbucket.org/ .  
https://en.wikipedia.org/wiki/Comparison_of_source_code_hosting_facilities  

AWS has vast set of tools: CodePipeline,  ElasticBeanstalk  
https://aws.amazon.com/getting-started/projects/set-up-ci-cd-pipeline/
  
Travis for automation  https://travis-ci.org/  
Or Bamboo as CI and build server (charged/free trial), https://www.atlassian.com/software/bamboo .  

## Docker
https://docs.docker.com/engine/docker-overview/  

-Container loosely isolated environment to run  


https://stackify.com/top-continuous-integration-tools/

### Install Docker on Ubuntu Option A

First if you like to check if Docker is already installed.  
`sudo apt-cache policy docker`  
If installation is needed update package database and maybe upgrade the system.  
`sudo apt-get update`  
`#sudo apt-get upgrade`  
The command to install Docker from where updated database points.   
`sudo apt-get install docker`  
You might want to remove remove snap, that is not needed anymore  
`sudo apt-autoremove`  
To get `docker` command  
`sudo apt-get instal docker.io`  
For `docker -v` my machine gives 1.12..6, build 78d1802  

To avoid using sudo command when running docker, add your user name to docker group. This is only needed if group docker does not already exists.  
`#sudo groupadd docker`   
`sudo adduser myuser docker`  
Now test that installation is properly done:  
`docker run hello-world`  
Now you can write a Dockerfile.  

### Install Docker on Ubuntu Option B
As an alternative you can install newest version, Docker CE following the instructions from:
http://docks.docker.com/engine/installation/linux/docker-ce/ubuntu/  

Set up the latest Docker repository. First get the repository keys:  
`$ sudo apt-get update`
`wget https://download.docker.com/linux/ubuntu/gpg`  
`sudo apt-key add gpg`  
Optionally you can check the repository key by  
`sudo apt-key fingerprint 0EBFCD88`  
And add the repository to apt list.  
`echo "deb [arch=amd64] https://download.docker.com/linux/ubuntu xenial stable" | sudo tee -a /etc/apt/sources.list.d/docker.list`  
Update the repository list:   
`sudo apt-get update`
List the alternative versions:  
`sudo apt-cache policy docker-ce`   
And finally install latest stable release of Docker CE and test:   
`sudo apt-get install docker-ce`  
`sudo docker run hello-world`



But remember to install all components consistently according to the newest version.  
The future is open? https://www.theregister.co.uk/2017/04/21/docker_renames_open_source_code_moby/  
http://www.tekniikkatalous.fi/kumppaniblogit/digia/dockergate-konttimaailmassa-kuohuu-6646366  

### Install docker-compose

`sudo -i`                   #To install with root rights  
`apt install curl`          #if curl is not installed  
``curl -L https://github.com/docker/compose/releases/download/1.12.0/docker-compose-`uname -s`-`uname -m` > usr/local/bin/docker-compose``  
`chmod +x /usr/local/bin/docker-compose`  
`exit`                      #To restore user privileges  

### Docker for AWS
--------------
https://www.docker.com/docker-aws

## Jenkins

Build deployment processes   
Can be used to automate a project.
It can build projects, run tests, detect bugs, analyse code , deploy project.
Continuous Deployment can be achieved in Jenkins using **Deploy to container** -plugin too.   
Jenkins has evolved to take care of complete CI/CD pipeline and Chef integration is no more needed.    

### Key Features:

Jenkins works as a standalone CI server, or you can turn it into a continuous delivery platform for virtually any of your projects
Pre-built packages for Unix, Windows, and OS X ensures an easy installation process
A web interface that can be used to quickly configure your server
Custom plugins for build and source code management, administrative tasks, user interface, and platforms
Deployable across a network of machines, improving performance of builds and tests
Large community with leading software brands involved in development

## GitHub
GitHub is  a web service that is widely used among software developers. In this project we can use it as a source code repository.
GitHub contains webhooks that are events. These events can be used to tell our CI server that new code has be 

https://github.com/  
https://developer.github.com/webhooks/  

## Chef ?

Writing automation scripts for admin tasks or applying policies on windows or Linux machines   
the main aim of Chef is to provide an automated environment for how your infrastructure is managed, deployed, and configured — 

### Key Features:

In-build development kit with a set of tools to automate your code infrastructure
Transfer your apps among cloud locations with ease
Multi-manageable capabilities for managing cloud and physical servers
Host your server API with Chef to provide a hardened layer of uptime guarantee


## Puppet
------
Maksullinen
Free trial
