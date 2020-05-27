## Webclient Architechture

![](https://lh3.googleusercontent.com/pw/ACtC-3dbn4iSW7OlxS-amPZoi5eZQWOeEFVpJ396Ccu9ChamQRBs13scljGm7POGL6NMZF4zoefsk3DnES2uiTiH8CPXWsf2fNxnPlDNvYE3yomq0YqJ2bgxxsyu9B-inybX54aNn-z6Z-DIUEkkJHSKL5o=w797-h368-no)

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
Webclient can have multiple versions for different tenants. There can be any number of webclient instances running inside the docker (each container should have different versions and different name). By default there will be only one general version which works for all the tenants if there are no any specific versions.

## Deployment Configuration
**NOTE &#x1F4D9; &#x1F4D9;** Use branch `version`

Before deploying a new version there are two places where configuration changes need to be done.

### Steps

1. Go to [`env\<your_environment>`](https://github.com/CompareNetworks/imsmart-webclient-devops/tree/version/env/development)  folder.
2. Add a new env file with the new tag name. (ex : 1.0.80.50.env)
3. Add `PORT=80` to the top as a environment variable.(You can add any other ionic app related environment variables after that, which will get applied into docker container)
4. If this deployment is related to a totally new tenant, add relevant worker and server configuration key/values into serverworker.env. Otherwise skip this step. 
5. Go to [`env\<your_environment>\conf.d`](https://github.com/CompareNetworks/imsmart-webclient-devops/tree/version/nginx/development/conf.d) folder.
6. Add a new webclient upstream and and routing condition into `web.conf` proxy configuration file.

Lets assume that the new tag is `1.0.80.50` and the tenant is `3m`.

upstream configuration
```sh
upstream webclientapp_1_0_80_50 {
    server webclientapp_1_0_80_50;
}
```

routing configuration
```sh
server {
    listen  443 ssl;
    server_name  3m-webclient.imsmartapp.com;

    ssl_certificate /etc/ssl/imsmart_imsmartapp.com.crt;
    ssl_certificate_key /etc/ssl/imsmart_imsmartapp.com.key;

    location / {
        proxy_pass http://webclientapp_1_0_80_50;
    }

    location ~/app/(?<urlpath>(.*)) {
        proxy_pass http://html5server/Html5Apps/$subdomain/$urlpath;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

server {
    listen  443 ssl;
    server_name  3m-webclient.comparenetworks.com;

    ssl_certificate /etc/ssl/imsmart_comparenetworks.com.crt;
    ssl_certificate_key /etc/ssl/imsmart_comparenetworks.com.key;

    location / {
        proxy_pass http://webclientapp_1_0_80_50;
    }

    location ~/app/(?<urlpath>(.*)) {
        proxy_pass http://html5server/Html5Apps/$subdomain/$urlpath;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
7. Once everything is done commit and push all the changes into the repo.

## Deployment Steps
1. Log-in to the relevant <b>EC2</b> instance (development, staging, production,.. ) using <b>SSH</b>.
2. Log-in to the <b>AWS ECR</b> inside the vm to pull the docker images from private registry.
3. Navigate to `./projects/imsmart-webclient-devops` directory, which is the default directory path for cloned repository.
4. Pull new version changes from the remote repository (Do not push or change any configuration being inside the vm. Make all changes into the git repository and fetch the changes here).
5. Once everything is set, run the <b>deploy.sh</b> file inside the repository using `bash deploy.sh`.
6. You will get prompt to select an option.

```sh
************ImSMART Webclient Version Deploy************
Select the option.
1. Update NGINX reverse proxy configuration
2. Deploy server and worker
3. Deploy Webclient Ionic App
Please enter your option :
```
Based on the selected option it will be prompted to enter further details.

**OPTION 1** - Update NGINX reverse proxy configuration

It will be prompted to enter 'Environment Name' here.(ex : development)
This option is used to reload and apply new proxy configuration which has been added into `web.conf` file into to the already running nginx container instance.
If the NGINX proxy is not running, this will create a new instance and apply the configuration.

![](https://lh3.googleusercontent.com/pw/ACtC-3eXlrj_BP0xw5PsDtiS4e0T9n9x_TiCFFbCCpYojNh0ZHQzLDeRIcX4YF6NTEUbdS7GIsrAWeo4drv9gP5IK-7144ROnR9ECrsQgC4l-z7MHWUqWB2wYFmBP2ZR_V5iAmdHnf9c8PmNJvzbjjOAz5k=w621-h247-no)

**OPTION 2** - Deploy server and worker

It will be prompted to enter 'Environment Name'and 'Tag' here.(ex : development)
If your option is 2, This will be used to start html5server and worker instances.

![](https://lh3.googleusercontent.com/pw/ACtC-3eiiR7KD6sPmiIb5OuJOeqG0zLu9jW7_1IncRE_Nb7xIhwFwPuH9x8VWZeWpwgDJbxWEj_-jU161VMUSVFVfcThd4bKnMsq3APBXAFCgWcG-z-ogdz6s-im2LV6MZSdQJRMf96iJog-XB1JE8La-os=w603-h320-no)

**OPTION 3** - Deploy Webclient Ionic App

It will be prompted to enter 'Environment Name'and 'Tag' here.(ex : development)
With this option you can start multiple Webclient container instances which runs different versions.
Run the `deploy.sh` file multiple times to deploy multiple versions by using different inputs.

![](https://lh3.googleusercontent.com/pw/ACtC-3erlW2yCFtqLBz7A62sX3oWbKgKkJFeDzWZCzXgy1svyZ3y3I2h88beZ6w0N8mrSAqu7ObadSDwnmV2Iwak0uWNSVK2BROnEYQLcK-pMqF-i6tmaj7pC67owQCpKGHmyEYgjxM-6JMk9VtFQm6Nj5Q=w636-h291-no)


**NOTE &#x1F4D8; &#x1F4D8;** With the current architecture you don't have to up multiple worker and server versions to run multiple webclient versions. Just start a single worker and server with a suitable tag which can work with new webclient versions.

&#x1F53C;&#x1F53C; End of the process, run a `docker ps` command and check whether all containers are running smoothly or use logs to check any failures. &#x1F53C;&#x1F53C;