# Important tools
### chroot
- create a new root dir in filesystem for specific process
- for example: /tmp/test -> chroot for process 234 -> Inside process 234 saving files to / will be saved in reality to /tmp/test
- this allow separation of precesses and ensure that it cannot overwrite other files
- this is the reason why we can create file system of specific linux distro on top of other distro

### namespaces
- isolate system resources to create virtual environments, like
 1. pid - processes (pid 1 inside can be a pid XXX on host)
 1. mnt - mounts and file systems
 1. net - networking - interfaces, routing, fw
 1. user - users and groups
 1. ipc - system inter process communication
 1. uts - system identifiers - hostname, uuid, domain name

- isolating pids are important to avoid conflicts

### cgroups (Control Groups)
- It was added later and isolate resources for containers
- The framework provides
 1. Accounting - monitor and measure the resource utiliztion
 1. Control - who have access to resource, provide restarts or block other processes to access resources
 1. Prioritization - prioritize resources to a group
 1. Resource limiting - provides max resource for group which will be the limit

# Privileged Containers
- they have UID 0 (root) mapped to UID 0 root on host
- this can be a security risk
- better to use unprivileged and manage access

# Docker
- most commong containerization platform

## Layers
1. Docker Engine - Rest API or docker CLI, client/server side architecture, front interface, using dockerd process
2. Containerd - container runtime - manage lifecycle of containers
3. runc - runs actual containers and communicates with kernel and libraries
4. Linux - here are the namespaces, cgroups, networking and so leveraged

## Uploading images
```shell
# docker login <url>
# docker build -t <tag> -f <dockerfile> .
# docker push <registry_url/image_name:tag>
```

## Sensitive data
- Do not put password, secrets, tokens, sensitive info to docker images directly
- loading parameters via cli can still expose if you check running container process
- create env file is the best
- Example: docker run -itd --env-file=db-varialbes --name my_db_cont db_image
- after code inside container can use them as global ENV variables

## Networking
- Supported Network Drives for single host
 1. Bridge - networking on host only and bridge use NAT to communicate out of server with internet - no server to server communication
 1. Host - all containers use same phys interfaces - containers use the IP directly from interface - app distinguished based on ports (must be unique)
 1. Overlay - encpsulate to VXLAN (kernel) - docker manage the control plane
 1. Macvlan - ip per container - no nat, no encp - require a lot of manual config

- Commands to create networks
- Bridge:
```shell
# docker network create -d bridge <network_name>
```
- Host - create containers with network type host
```shell
# docker container creaete ... --network=host
```
- Overlay: - TBD
- Macvlan:
```shell
# docker network create -d macvlan --subnet=<subnet/mask> --gateway=<gw_ip> -o parent=<interface> <network_name>
```

## Run containers in specific network
- To run them in network use: --network=<network_name>

## Network Plugins
- Extend networking capabilities for docker
- Helps to interconnect host on multiple servers
- Common examples: Contiv (Cisco Opensource) - used with ACI, Weave, Kuryr - openstack

## Docker Compose
- Run multiple containers, create bridges, add containers to networks
- Can support grouping and based on that assign to network, like frontend, backend...
- defined by yaml file
- Run: docker-compose up -d (-d detached, deamon mode)
- Docker compose consists:
 1. services - contains info about how to build containers, env variables, dockerfile locations, ...
 1. networks - contains info aobut network types and names

- Don't forget to use env variables in dedicated files
- reffer in yaml file as: env_file: "filename"