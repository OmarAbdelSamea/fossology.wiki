# Week 2
## Meeting 0
### Organizer
- Gaurav Mishra

### Attendees
- Anupam Ghosh
- Klaus Gmeinwieser
- Vasudev Maduri
- Kaushlendra Singh
- Shreya Pratap
- Omar AbdelSamea

### Outcomes
- This [approach](https://github.com/OmarAbdelSamea/fossology/wiki/Week-1#possible-implementation-for-separating-packages) won't satisfy our needs
- The idea of creating a separate Dockerfile for dependencies installation will be replaced with including only the needed dependencies in each agent Dockerfile.
- Using Debian packages would help in separating the dependencies.


## Meeting 1
### Organizer
- Gaurav Mishra

### Attendees
- Anupam Ghosh
- Vasudev Maduri
- Omar AbdelSamea

### Outcomes
- Identifying Database and types of storage needed for FOSSology will be shifted to another week.
- For week2 Creating a Dockerfile for three agents will be the main task.

## Agents Dependancies Debian Pckages
- monkbulk
  - deciderjob
- decider
  - deciderjob
- readmos
  - copyright
- softwareheritage
  - ununpack
  - wgetagent

## End of the week results
### Used approach to separate agents and dependencies 
- As discussed in Meeting 0 in week 2 Debian packages are used to install the agents and it's dependencies in the container
### Dockerfile implementation 
#### Base image
- Using `fo-debuild` script Dockerfile.pkg simply install all dependencies need for the script and runs `fo-debuild --no-tar` that creates folder packages that contains all FOSSology debian packages the base image will have the name _fossology:packages_

#### Multistage build
- Using _fossology:packages_ as base image in agents Dockerfile only the needed packages are copied and installed.
#### Agents Dockerfile 
- Base Image
  - [packages](https://github.com/OmarAbdelSamea/fossology/blob/week2/Seperating-Agents/Dockerfiles/Dockerfile.pkg)
- This approach initially tested with four agent 
  - [ununpack](https://github.com/OmarAbdelSamea/fossology/blob/week2/Seperating-Agents/Dockerfiles/Dockerfile.ununpack)
  - [copyright](https://github.com/OmarAbdelSamea/fossology/blob/week2/Seperating-Agents/Dockerfiles/Dockerfile.copyright) 
  - [nomos](https://github.com/OmarAbdelSamea/fossology/blob/week2/Seperating-Agents/Dockerfiles/Dockerfile.nomos)
  - [pkgagent](https://github.com/OmarAbdelSamea/fossology/blob/week2/Seperating-Agents/Dockerfiles/Dockerfile.pkgagent)
#### web and scheduler
- These Dockerfiles are only a concept
  - [web](https://github.com/OmarAbdelSamea/fossology/blob/week2/Seperating-Agents/Dockerfiles/Dockerfile.web)
  - [scheduler](https://github.com/OmarAbdelSamea/fossology/blob/week2/Seperating-Agents/Dockerfiles/Dockerfile.scheduler)

### Possible improvements 
- fossology:packages image could be implemented with multistage build to reduce it's size