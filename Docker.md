# Install Docker

## Step 1 — Installing Docker

Install needed packages:

`$ sudo yum install -y yum-utils device-mapper-persistent-data lvm2`

Configure the docker-ce repo:

`$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`

Install docker-ce:

`$ sudo yum install docker-ce`

## Step 2 — Installing Docker Compose

First, install python-pip as prerequisite: