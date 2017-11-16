## Useful docker commands here

docker run -it -p 127.0.0.1:8080:8080 -p 127.0.0.1:7007:7007 --name coursera-aml-2-with-tensor coursera-aml-2-with-tensor

## Attaching a port to running container. 

iptables -t nat -A  DOCKER -p tcp --dport 7007 -j DNAT --to-destination 172.17.0.2:7007

In above command 172.17.0.2 is the port of the docker container

