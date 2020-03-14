## **Run the following commands in your kubernetes master instance**
1. sudo apt-get update && sudo apt-get install -y apt-transport-https curl

2. curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

3. cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF

4. sudo apt-get update

5. sudo apt-get install -y kubelet kubeadm kubectl

6. sudo apt-mark hold kubelet kubeadm kubectl

7. sudo kubeadm init --pod-network-cidr=192.168.1.90/16 --apiserver-advertise-address=10.0.0.142 <This_is_your_machines_static_ip_address></br></br></br>
_Note that running this command will give you a token and sha key we will use this token and sha key to join the worker to the slave_

8. mkdir -p $HOME/.kube

9. sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

10. sudo chown $(id -u):$(id -g) $HOME/.kube/config

11. sudo kubectl apply -f https://docs.projectcalico.org/v3.3/getting-started/kubernetes/installation/hosted/rbac-kdd.yaml

12. sudo kubectl apply -f https://docs.projectcalico.org/v3.11/manifests/calico.yaml

13. sudo kubectl get nodes

Running the command No.13 you should see your kubernetes master in the ready state





