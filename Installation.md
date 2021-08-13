1. Install and run Kubernetes 
 - [minikube](https://minikube.sigs.k8s.io/docs/start/) used for local development
 - after succesful installation: 
   - `minikube start`
   - `eval $(minikube -p minikube docker-env)`
2. Add all images to your machine
 - Download fossology_images.tar from [here](https://drive.google.com/drive/folders/1O20Us6DQwPFvNVhz6jxRuRyDGVYf2pxv)
 - run `docker load -i fossology_images.tar`
3. clone fossology repo
4. checkout to OmarAbdelSamea/GSoC/Microservices branch
5. run `kubectl apply -f k8s/`
6. got to UI
 - if you are using minikube run `minikube service web` and the UI will be opened in the default browser

 
