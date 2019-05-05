Shortened URL for this page: https://git.io/fhdkn
# Events
1. May 6, 2019 event link: https://www.meetup.com/bergeroncentre/events/260597672/
1. February 6, 2019 event link: https://www.meetup.com/The-BlockchainHub-v0/events/258112407/

Hosted by Othalia Doe-Bruce From The BlockchainHub (theblockchainhub.org)

When setting up your Hyperledger environment, it is essential to understand and have a good grasp of Docker Containers and the Ubuntu Virtual Machine Environment.

Join us for a free two hours intro workshop on getting started with the Hyperledger Fabric development.

Starting with a presentation on “The Basic Building Blocks of a Blockchain Application”, we will then quickly move on to a hands-on session on “Hyperledger Fabric Prerequisites: Ubuntu Virtual Machine and Docker containers”. Bring your own laptop and set it up for blockchain development!

# Workshop Objectives:  Install Hyperledger Fabric Prerequisites and Samples
* https://hyperledger-fabric.readthedocs.io/en/latest
* or https://ibm-blockchain.github.io/develop/installing/installing-prereqs.html

# Intro

## The Building Blocks of a Blockchain Application:  
https://github.com/twolindens/PR/blob/master/BlockchainAppIntro_201805.pdf

## What is Hyperledger?
"[Hyperledger](https://www.hyperledger.org/) is an open source collaborative effort created to advance cross-industry blockchain technologies. It is a global collaboration, started by IBM, hosted by [The Linux Foundation](https://www.linuxfoundation.org), maintained by leaders in finance, banking, IoT, supply chain, manufacturing and technology. "

It is the platform of choice for many large enterprise blockchain solutions such as Walmart, Maersk Line and many more...

# Virtual Machines (Oracle VirtualBox) and Containers (Docker)

### Understanding virtual machines and containers
**What is a Virtual Machine**
"A [virtual machine](https://azure.microsoft.com/en-ca/overview/what-is-a-virtual-machine/) is defined as a computer file, typically called an image, which behaves like an actual computer."

**What are Docker containers?**
"A Docker container (image) is a lightweight, standalone, executable package of software that includes everything needed to run an application: code, runtime, system tools, system libraries and settings."

* https://docs.docker.com/get-started/ and https://github.com/twolindens/PR/blob/master/VMvsContainer.pdf
* or https://www.slideshare.net/welkaim/from-vm-to-container-to-serverless (slide 17 and 35)

###  My Installation:
Installation instructions for an Apple Mac laptop are thanks to Michael Lusignan and are posted at https://git.io/fhx6F.

The installation instructions below are tested on Windows 10 laptop.
1. a windows 10 laptop with
1. a virtualbox hypervisor that is running
1. a ubuntu virtual machine with
1. fabric-samples docker images and containers

###  My Installation Links:
1. a windows 10 laptop 
1. a virtualbox hypervisor: https://www.virtualbox.org/wiki/Downloads . Install Platform packages and Extension Pack.
1. a ubuntu virtual machine:
   - installation iso: https://www.ubuntu.com/download/desktop or http://releases.ubuntu.com/16.04/ . We have tested Ubuntu version 16.04. 
   - installation instructions: https://websiteforstudents.com/how-to-install-ubuntu-16-04-17-10-18-04-guest-machines-on-virtualbox/
   - Install OS updates: `apt-get update` and then `apt-get upgrade`
   - Install Virtual Box Guest Additions: https://www.addictivetips.com/windows-tips/install-guest-additions-on-virtual-box/
   - Configure Shared Clipboard Copy: https://www.liberiangeek.net/2013/09/copy-paste-virtualbox-host-guest-machines/
   - Install LXDE: `sudo apt-get install lubuntu-desktop`

# Hyperledger Prerequisites Fabric and Linux Tutorial
Prerequisites Official site link: https://hyperledger-fabric.readthedocs.io/en/latest/prereqs.html
Prerequisites script: https://github.com/hyperledger/composer/blob/master/packages/composer-website/jekylldocs/prereqs-ubuntu.sh

* CURL: 
```bash
sudo apt-get install curl
```
* DOCKER and DOCKER compose: Use https://docs.docker.com/install/linux/docker-ce/ubuntu/ and follow the section "Install using the repository". Then add user to docker group 
```bash
usermod -aG docker $(whoami)
```
* GO lang: https://github.com/golang/go/wiki/Ubuntu
```bash
sudo add-apt-repository ppa:gophers/archive
sudo apt-get update
sudo apt-get install golang-1.11-go

#Add to user environment in ~/.bashrc
export GOPATH=/usr/lib/go-1.11/bin
export PATH=$PATH:$GOPATH
```
* NODE.JS:
```bash
curl -O https://nodejs.org/dist/v8.9.4/node-v8.9.4-linux-x64.tar.gz
tar xzf node-v8.9.4-linux-x64.tar.gz 
mv node-v8.9.4-linux-x64 ~/node

#Add to user environment in ~/.bashrc
export NODEJSHOME=$HOME/node
export PATH=$PATH:$GOPATH/bin:$NODEJSHOME/bin
```
* PYTHON:
```bash
sudo apt-get install -y python-minimal
```
# Hyperledger Fabric samples and Docker Tutorial
* Install Fabric-samples docker images and containers: 

https://hyperledger-fabric.readthedocs.io/en/latest/install.html

```bash
curl -sSL http://bit.ly/2ysbOFE | bash -s -- 1.4.0

#Add to user environment in ~/.bashrc
export FABRICHOME=$HOME/fabric-samples
export PATH=$PATH:$GOPATH/bin:$NODEJSHOME/bin:$FABRICHOME/bin
```
* Test docker installation

https://docs.docker.com/get-started/

```bash
# run
docker run hello-world

# image
docker image ls

# container
docker container ls --all
docker container ls -aq

# clean up
docker rm -f $(docker ps -aq)
docker rmi -f $(docker images | grep fabcar | awk '{print $3}')

# help
docker help rmi
```
# Hyperledger Application Demo
1. Tutorial Writing First Application: https://hyperledger-fabric.readthedocs.io/en/latest/write_first_app.html

# Next Steps
## The BlockchainHub Cources
* https://theblockchainhub.com/academy/

## Community Resources
* The BlockchainHub public slack channel and meetup page: https://theblockchainhub.com/community/
* Hyperledger-Toronto meetup page https://www.meetup.com/Hyperledger-Toronto/ and weekly office hours for technical discussions on Thursdays 2-3pm https://discord.gg/hPkEWPT 
