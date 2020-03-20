## **Run the following commands in your slave instances**

1. sudo apt-get update && sudo apt-get install -y apt-transport-https curl

2. curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

3. cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF

4. sudo apt-get update

5. sudo apt-get install -y kubelet kubeadm kubectl

6. sudo apt-mark hold kubelet kubeadm kubect.

7. sudo kubeadm join 10.0.0.142:6443 --token 4m59pi.9580tcjj6pitjjxs --discovery-token-ca-cert-hash sha256:48c2d00d3b849e48b4d51886f231d781a896923b16853ac1c05ca5b9acccd8ac

_The token and sha key out here is the token and sha key we got after running the init command on master_

Now when you run the command "kubectl get nodes" on master you should see the worker connected and the status of the worker should be ready.

![](/Users/juhi/Desktop/Screenshot\ 2020-03-20\ at\ 5.36.40\ PM.png )