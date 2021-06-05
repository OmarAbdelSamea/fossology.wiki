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
- [Dockerfiles](https://github.com/OmarAbdelSamea/fossology/wiki/Week-2#dockerfile-implementation) implemented in week 2 are confirmed by mentors.
- The scheduler container needs Database debian package to be installed along with common and scheduler packages.

## Meeting 1
### Organizer
- Gaurav Mishra

### Attendees
- Anupam Ghosh
- Vasudev Maduri
- Kaushlendra Singh
- Shreya Pratap
- Omar AbdelSamea

### Outcomes
- Gaurav explained FOSSology architecture and communication between UI, agents, scheduler, and database.
- Scheduler container needs postgresql to be installed inside the container.
- The Database installed inside scheduler container is necessary for the scheduler to be installed but will not be used as the main database.
- Another container will be used for the database using [postgresql](https://hub.docker.com/_/postgres) official docker image as a base image then the Database debian package will be installed to complete the configurations.
- For week 3 Omar AbdelSamea (Me) Will be working on completing the scheduler Dockerfile and create the Database Dockerfile.