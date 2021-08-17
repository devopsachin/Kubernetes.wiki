# Welcome to the Kubernetes wiki!


## 1 How to set host name in Ubuntu 

 ### Ans : hostnamectl set-hostname master-node
###      hostnamectl

## Commands Issued while Setting up kunbernetes cluster 
### apt-get update && apt-get install -y apt-transport-https
### curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
### cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
### deb http://apt.kubernetes.io/ kubernetes-xenial main
### EOF
### apt-get update
### apt-get install -y kubelet=1.15.4-00 kubeadm=1.15.4-00 kubectl=1.15.4-00 docker.io


Flanel network installation 
curl -o weave.yaml https://cloud.weave.works/k8s/v1.8/net.yaml
kubectl apply -f weave.yaml