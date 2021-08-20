## Whats next
- apply kubeconfig to fossy user in scheduler container
  currently fossy has rwx permissions for the `/root/.kube` dir to get kubecofig
- enhance `conf.sh` to tolerate and log errors found in conf files 
  - currently the script assumes that all fields are present with no errors
- validate etcd data in `scheduler.c` 
  - for functions `scheduler_agent_config` and `scheduler_foss_config` both functions doesn't tolerate or log any errors. if there any missing field it will cause unexpected behavior
- use wget_agent container instead of copying the agent to the web package
- writing Kubernetes tests
- migrate database conf to etcd
  - currently database conf is added in the entry point inside each container

## Mentors Suggestions
1. Moving db conf to etcd and remove it from entrypoint of all agents (done).
2. Error handling in scheduler.c in case etcd is can not be connected or data is corrupted (exit in that case, can't be fixed).
3. Refactoring scheduler.c with all required changes, functions, validation, etc.
4. Enhance conf.sh and allow fossy user to kubeconfig.
5. Creating a set of possible configurations for AWS/GCP.
6. Writing some tests.
7. Working with Avinal to create the fossology-util package to fix all the hacks and add all the UIs in web package.