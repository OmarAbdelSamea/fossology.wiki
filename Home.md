<h1 align="center"> 
Google Summer of Code '21
</h1>
<p align="center"><i>Making FOSSology architecture microservice friendly </i> </p>
<p align="center">
        <img src="https://user-images.githubusercontent.com/57943026/130320113-c0808f43-9ace-4e0a-9c37-405fd1375e5d.png" width="600">
</p>

# Table of Contents
1. [Microservice Architecture](#microservice-architecture)
2. [Improvements over old cluster install](#improvements-over-old-cluster-install)
3. [Separate agents](#separate-agents)
4. [Docker Images](#docker-images)
5. [Too many agents ... Too many services](#too-many-agents--too-many-services)
6. [Migrating configuration from local files to shared key-value pair storage](#migrating-configuration-from-local-files-to-shared-key-value-pair-storage)
7. [Available agents in microservice](#available-agents-in-microservice)
8. [List of Kubernetes manifests](#list-of-kubernetes-manifests)
9. [List of Dockerfiles](#list-of-dockerfiles)
10. [Pull Request](#pull-request)
11. [Known issues and drawbacks](#known-issues-and-drawbacks)
12. [Acknowledgments](#acknowledgments)
13. [Contact Information](#contact-information)

# Microservice Architecture
FOSSology is an open-source license compliance software system and toolkit. As a toolkit, we can run license, copyright, and export control scans from the command line, and as a system, it provides a database and web UI to give a compliance workflow.<br>
FOSSology is designed in a modular fashion but it certainly does not follow microservices architecture. If there is a change in an agent's logic, the whole source code has to be built again and installed. Whereas in microservices architecture, only this agent needs to be built and installed/deployed.
And that is what the project has accomplished. with the use of the latest cloud technologies like Docker and Kubernetes, FOSSology could be installed on cloud in a microservice way.
<p align="center">
        <img src="https://user-images.githubusercontent.com/57943026/130335684-95900703-5f84-4a21-9638-178103d4f129.gif" width="600">
</p>

# Improvements over old cluster install
- Modules are installed in containers instead of VMs which save space, time and allows to use all modern cloud technologies like Docker and Kubernetes and CI/CD tools like Jenkins, Travis CI and GitHub actions.
- The ability to install agents separately and install only required agents. the system identifies available agents and modify the scheduler configuration and UI accordingly
- Easy installation using Kubernetes, just with simple `kubectl` command. the cluster will be up and running in a couple of minutes vs the old install, which required creating VM for each module and establishing SSH communication between all machines, which would take a couple of hours. 
- Easy scaling in or out using Kubernetes services, any agent could be scaled up when need dynamically using some simple commands.
- Key-value pair storage `etcd` instead of conf files in every container. which will give one shared place for configurations data used by agents and scheduler and the change needs to be applied once vs in the old cluster install all conf files needs to get the same change inside each VM which would be a hectic process that requires some time.

# Separate agents 
All FOSSology installation methods require installing all agents, you can't update, delete or deploy a single agent you need to use all agents as a single module. and with more than 25 agents this would be a hectic process to update a single agent. 
With the new architecture, every agent is treated as a single module. only required agents could be installed which would save time and resources. With the use of Kubernetes, agents could be scaled in or out. With every agent added or deleted from the cluster no need to restart the scheduler, all configurations will be reloaded automatically.
FOSSology scheduler was designed to test the agent's host machine before spawning the agents and running the job, with the new architecture the scheduler is identifying the agent installed in the host and spawn each agent from its host.
<p align="center">
        <img src="https://user-images.githubusercontent.com/57943026/130335779-30ebb89c-2376-4347-8795-742c01b23e17.gif" width="600">
</p>

# Docker Images
To separate agents, fossology debian packages are used. using fossology `fo_debuild` command-line tool, FOSSology is packed into debian packages. after `fo_debuild` finishes building the packages and with the use of docker multistage build, only the packages are copied into the image binging down the image size from 1.5Gb to only 15Mb. this is the first dockerimage `fossology/packages` this is used as a base image and it contains all debian packages agents, scheduler, web, common etc..
```dockerfile
FROM debian:buster-slim as builder
LABEL maintainer="Fossology <fossology@fossology.org>"

...
...
...

RUN  ./utils/fo-debuild --no-sign --no-tar       

FROM scratch

WORKDIR /fossology_packages/fossology

COPY --from=builder /fossology_packages/fossology/packages /fossology_packages/fossology/packages
```
to create the other images scheduler, agent, web, etc.. `fossology/packages` is used as base image for a multistage build and the appropriate debian package is copied to the container along with `fossology-common` package which contains all the libraries.

```dockerfile
FROM fossology/packages:latest as builder
LABEL maintainer="Fossology <fossology@fossology.org>"

...
...
...

COPY --from=builder /fossology_packages/fossology/packages/fossology-common_*_amd64.deb .
COPY --from=builder /fossology_packages/fossology/packages/fossology-ununpack_*_amd64.deb .
```

# Too many agents ... Too many services 
To avoid using a service for each agent, which would be more than 25 services if all agents are installed, headless services are used, giving a single service that will handle all agents and give each agent a unique DNS.

<p align="center">
   <img src="https://user-images.githubusercontent.com/57943026/130365396-725993a5-5cdd-4471-924a-557bd1cec259.png" width="800">
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/57943026/130365368-d156185e-da98-44bc-8fa4-9797f08159c0.png" width="800">
</p>

# Migrating configuration from local files to shared key-value pair storage
For microservice architecture, each agent has its conf file inside its container. FOSSology hosts need to be hardcoded in the scheduler container before deployment. To solve this, all conf files are added to a key-value pair database. The selected DB system is [etcd](https://etcd.io/) for each new agent added, it interfaces with etcd using RESTful API. The agent will open its conf file and start making a proper PUT request to add configuration in etcd and the agent will add the host details.
<p align="center">
   <img src="https://user-images.githubusercontent.com/57943026/130365426-8408cc8e-1d5a-49c6-9f4b-817f582afd20.png" width="800">
</p>

# Available agents in microservice
- Ojo
- Copyright
- Ununpack
- Wget_agent
- Nomos
- Adj2nest

# List of Kubernetes manifests

|     Module      |                                          Manfists                                              |
|       ---       |                                           ---                                                  |
| Database        |  1. db-statefuleset <br> 2. db-nodeport <br> 3. db-presistentvolumeclaim <br> 4. db-secret     |
| Scheduler       |  1. scheudeler-deployment <br> 2. scheduler-cluterIP <br> 3. schedueler-presistentvolumeclaim <br> 4. scheduler-configmap |
| Etcd            |  1. etcd-deployment <br> 2. etcd-nodeport <br> 3. etcd-presistentvolumeclaim                   |
| Ojo             |  1. ojo-deployment                                                                             |
| Copyright       |  1. copyright-deployment                                                                       |
| Nomos           |  1. nomos-deployment                                                                           |
| Adj2nest        |  1. adj2nest-deployment                                                                        |
| Wget_agent      |  1. wgetagent-deployment                                                                       |
| Ununpack        |  1. ununpack-deployment                                                                        |
| Web             |  1. web-deployment <br> 2. web-loadbalancer                                                    |
| Agents Service  |  1. agents-headless                                                                            |


# List of Dockerfiles

|        Module       |        Dockerfile       |
|        ---          |            ---          |
| Packages base image |  Dockerfile.pkg         |
| Scheduler           |  Dockerfile.scheduler   |
| Ojo                 |  Dockerfile.ojo         |
| Copyright           |  Dockerfile.copyright   |
| Nomos               |  Dockerfile.nomos       |
| Adj2nest            |  Dockerfile.adj2nest    |
| Wget_agent          |  Dockerfile.wgetagent   |
| Ununpack            |  Dockerfile.ununpack    |
| Web                 |  Dockerfile.web         |

# Pull Request
- feat(core): Microservices Architecture [#2086](https://github.com/fossology/fossology/pull/2086)
- docs(microservices): Intro & reports weeks1 - 4 [#3](https://github.com/fossology/gsoc/pull/3)
- docs(microservice): added weekly reports 5 - 9 [#23](https://github.com/fossology/gsoc/pull/23)
- docs(microservices): Intro & reports weeks1 - 4 [#28](https://github.com/fossology/gsoc/pull/28)
# Known issues and drawbacks
- Although containers same a decent amount of space compared to VMs, but with separate agents more space is used as each agent has all libraries and dependencies installed in its container.
The old build system ununpack and adj2nest agent are in the same package, which leads to using the same image for both containers, but this issue is solved in the new build system developed in GSoC'21.
- Scheduler doesn't tolerate possible errors in configuration retrieved from etcd which would lead to some errors when there's missing data.
- If a new agent is added when etcd is not running the configuration won't be added which in return would make the scheduler not aware of this agent.
- fossy user has read write permissions on `/root/.kube` folder inside the scheduler container to be able to use kubectl commands from inside the container to communicate with the agents.

# Deliverbeles
| Tasks    | Completed     | Remarks    |
| :---:          |    :---:      |    :---:      |
| Dockerfile template     | ✔️ | Dockerfiles for all modules and 6 agents |
| Separating agents    | ✔️  | Separate container for each agent and Scheduler core code is modified to work with separate agents |
| Kubernetes Manfists | ✔️ | Kubernetes deployments, services, and pvcs are provided  |
| Kubernetes Config Maps and Secrets | ✔️ | Kubernetes config maps for env variables and secretes for database username and password |
| ETCD setup | ✔️ |ETCD Kubernetes deployments, service and pvc. Scheduler core code is modified to get data from etcd instead of conf files|
| Docker and Kubernetes test | ❌ | Will be provided upon confirmation from the community on the initial version of the project |

# Acknowledgments 
Google summer of code is the best experience I had in my college years till now. I have worked on large scale and industry grade projects with talented people who are devoting their time for the Open Source community.<br>
Special thanks for my mentors Gaurav Mishra, Michael C. Jaeger, Anupam Ghosh, Klaus Gmeinwieser and Vasudev Maduri. Thank you for the support not only in GSoC but even before, you helped me find my way into the Open Source community and achieve my goal of making a contribution that will make an impact.<br>
Also, I want to give a special thanks to my fellow student developers. You're so talented and hardworking, I learned from all of you and I'm glad that I had the opportunity to be part of this community.

# Contact Information
- [LinkedIn](https://www.linkedin.com/in/omarmohamed1999/)
- [GitHub](https://github.com/OmarAbdelSamea)
<br>

[![](https://img.shields.io/badge/Made%20With%20❤️%20By-OmarAbdelSamea-blue)](https://github.com/OmarAbdelSamea)  [![](https://img.shields.io/badge/Hello%20From-Egypt-red)](https://github.com/OmarAbdelSamea)
<p align="center">
   <img src="https://user-images.githubusercontent.com/57943026/130336315-b8be103d-b557-43de-bb57-9c0f52e74876.png" width="1000" />
</p>