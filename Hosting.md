# Rackspace Setup

## Domain

Registering the Domain name was a relatively simple process using Namecheap. After registering the URL, all that was required was to add "A Record" linked to the IP of the Rackspace server. The only potential mishap at this point was not setting TTL of the domain to 20 minutes instead of "Automatic", which made it seem like the DNS was not actually updating due to an extremely long default TTL.

## Attempt

We had difficulty setting up the docker environment using the python instructions located at <https://getcarina.com/docs/tutorials/develop-a-python-web-application/>. However, here is how you can set up your docker on the local machine.

## Setting up Carina Docker

*Note: Adapted from [this](https://getcarina.com/docs/tutorials/develop-a-python-web-application/#prerequisites)*

We use Carina by Backspace to host our web app. You can create an account and get your cluster [here](https://getcarina.com).

The following commands should work for Unix systems. We set up ours on OS X. If you are on a non-Unix based system, these commands will not work.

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


To view your running docker processes, you can run ```docker ps -a``` to view them. If you want to remove a specific docker, run ```docker rm *<hashcode of docker>*```

## Our Solution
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

