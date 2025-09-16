
- https://www.youtube.com/watch?v=DM65_JyGxCo&list=PLpIQJIbI0T3wtPyIiwapIYZIgoqD7l6gE&index=9

# Docker Compose

- Is a Docker tool that allows us to build entire dockerized worlds with on file.
- Saving us on the tedium of creating and running Docker containers line by line.

Are two things you need to start composing a Docker symphony:

1. You'll need just a litte bit of Docke knowledge
2. Gonna need some knowledge on Linux

> [!NOTE]
> To follow the same steps that the video provides, i installed WSL with Ubuntu 24.04.1

# Install Docker Compose

Install Docker Compose:

```
sudo apt update
sudo apt install docker.io docker-compose -y

docker --version
docker-compose --version
```

> [!WARNING]
> Also can just install docker, implicitly will install Docker Compose with Docker.

# Create a Docker container with the old way.

```
sudo docker run --name web -itd -p 8080:80 nginx
```

- **It's a simple command, but is the old way**

Kill a container instance:

```
sudo docker rm -f {container_name}
```

# Create a Docker container with Docker compose

- **Whenever you are working with Docker Compose , the first thing you wanna do is make a folder dedicated to that one composed thing you're doing**

- In a folder just have to make the Docker composed file.
- Just gonna be one file that does everything.

**Creating a YAML file:**

```
mkdir coffetime 
cd cofeetime/

nano docker-compose.yaml
```

- When you're using Docker compose, it looks for that name by default.
- The YAML file it's easy for computers to read and it's easy fot us to read
- With the YAML file the serialization is fast.

- **Inside the `docker-compose.yaml` we going to write the Docker Symphony**

## Writing in the YAML File for the Docker Symphony

This is the syntax for a YAML file: 

```
version: "3.8" # Docker version
services: # Defining services
  website: 
    image: nginx
    ports: 
      - "8081:80"
    restart: "always" # Restart always you put on the machine      
```

## **Running the container with Docker Compose**

**Command to run the Container maded with Docker Compose:**

```
sudo docker-compose up -d
```

- **-d** is to put it in the background process.
- Have to make sure that you'll run the command in the same directory where the YAML file exists.

![[Pasted image 20250830140438.png]]

- With this command, notice Docker compose made a network for us too.
- That's some service
- He created a default bridge network and put our container inside.
- **That is the default behavior of Docker compose.**

### Command to verify the Containers Up

Write the command to see all the live containers:

```
sudo docker ps
```

- **This commands shows all the containers up**
- But with other command we can just see the containers up with Docker Compose

Command to see the containers up with docker-compose:

```
sudo docker-compose ps
```

- **This command only shows us the Docker containers within that composed enviroment right.**

- We can bring down that entire thing with one command and the entire thing

## **Two Commands to shutting down the containers in the Docker Compose enviroment**

### Command to delete the container in the DC enviroment

Command to shutting down the Docker Compose:

```
sudo docker-compose down
```

- **In fact the command remove the network and the container.**
- This command delete the instance of the container in the docker compose enviroment.
- Now, we don´t have to do that. 

### Command to stop the container in the DC enviroment

- The command down, delete the container instance to the Docker Compose enviroment.
- **The command stop don't delete either container instance or Network created for the container instance**

```
sudo docker-compose stop
```

To start again the stopped instances, use this command:

```
sudo docker-compose start
```

----------------------------------------
# Explaining the Docker Compose File

- **The Docker compose compose file is simply the Docker run command.**
- It has a different format, we have to describe it in a certain way. 

- With a Docker Compose file, we can create n container instances.
- **And we also can create networks so real quick.**

- In the next example, gonna make two containers in the same Docker Compose file.

Code:

```
version: "3.8" # Docker version
services: # Defiing services
  website:
    image: nginx
    ports:
      - "8081:80"
    restart: "always" # Restart always you put on the machine

  website2:
    image: nginx
    ports:
      - "8082:80"
    restart: "always" # Restart always you put on the machine
```

```
sudo docker-compose up -d
```

------------------------------------

# Docker Networks

## Create a network in the classic Docker way

**Command to create a Docker network:**

```
sudo docker network create coffee --subnet 192.168.92.0/24
```

## Create a network with Docker Compose

- Create a Network inside the Docker compose YAML file.

```
nano docker-compose.yaml
```

- The network section has to have the same tabs or the same level that services sections in the YAML file.

- Need to specify IPAM which stands for/que significa IP address management.
- The default network is the bridge.

**Code:**

```
networks: 
  coffee: # Network's name
    ipam: # IP address management
      driver: default  # Specify the network driver
      config:
        - subnet: "192.168.92.0/24"
```

- What if we throw one of those containers inside that network?

### Linking a network with a container

- Gonna take the website2 to do this example

To vinculate a container with the network already created, use this command:

```
 website2: # Container's name 
    image: nginx
    ports:
      - "8082:80"
    restart: "always" # Restart always you put on the machine
    networks: # Section to define the network
      coffee: # Using a create network 
        ipv4_address: "192.168.92.21" # Assigning a IP address to the container

networks: 
  coffee: # Network's name
    ipam: # IP address management
      driver: default  # Specify the network driver
      config:
        - subnet: "192.168.92.0/24"
```

## Run the Networks and Containers

- Finishing this, just have to run the containers

![[Pasted image 20250830211400.png]]

- We already had our composed file up and running
- But here, when we changed the file and we ran the docker-compose up command, once more, it just updated what we changed.

- It created that new network and it created a website two.

**Showing the containers alive:**

```
sudo docker-compose ps
```

![[Pasted image 20250830211610.png]]

**Showing the enabled networks:**

```
sudo docker network ls
```

![[Pasted image 20250830211746.png]]

- One coffee network by default and another one that we specified.

And then if we inspect our new network Docker

```
sudo docker inspect coffeetime_coffee
```

![[Pasted image 20250830212330.png]]

- Can see the container with the IP address we configured

--------------------------------

# Deploy a Worpress Page with Docker Compose

- Why wanna use compose with WordPress

WordPress has two main components:
1. Has a Frontend website o Frontend server
2. Has a MySQL Database

- In a Docker deployment that'll be two separate containers 
- This will be a different because there's something special that will have to do to connect these two guys to make them kind of well connect and work.

YAML code:

```
version: "3.8"
services:
  wordpress:
    image: wordpress # Using the wordpress public image
    ports:
      - "8089:80"
    depends_on:
      - mysql # Wordpress container depends on mysql container
    environment: # Here we'll put specific parameters that are specific to WordPress enviroment
      WORDPRESS_DB_HOST: mysql # Also can pass enviroment variables to not pass static values
      WORDPRESS_DB_USER: root
      WORDPRESS_DB_PASSWORD: "coffee"
      WORDPRESS_DB_NAME: wordpress
    networks:
      ohyeah:
        ipv4_address: "10.56.1.21"

  mysql:
    image: "mysql:8.0"
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_ROOT_PASSWORD: "coffee"
    volumes: # If we kill the container instance, the data still exists on the host
      # Create a little partition for this container
      - ./mysql:/var/lib/mysql

networks:
  ohyeah:
    ipam:
      driver: default
      config:
        - subnet: "10.56.1.0/24"

```

- Now a couple things we can do with containers and how they interact
- wordpress container cannot be runned if mysql container doesn's exists.

- This configurations also create a directory to save the data of the mysql container

![[Pasted image 20250830220454.png]]

```
sudo docker-compose up -d
sudo docker-compose down
```































































































