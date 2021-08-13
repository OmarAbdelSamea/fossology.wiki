1. Install and run Kubernetes 
   1. install [minikube](https://minikube.sigs.k8s.io/docs/start/) or any alternative (k3s, kind, etc..)
   2. after succesful installation: 
      1. run `minikube start`
      2. run `eval $(minikube -p minikube docker-env)`
2. Add all images to your machine
   1. Download fossology_images.tar from [here](https://drive.google.com/drive/folders/1O20Us6DQwPFvNVhz6jxRuRyDGVYf2pxv)
   2. run `docker load -i fossology_images.tar`
3. clone forked fossology repo https://github.com/OmarAbdelSamea/fossology
4. checkout to OmarAbdelSamea/GSoC/Microservices branch
5. run `kubectl apply -f k8s/`
6. got to UI
   - if you are using minikube run `minikube service web` and the UI will be opened in the default browser

 
