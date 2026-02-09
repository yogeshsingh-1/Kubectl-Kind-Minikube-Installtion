<!-- Install kubectl binary with curl on Linux  -->

step 1 -> curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   
step 2 -> chmod +x kubectl
step 3 -> mv ./kubectl /usr/local/bin/kubectl

<!-- Installation of Kind -->

step 1 -> [ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.31.0/kind-linux-amd64

step 2 -> chmod +x kind

step 3 -> mv ./kind /usr/local/bin/kind


<!-- Installation of MiniKube -->

step 1 -> curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64



