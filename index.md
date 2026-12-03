---
layout: default
title: "Docker Networking."
date: 2026-12-02
---

More often than not, the systems we build run across multiple containers. Each container may run one or more services, and these services often need to communicate with each other for the entire system to function properly. They may also need to communicate with services outside Docker.

So what makes this communication possible, you may ask? 🤔🤔🤔

**Docker Networking!** 😀

When I installed Docker on my machine, there were *default* networks automatically created.

Let's list them;

`docker network ls`

![networks](networks.png)

`bridge`; allows containers to communicate with one another. There are two types;

* *Docker's default bridge network*; the default network that is used when we don't specify another network during container creation. (`docker run`)

* *Custom bridge* which we could automatically create when we run `docker compose up`. It is named after the project.

`host`; allows a container to use the host machine's network directly.

`none`; isolates a container from external network communication.

These different types of network are important for flexibility when building different applications. We get to pick the network that best meets our application's requirements.

## Default Bridge Network

Let's now create two containers in a default bridge network.

`sudo docker run -d --name container1 alpine sleep 3600`
+ The output shows that Docker actually pulls the image from the registry because it does not exist in my environment.

`sleep 3600`; this command keeps the container running for 3600 seconds. After this period, the container should stop automatically.

`sudo docker run -d --name container2 alpine sleep 3600`
+ The container is created without pulling the image afresh.

![run](dockerrun.png)

{% raw %}
`sudo docker inspect container1 --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'`
{% endraw %}

This code tells Docker to check the NetworkSettings, check the containers attached to this network and output the IP address for container 1. The following code does the same but for container 2.

{% raw %}
`sudo docker inspect container2 --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'`
{% endraw %}

We shall now test whether the two containers can communicate.

We'll tell Docker run a ping command from inside container 2 (source) and send 3 requests to container 1(destination) using it's IP.

`sudo docker exec container2 ping -c 3 172.17.0.2`

The default bridge network allows containers to communicate using IP addresses assigned by Docker. However, it does not support automatic DNS resolution of container names.

Let's consider a Jumia parcel. Inside, we have a new smartwatch (Oraimo, of course! 😛), but Docker doesn't care about its contents. It simply assigns the parcel an IP address for delivery without automatically recognising the container's name.

Hence, using service names would not work. 

`docker exec container2 ping -c 3 container1`.

![failed](failedconn.png)

That's why containers identify and reach each other using IP addresses rather than container names on *the default bridge network.*

The output using addresses shows successful communication. Let's now remove these containers.

![netinspectremove](inspect1.png)

## Custom Bridge Network
Now, we could automatically create this type of network using `docker compose up` like we did yesterday. Instead, let's use a manual method to achieve the same result.

`sudo docker network create --driver bridge my-custom-network`

![custom](customnet.png)

`sudo docker network ls`

![networks](networks.png)

We can see our custom network listed.

The output shows our network driver is bridge. It allows communication among containers in this network. Unlike default bridge network, custom bridge supports automatic DNS resolution so that containers can identify and communicate with each other using service/container names. 😎😎😎

## Container-to-container communication
Now let's illustrate the difference between the two types of bridge networks. We need our containers for this.

`docker run -d --name container1 --network my-custom-network alpine sleep 3600`

`docker run -d --name container2 --network my-custom-network alpine sleep 3600`

`docker exec container2 ping -c 3 container1`

Here, we successfully establish communication between the containers using their names. Why?

Custom bridge network supports automatic DNS resolution. When container2 wants to communicate with container1, Docker's internal DNS looks up container1's name, retrieves its IP address and provides it to container2, allowing communication to take place.

![cont2cont](container2container.png)

## Network inspection
Our Docker network has it's own configurations, including subnet, gateway, connected containers and their IP addresses.

`sudo docker network inspect my-custom-network`

This information helps us troubleshoot network connectivity issues.

![inspect](networkinspect.png)

## Connecting a Running Container to a Network

`docker run -d --name container3 alpine sleep 3600`

![conta3](container3create1.png)

Now let's connect it to our custom network.

`sudo docker network connect my-custom-network container3`

![cont3](container3.png)

Inspect;

`sudo docker inspect container3`

The output shows this container actually exists in two networks, `bridge`, the default and `my-custom-network`. 

![2networks](2networks.png)

Remember, when we created container3, we did not specify its network so by default, Docker created a default bridge network for it. Then we attached it to the second network. 

Total=2 ✌😀

Let's disconnect it;

`sudo docker network disconnect my-custom-network container3`

![1network](1network.png)

We are back to square one. Just one network.

## Network Isolation

Network isolation separates containers into *different networks*, such that there's no direct communication between them. This is useful for controlling which application components can communicate with one another.

However, if we connect the container to the isolated network, it should be able to communicate with the isolated container. 😏😏😏(Hello, loophole!)

### Demonstration

`docker network create isolated-network`; network creation.

`docker run -d --name isolated-container --network isolated-network alpine sleep 3600` ; container in the isolated network.

`docker exec container2 ping -c 3 isolated-container`; try to establish a connection from container2.

![isolated](isolatedcont.png)

Output: There communication was not successful because these are two different networks. Container2 could not resolve the name `isolated-container` through it's network's DNS.

## The Docker Compose bit. 🐍
Now which network did we actually use yesterday( well, yesterday for me 😄), when we ran our Python application?

Yes, it was a custom bridge network. Docker compose did the network creation bit for us when we ran;

`sudo docker compose up -d`

This *automatically* created a custom bridge network, with a name derived from my directory name, day5 (day5_default network). 

`sudo docker network ls`

This network had two services within it, `app` and `database`.

`sudo docker compose ps`

![compose](dockercompose.png)

In the environmental variables section of the .yaml file, we specified;
`DB_HOST: database`

![host](host.png)

Docker DNS would then resolve this service name `database` to the container's IP address during communication. This applies even if the address changes because the service name is specific.

## Cleanup! 🧹

Remove the test containers all at once;
`sudo docker rm -f container1 container2 container3 isolated-container`

Remove the test networks.
`sudo docker network rm my-custom-network isolated-network`

Verify
`sudo docker network ls`

`sudo docker compose down`

![clean](cleanup.png)


***Done and dusted!***
