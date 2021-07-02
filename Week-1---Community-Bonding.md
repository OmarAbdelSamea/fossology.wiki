## Meeting 0
### Organizer
- Vasudev Maduri
### Attendees
- Gaurav Mishra
- Omar AbdelSamea
### Outcomes
- Gaurav shared an example project from Kubernetes wiki that uses PHP.
- At this time the best start would be discovering the agents, scheduler and how they communicate.
- Discussed the current Dockerfile implementation and how it's compared to the source install.
- Before creating the new Dcokerfiles. A separate Dockerfile should be created for libraries and all libraries installation should be removed from all Dockerfiles.
- For now the testing will be on Omar AbdelSamea (Me) local Machine.
### Links
- [Kubernetes PHP example](https://kubernetes.io/docs/tutorials/stateless-application/guestbook/)
- [FOSSology job schedular wiki](https://github.com/fossology/fossology/wiki/Job-Scheduler)

## All Agents mentioned in wiki
- unpack
- ununpack
- adj2nest
- license analysis
- buckets
- engine-shell
- pkgmetagetta
- sqlagent
- fo_notify
- copyright
- mimetype
- nomos
- pkgagent
- delagent
- wgetagent
- debug
- monk
- monkbulk
- ojo
- decider
- deciderjob
- readmeoss
- unifiedreport
- reuser
- spdx2
- reportimport
- softwareheritage
- spasht

## Confirmed Agents from mentors
- adj2nest
- buckets
- copyright
- decider
- deciderjob
- delagent
- mimetype
- monk
- monkbulk
- nomos
- ojo
- pkgagent
- readmeoss
- reportimport
- reuser
- softwareheritage
- spasht
- spdx2
- unifiedreport
- ununpack
- wgetagent

## Agents Dependancy
- adj2nest
   - ununpack
- decider
   - nomos
   - monk
   - ojo
   - monkbulk
- deciderjob
   - monkbulk
- reuser
   - nomos
   - monk
   - ojo (if required)

## Possible implementation for separating packages
- Creating a volume for packages
- Write a Dockerfile for packages installations
- building and running the image after mounting the parent folder of packages installations to the volume so all of the packages would be installed in the volume
- in docker-compose volume will be mounted to all of the machines


**This implementation was tested using two nodeJs applications sharing one volume containing all the node modules** 