## Proposed Architecture

![](https://lh3.googleusercontent.com/pw/ACtC-3c-uYlbUPHzn6eJqCAV_jQNYf0CPwbmSckAJ1zYKzlWKCEISUKQpDvW9Z1NH5EUgHE8RDGlF6fuw_lEH2HBAEnPX-Mpcg4BqquYTbemKFDxWKSph1FfTsBt1RLbB0B6fVPf2XK7cWRKK8inUxUhyDI=w1101-h575-no)

### Issue with the current architecture :worried:
Currently it is possible to run multiple **WebClient** instances but there is only one **HTML5Server** and **Worker** is running.
In future if any modification need to be done for any of the worker or server, there has be a way to run older versions of worker/server with the relevant WebClient instance.

### Solution :relaxed:
So the solution will be, running multiple versions of worker, server and webclient instances. Each new version will have their own WebClient, HTML5Server and Worker.

Current deployment script(`deploy.sh`) and deployment files don't support this architecture (which is in branch `version`). Few modification need to be done to get this up and running. Both devops projects and CMS application have changes.

Partially completed deployment settings for development environment can be found in branch [`multiversion`](https://github.com/CompareNetworks/imsmart-webclient-devops/tree/multiversion) which is used to run multiple worker and server versions.

:computer: **Deployment Settings**
* Currently there is only one docker environment variable file for worker and server which named `serverworker.env`. This file has authentication and other details for all the tenants which get applied to worker and server.
* For each webclient version there is a `.env` file with the relevant version tag name.
* The change which has to be is, move relevant tenant details into the `<tag>.env` file along with the webclient variables and maintain a separate and single `.env` file for server, worker and webclient for each version. And also, since worker is listen to main SQS queue for html5 assests we have to configure multiple queues for each version. (This change has to be align with the CMS settings for that particular tenants)
Ex : 
Assume that there is new version tag called 1.0.80.51 . So we create a new .env called `1.0.80.51.env` and add all the webclient, worker and server related variables into that file. Change the **SQS Settings** which is configured from the CMS. Then we can start the instances of webclient, worker and server by providing 1.0.80.51.env as the environment file. End of the deployment there should be 3 new containers running as `webclientapp_1_0_80_51`, `html5server_1_0_80_51` and `webclientworker_1_0_80_51`.

* Even the containers are up and running we have to add the relevant routing into the `web.conf` of the particular environment to navigate to html5 assets. In the `web.conf` there is only one upstream for **html5server** because of current architecture . Add multiple upstreams for each new server and change the routing accordingly. Finally reload proxy configurtion.

:computer: **CMS**