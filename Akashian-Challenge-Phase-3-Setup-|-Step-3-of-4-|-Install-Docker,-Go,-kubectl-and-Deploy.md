## Install Docker

[From Docker Docs Website](https://docs.docker.com/engine/install/ubuntu/)

## OS Requirements
````
To install Docker Engine, you need the 64-bit version of one of these Ubuntu versions:

Ubuntu Focal 20.04 (LTS)
Ubuntu Eoan 19.10
Ubuntu Bionic 18.04 (LTS)
Ubuntu Xenial 16.04 (LTS)

Docker Engine is supported on x86_64 (or amd64), armhf, and arm64 architectures.
````
## Uninstall old versions

Older versions of Docker were called docker, docker.io, or docker-engine. If these are installed, uninstall them:

```
sudo apt-get remove docker docker-engine docker.io containerd runc
```

It’s OK if apt-get reports that none of these packages are installed.

The contents of /var/lib/docker/, including images, containers, volumes, and networks, are preserved. The Docker Engine package is now called docker-ce.

## Install using the repository

Update the apt package index and install packages to allow apt to use a repository over HTTPS:

```
sudo apt-get update

sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
```

Add Docker’s official GPG key
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

Verify that you now have the key with the fingerprint 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88, by searching for the last 8 characters of the fingerprint.

```
sudo apt-key fingerprint 0EBFCD88
```

>pub   rsa4096 2017-02-22 [SCEA] \
>      9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88 \
>uid           [ unknown] Docker Release (CE deb) <docker@docker.com> \
>sub   rsa4096 2017-02-22 [S]


Use the following command to set up the stable repository. 

```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

## Install the Docker Engine

```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

Got multiple Docker repositories?

If you have multiple Docker repositories enabled, installing or updating without specifying a version in the apt-get install or apt-get update command always installs the highest possible version, which may not be appropriate for your stability needs.

To install a specific version of Docker Engine, list the available versions in the repo, then select and install:

a. List the versions available in your repo:
```
apt-cache madison docker-ce

  docker-ce | 5:18.09.1~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 5:18.09.0~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 18.06.1~ce~3-0~ubuntu       | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 18.06.0~ce~3-0~ubuntu       | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  ...
```

b. Install a specific version using the version string from the second column, for example, 5:18.09.1~3-0~ubuntu-xenial.
```
sudo apt-get install docker-ce=<VERSION_STRING> docker-ce-cli=<VERSION_STRING> containerd.io
```
Verify that Docker Engine is installed correctly by running the hello-world image.

```
sudo docker run hello-world
```
This command downloads a test image and runs it in a container. When the container runs, it prints an informational message and exits.

### Add non-root account to the docker group

sudo usermod -aG docker <NON_ROOT_USER>

### UPGRADE DOCKER ENGINE

To upgrade Docker Engine, first run sudo apt-get update, then follow the [installation instructions](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository), choosing the new version you want to install.

## Uninstall the Docker Engine

1. Uninstall the Docker Engine, CLI, and Containerd packages:
```
sudo apt-get purge docker-ce docker-ce-cli containerd.io
```

2. Images, containers, volumes, or customized configuration files on your host are not automatically removed. To delete all images, containers, and volumes:
```
sudo rm -rf /var/lib/docker
```
You must delete any edited configuration files manually.

## Install GO

download the latest version of go for you installation. 
```
https://golang.org/dl/
cd ~/
wget https://golang.org/dl/go1.15.2.linux-amd64.tar.gz
```

Extract it into /usr/local, creating a Go tree in /usr/local/go.
```
sudo tar -C /usr/local -xzf go1.15.2.linux-amd64.tar.gz
```
Add /usr/local/go/bin to the PATH environment variable. We did this in Step 2 of this guide

### Test your installation

Create a file named hello.go that looks like:
```
package main

import "fmt"

func main() {
	fmt.Printf("hello, world\n")
}
```

Then build it with the go tool:
```
go build hello.go
```

The command above will build an executable named hello.exe in the current directory alongside your source code. Execute it to see the greeting:
```
hello
```

If you see the "hello, world" message then your Go installation is working.

## Install kubectl

Download the latest version
```
curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"
```

Make the kubectl binary executable
```
chmod +x ./kubectl
```

Move the binary in to your PATH.
```
sudo mv ./kubectl /usr/local/bin
```

Test to ensure the version you installed is up-to-date:
```
kubectl version --client
```

## Install jq
Download the binary:
```
wget https://github.com/stedolan/jq/releases/download/jq-1.6/jq-linux64
```


Rename the download file to jq:
```
cp jq-linux64 jq
```

Make the jq binary executable
```
chmod +x ./jq
```

Move the binary in to your PATH.
```
sudo cp jq /usr/local/bin/
```

## Install Kustomize
```
curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh"  | bash
```

## Install Deploy app
This is needed for deploying applications to the Akash Network

Get and install Deploy on your box
```
git clone https://github.com/ovrclk/deploy.git && cd deploy && make build && ./build/deploy
```

Deploy will install and you will see a lot of output ending with the following its options:

>deploy aids in the deployment of dockerized applications on the akash network
>
>Usage:
>  deploy [command]

****
### ["Step 4 of 4 | Create Provider in a Kubernetes Environment"](https://github.com/lightiv/SkyNet/wiki/Akashian-Challenge-Phase-3-Setup-%7C-Step-4-of-4-%7C-Create-Provider-in-a-Kubernetes-Environment)

