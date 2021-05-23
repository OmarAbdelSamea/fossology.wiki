## Meeting 0
### Orgnizer
- Vasudev Maduri
### Attendees
- Gaurav Mishra
- Omar AbdelSamea
### Outcomes
- Gaurav shared an example project from kubernets wiki that uses PHP.
- At this time the best start would be discovering the agents, scheduler and how they communicate.
- Discussed the current Dockerfile implementation and how it's compared to the source install.
- Before creating the new Dcokerfiles. A separate Dockerfile should be created for libraries and all libraries installation should be removed from all Dockerfiles.
- For now the testing will be on Omar AbdelSamea (Me) local Machine.
### Links
- [Kubernetes PHP example](https://kubernetes.io/docs/tutorials/stateless-application/guestbook/)
- [FOSSology job schedular wiki](https://github.com/fossology/fossology/wiki/Job-Scheduler)

## Agents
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