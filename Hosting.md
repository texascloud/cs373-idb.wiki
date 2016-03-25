# Rackspace Setup

## Domain

Registering the Domain name was a relatively simple process using Namecheap. After registering the URL, all that was required was to add "A Record" linked to the IP of the Rackspace server. The only potential mishap at this point was not setting TTL of the domain to 20 minutes instead of "Automatic", which made it seem like the DNS was not actually updating due to an extremely long default TTL.

## Attempt

We had difficulty setting up the docker environment using the python instructions located at <https://getcarina.com/docs/tutorials/develop-a-python-web-application/>. Jerry write stuff.

## Our Solution
![carina](http://s8.postimg.org/pw069t4md/Screenshot_2016_03_24_20_00_02.png)

After spinning up a carina cluster called binarygames. We gained access to the cluster using the carina CLI tools which can be found at <https://github.com/getcarina/carina>.  These tools helped us manage our clusters and our access information at getcarina.com. This was really helpful when testing the application because we often needed to remove and test different containers within our particular cluster. 

After gaining access to our cluster, we used the docker toolbox which can be found at <https://docs.docker.com/mac/step_one/>. This toolbox allows us to create our actual images and manage our docker containers. We ended up using the command below

docker network create 

`docker run --name binary games - -it --publish 80:5000 python 3.5 /bin/bash`