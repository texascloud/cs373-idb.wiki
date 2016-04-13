# Rackspace Carina Setup Tutorial

## Domain

Registering the Domain name was a relatively simple process using Namecheap. After registering the URL, all that was required was to add "A Record" linked to the IP of the Rackspace server. The only potential mishap at this point was not setting TTL of the domain to 20 minutes instead of "Automatic", which made it seem like the DNS was not actually updating due to an extremely long default TTL.

## Setting up Carina Docker
> **Tip:** to make your app deploy as smoothly as possible, use the sample Python web app from Rackspace as a template.

The Rackspace tutorial is [here](https://getcarina.com/docs/tutorials/develop-a-python-web-application/#prerequisites).

We use Carina by Rackspace to host our web app. You can create an account and get your cluster [here](https://getcarina.com).

The following commands should work for Unix systems. We set up ours on OS X. If you are on a non-Unix based system, these commands will not work.


> **Warning:** we highly discourage setting your Virtual Box on a Linux machine as it might corrupt the OS and render it unusable. To get the best set-up experience, we strongly recommend using a Mac. If you don't have one, and it may sound absurd, please use a Windows machine to set up your docker. If you insist on setting it up on a Linux, you've been warned.


Once you have downloaded your cluster, do the following commands to configure it

```
$ cd Downloads/mycluster
$ mkdir -p $HOME/bin
$ mv docker-1.9.0 $HOME/bin/docker
$ chmod u+x $HOME/bin/docker
$ export PATH=$HOME/bin:$PATH
$ if [ -f ~/.bash_profile ]; then echo 'export PATH=$HOME/bin:$PATH' >> $HOME/.bash_profile; fi
$ source docker.env
```

Trying running ```$ docker info```. If the connection was established successfully, the command should give you an output similar to this

```
Containers: 3
Images: 2
Role: primary
Strategy: spread
Filters: affinity, health, constraint, port, dependency
Nodes: 1
 57d513b9-ed36-487d-8415-4ac65b6d41a8-n1: 104.130.0.124:42376
  └ Containers: 3
  └ Reserved CPUs: 0 / 12
  └ Reserved Memory: 0 B / 4.2 GiB
  └ Labels: executiondriver=native-0.2, kernelversion=3.18.21-1-rackos, operatingsystem=Debian GNU/Linux 7 (wheezy) (containerized), storagedriver=aufs
CPUs: 12
Total Memory: 4.2 GiB
Name: 3e867f7a955f
```

To test the docker, clone the public repo that Rackspace provides. It contains all the compose files and application code to set it up.

```git clone https://github.com/getcarina/examples.git carina-examples```

You’ll be using VirtualBox as your local development environment. This was installed as part of the Docker Toolbox, which can be found [here](https://getcarina.com/docs/tutorials/develop-a-python-web-application/#prerequisites)

If you open the Docker Quickstart Terminal for the first time, it should create a default VM. If not, the ```docker-machine create``` will make one


Copy the following commands to source the environment


```
$ eval "$(docker-machine env default)"

$ env | grep DOCKER
DOCKER_HOST=tcp://192.168.99.100:2376
DOCKER_MACHINE_NAME=default
DOCKER_TLS_VERIFY=1
DOCKER_CERT_PATH=/Users/everett/.docker/machine/machines/default
```


To run the app, type in ```docker-compose``` in terminal to run all of the services that make up your app


```
$ cd carina-examples/python-web-app
$ docker-compose up
```

Now that it’s running, open a new terminal tab and type


```
$ eval "$(docker-machine env default)"
```


To view the application

```
$ cd carina-examples/python-web-app

$ docker-compose run -d --rm --no-deps app python app.py create_db

$ docker-machine ip default
```

Then go to 192.168.99.100


Once you’ve confirmed that the app runs on the local server, use the same setup for the directory of you app and declare your images ```$ declare -a images=(app db lb)```

This is where your images are created, and one of the reasons to use Rackspace Python web app example as a template for you web app. Be sure to copy the files in the Python web app folder and leave them unchanged.

Build and push your images to your docker repo


```
$ for image in "${images[@]}" ; do
    IMAGE_NAME=pythonwebapp_${image}
    docker build -t ${DOCKER_HUB_USERNAME}/${IMAGE_NAME} ${image}
    docker push ${DOCKER_HUB_USERNAME}/${IMAGE_NAME}
  done
```

Run the application with ```$ docker-compose up```


Make it visible by connecting to port 80 ```$ docker port pythonwebapp_lb 80```

It should now show you an IP address. You can simply go there to view your application.

To view your running docker processes, you can run ```docker ps -a``` to view them. If you want to remove a specific docker, run ```docker rm *<hashcode of docker>*```

If you don't like copying and pasting commands as much as we do, a good friend of Binary Gamers, Dark Ritual, has gracefully shared their scripts for destroying the clusters, deploying your app, and setting up your database. The required files are in our repo. Please do copy all of the .yml and .sh files to your directory to run the scripts. The order of them should be the following.

```
./destroy.sh
```

This destroys your cluster and shuts down your site.

However, because of the bad garbage collection of Carina, you may still have to manually remove them with ```docker rm```

Once you make sure that no cluster is running, run

```
./deploy.sh
```

Hold on! You're not there yet! Now you just need one more step: setting up the database for Carina. The script supports MySQL and SQLite.

```
./initDb.sh mysql
```
```
./initDb.sh sqlite
```

If your database somehow does not show up on your site, run initDb again.

Special shoutout to Dark Ritual for sharing their fantastic script. To view their repo, click [here](https://github.com/dark-ritual/cs373-idb/tree/master/app/carina).

## Use it as a VM
>**Warning:** if you are a future SWE student trying to do this on your IDB project, you can do this for your phase 1. However, since this does not allow you to set up your database, you'll still have to set up Carina as a docker instead of a VM. This is a temporary solution. Please beware of this fact.

![carina](http://s8.postimg.org/pw069t4md/Screenshot_2016_03_24_20_00_02.png)

After spinning up a carina cluster called binarygames. We gained access to the cluster using the carina CLI tools which can be found at <https://github.com/getcarina/carina>.  These tools helped us manage our clusters and our access information at getcarina.com. This was really helpful when testing the application because we often needed to remove and test different containers within our particular cluster. 

After gaining access to our cluster, we used the docker toolbox which can be found at <https://docs.docker.com/mac/step_one/>. This toolbox allows us to create our actual images and manage our docker containers. We ended up using the commands below in order to create a running instance of our docker app. This was our "Plan B"

`docker network create binary` 
`docker run --name binarygames --net binary  -it --publish 80:5000 python 3.5 /bin/bash`
`git clone https://git/repository.git`
`cd \repo\name`
`pip install -r requirements.txt`
`python3 run.py`

We then exited and ran the container as headless using the ctrl+p and ctrl+q commands. We followed this with the following command to make sure that docker was routing requests to the right port.

`docker port binarygames 5000`

This command returns a specific ip address that you can use to access your application. 