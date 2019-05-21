# microk8s (Ubuntu 18.04)

Steps I took to install tektoncd/pipeline and tektoncd/dashboard on Ubuntu 18.04.

## Install microk8s

```
sudo snap install microk8s --classic
microk8s.enable dashboard dns ingress storage
microk8s.status --wait-ready
sudo snap alias microk8s.kubectl kubectl
```

## Enable shell completion for kubectl

```
mkdir ~/.bash_completion.d
kubectl completion bash > ~/.bash_completion.d/kubectl
nano ~/.bashrc
nano ~/.bash_aliases
. ~/.bashrc
```

<details>
<summary>.bashrc</summary>

```
export GOPATH="$HOME/go"
export PATH="$PATH:$GOPATH/bin"
export KO_DOCKER_REPO=docker.io/<username>
```
</details>

<details>
<summary>.bash_aliases</summary>

```
. ~/.bash_completion.d/kubectl
alias k='kubectl'
complete -F __start_kubectl k
```
</details>

## Install go

```
wget https://dl.google.com/go/go1.12.5.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.12.5.linux-amd64.tar.gz
```

### Install dep

```
curl https://raw.githubusercontent.com/golang/dep/master/install.sh | sh
```

### Install ko

```
go get github.com/google/ko/cmd/ko
```

## Install node.js & npm

```
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs
```

## Install docker

```
sudo apt-get install docker.io
sudo usermod -aG docker ${USER}
```

## Install tekton

```
kubectl create clusterrolebinding cluster-admin-binding --clusterrole=cluster-admin
kubectl apply --filename https://storage.googleapis.com/tekton-releases/latest/release.yaml
```

## Install dashboard

```
docker login

go get github.com/tektoncd/dashboard
cd ${GOPATH}/src/github.com/tektoncd/dashboard

dep ensure
npm i
npm run build_ko

ko apply -f config/
```

### Define service and ingress (optional)

```
k apply -f dashboard-service.yaml

k apply -f dashboard-ingress.yaml
```

<details>
<summary>dashboard-service.yaml</summary>

```
apiVersion: v1
kind: Service
metadata:
  name: tekton-dashboard-service
  labels:
    app: tekton-dashboard-service
spec:
  ports:
    - name: http
      port: 9097
      targetPort: 9097
  selector:
    app: tekton-dashboard
```
</details>

<details>
<summary>dashboard-ingress.yaml</summary>

```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: "tekton-dashboard-ingress"
  namespace: default
  annotations:
    kubernetes.io/ingress.class: "nginx"
spec:
  rules:
  - host: <hostname>
    http:
      paths:
      - path: /
        backend:
          serviceName: "tekton-dashboard-service"
          servicePort: 9097
```
</details>

## Misc

```
snap unalias kubectl

microk8s.stop
microk8s.start

microk8s.reset
snap remove microk8s
```
