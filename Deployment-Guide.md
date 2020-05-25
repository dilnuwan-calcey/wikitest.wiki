# Deployment Guide
## Webclient Architechture

![](https://lh3.googleusercontent.com/pw/ACtC-3d7AL4ylVW0qlmgwF1yg4SclxXICa1NZZCSOEZvdf4T233TapS3-TuFK3rMTsbL1_go0UAkVnYfjisIgVEMZmnGRAYAWvpdqaIGnG1Oh71mHbvK2iJOvibKEYaIyKGwlmDMCOk2AuXG4Ib-SudpE4o=w1014-h411-no)

The whole webclient deployment run inside a docker server which uses a AWS EC2 instance as the infrastructure.
There are 4 basic docker container types.

* NGINX Reverse Proxy
* HTML5 Background Worker
* HTML5 Web Server
* WebClient Ionic Application

### 1. NGINX Reverse Proxy
Here nginx has been used as a reverse proxy to re-route webclient, html5 assests related urls based on the organization code. At the same time it is used to seperate multiple webclient versions for different tenant. By default uses `port 80, 443` inside the docker.

### 3.HTML5 Background Worker
Runs as a background worker to extract html5 assets which then can be accessed by the HTML5 Web Server.

### 2.HTML5 Web Server
Runs as a simple web server to serve html files and enable communication using macs.js. Uses `port 4000` by default.

### 4.WebClient Ionic Application
Webclient can have multiple versions for different tenants. There can be any number of webclient instances running inside the docker (each container should have different versions).Each different version must use different port inside docker (ex : `5100`, `5200`, `5300`). By default there will be only one general version which works for all the tenants if there are no any specific versions.

## Deployment Configuration


## Deployment Steps
1. Log-in to the relevant <b>EC2</b> instance (development, staging, production,.. ) using <b>SSH</b>.
2. Log-in to the <b>AWS ECR</b> inside the vm to pull the docker images from private registry.
3. Navigate to `./projects/imsmart-webclient-devops` directory, which is the default directory path for cloned repository.
4. Pull new version changes from the remote repository (Do not push or change any configuration being inside the vm. Make all changes into the git repository and fetch the changes here).
5. Once everything is set, run the <b>deploy.sh</b> file inside the repository using `bash deploy.sh`.

