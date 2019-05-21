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

