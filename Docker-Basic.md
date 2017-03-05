Welcome to the LearnDocker wiki!

Application runon servers

1. procurement lead times
2. upfromt capex
3. ongoing opex

Hypervisor allow multiple app per server  
Each OS:  
use CPU/RAM/Disk/ May have licence cost  
Require admin time

Containers run on top of OS each containing its app module, if following micorservice architecture

`Docker Images  #list all docker images`

`docker run -d --name web -p 8080:8080 <name of immage>`

`docker stop web`

DOCKER 
 Build ship run app anywhere
 Open source Apache licence 2

Container - Lightweight / vendor neutral / platform neutral
Docker command
`docker version  `
`docker info  `

`docker run hello-world  `  
`docker ps # list the running  stopped container  `  
`docker ps -a  # list the history of running container  `  
`docker images # list all the downloaded images  `  

Installing docker gives you the clinet and daemon
client make api call to daemon
daemon implement the docker remote api
docker run start a new container
docker hub is the deafulr public registry
the daemon will pull images hat it doesn't already have

Images - stopped conatiner
container - running images

docker pull ubuntu:14.0  
docker images  
docker run -d --name <alias name> -p 80:8080 <image name>  
-p match port 80 to 8080 inside conaitner  
-d run in background  
-it start in terminal  

docker run -it --name temp ubuntu:latest /bin/bash  
to exit Ctrl P + Q  

to get all docker id  
docker ps -aq  

to stop all docker container
docker stop $(docker ps -aq)  

remove container  
docker rm $(docker ps -aq)  
remove docker image  
docker rmi $(docker images -q)  


Swarm Mode theory
 - its all about true native clustering

A cluster = A swarm
Enging in a swarm run in swarm mode
manager nodes maintain the swarm 
 H/A - recomended 3 or 5
 only one is leader
The Raft Consensus algorithm
Worker node execute tasks 	
Services - Declarative and scalalble
tasks - assigned to worker

docker swarm init --advertise-addr 172.31.12.161:2377 --listen-addr 172.31.12.161:2377

docker swarm join-token manager
docker swarm join-token worker

docker node ls
docker node promote <manager id>  

Services
 Robustify large sacle production deployment  

docker serivce create --name psighr1 -p 8080:8080 --replicas 5 <nigelpoulton/pluralsight-docker-ci>  

docker service ls  

docker service ps psight1  
docker serivce inspect  

Scalling node  
docker service scale psight1=7 


	