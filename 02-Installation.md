1. Install and run Kubernetes 
   1. install [minikube](https://minikube.sigs.k8s.io/docs/start/) or any alternative (k3s, kind, etc..)
   2. after succesful installation: 
      1. run `minikube start`
      2. run `eval $(minikube -p minikube docker-env)`
2. Add all images to your machine
   1. Download `fossology_images.tar` from [here](https://drive.google.com/file/d/16lMpzCzTCGyDzh3z2ebQ56sK2a9SoWjt/view?usp=sharing)
   2. run `docker load -i fossology_images.tar`
3. clone forked fossology repo https://github.com/OmarAbdelSamea/fossology
4. checkout to OmarAbdelSamea/GSoC/Microservices branch
5. run `kubectl apply -f k8s/`
6. got to UI
   - if you are using minikube run `minikube service web` and the UI will be opened in the default browser
7. to delete an agent from the cluster run `bash k8s/fo_delete.sh -a <agent-name>`
 
