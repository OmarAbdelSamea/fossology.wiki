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