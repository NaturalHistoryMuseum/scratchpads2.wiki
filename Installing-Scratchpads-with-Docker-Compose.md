# Installing Scratchpads with Docker Compose.

This chapter is a tutorial on how to install Scratchpads with Docker Compose. The Docker Compose configuration was added in Scratchpads 2.9.2, so please use master branch or a release >= 2.9.2.

## Step 1 — Install Docker & Docker Compose

For Centos 7, please follow the instructions at [[Install Docker and Docker Compose (Centos 7)|Install Docker and Docker Compose (Centos 7)]]

For Ubuntu, install Docker following the official [Docker CE](https://docs.docker.com/install/linux/docker-ce/ubuntu/) and [Docker Compose](https://docs.docker.com/compose/install/) installation guidelines.


## Step 2 — Install Scratchpads

Either clone the Scratchpads project or [download a release >= 2.9.2](https://github.com/NaturalHistoryMuseum/scratchpads2/releases) from Github.

```
git clone https://github.com/NaturalHistoryMuseum/scratchpads2.git /var/lib/scratchpads2
```

## Step 3 — Update environment variables

Copy /var/lib/scratchpads2/.env.template to /var/lib/scratchpads2/.env and set passwords and other sensitive or customisable variables.  

```
cp /var/lib/scratchpads2/.env.template /var/lib/scratchpads2/.env
vi /var/lib/scratchpads2/.env
```

The defaults will be sufficient for a local development environment, but must be updated for a production environment. 

Note: The path defined for APACHE_VOLUME_PATH much exist on the host machine before running the docker imags.

## Step 4 — Build Docker images

```
cd /var/lib/scratchpads2
make build
```

## Step 5 — Run Docker images
```
make up
```

This installation includes [Drush](https://github.com/drush-ops/drush), a command line interface for Drupal. You can access it at:
```
make drush --help
```

