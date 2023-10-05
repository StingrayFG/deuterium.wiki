# Getting started

Before proceeding, make sure you have built all 3 of the required images. If you do not have them, see https://github.com/StingrayFG/deuterium/wiki/Configuring-for-production-environment

First, register in Docker and make sure you can use docker hub: https://hub.docker.com/.

Create the new repository called deuterium.

# Pushing packages

First, tag all four packages with 'docker tag'
```
docker tag deuterium-ui-image:latest DOCKER_ACCOUNT_NAME/deuterium:deuterium-ui-image
docker tag deuterium-image:latest DOCKER_ACCOUNT_NAME/deuterium:deuterium-image
docker tag nginx-image:latest DOCKER_ACCOUNT_NAME/deuterium:nginx-image
```
And push them using 'docker push'
```
docker push DOCKER_ACCOUNT_NAME/deuterium:deuterium-ui-image
docker push DOCKER_ACCOUNT_NAME/deuterium:deuterium-image
docker push DOCKER_ACCOUNT_NAME/deuterium:nginx-image
```

# Setting up on a VPS
##
First, install docker engine on your VPS. See https://docs.docker.com/engine/install/.

Now, pull the official postgres image:
```
docker pull postgres
```

Next, pull the images you pushed:
```
docker pull DOCKER_ACCOUNT_NAME/deuterium:deuterium-ui-image
docker pull DOCKER_ACCOUNT_NAME/deuterium:deuterium-image
docker pull DOCKER_ACCOUNT_NAME/deuterium:nginx-image
```

Now you can return back to https://github.com/StingrayFG/deuterium/wiki/Configuring-for-production#setting-up-with-docker.

##
