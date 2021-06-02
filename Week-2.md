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