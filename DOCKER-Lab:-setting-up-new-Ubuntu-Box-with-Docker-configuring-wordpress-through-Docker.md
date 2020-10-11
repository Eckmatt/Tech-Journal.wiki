# Week 5: Docker

This week, I set out to configure a new ubuntu server with Docker. First, I had to figure out how to use netplan to configure a static IP, which took a while but I found a really informative video [here](https://youtu.be/HlOY1ucz_DY) that showed me what to do. TL:DR, you have to go into /etc/netplan/50 and configure your proper interface with the right address, gateway, dns, and whether or no you want DHCP. After that, I created a new sudo user on my new box (named docker01), and added dns records for it. I used [this](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04) as a guide for installing docker (tells you what prerequisites to install, adding a user to the docker group, basic intro to using the docker command)

## List of docker commands:
  ### attach      Attach local standard input, output, and error streams to a running container
  ### build       Build an image from a Dockerfile
  ### commit      Create a new image from a container's changes
  ### cp          Copy files/folders between a container and the local filesystem
  ### create      Create a new container
  ### diff        Inspect changes to files or directories on a container's filesystem
  ### events      Get real time events from the server
  ### exec        Run a command in a running container
  ### export      Export a container's filesystem as a tar archive
  ### history     Show the history of an image
  ### images      List images
  ### import      Import the contents from a tarball to create a filesystem image
  ### info        Display system-wide information
  ### inspect     Return low-level information on Docker objects
  ### kill        Kill one or more running containers
  ### load        Load an image from a tar archive or STDIN
  ### login       Log in to a Docker registry
  ### logout      Log out from a Docker registry
  ### logs        Fetch the logs of a container
  ### pause       Pause all processes within one or more containers
  ### port        List port mappings or a specific mapping for the container
  ### ps          List containers
  ### pull        Pull an image or a repository from a registry
  ### push        Push an image or a repository to a registry
  ### rename      Rename a container
  ### restart     Restart one or more containers
  ### rm          Remove one or more containers
  ### rmi         Remove one or more images
  ### run         Run a command in a new container
  ### save        Save one or more images to a tar archive (streamed to STDOUT by default)
  ### search      Search the Docker Hub for images
  ### start       Start one or more stopped containers
  ### stats       Display a live stream of container(s) resource usage statistics
  ### stop        Stop one or more running containers
  ### tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
  ### top         Display the running processes of a container
  ### unpause     Unpause all processes within one or more containers
  ### update      Update configuration of one or more containers
  ### version     Show the Docker version information
  ### wait        Block until one or more containers stop, then print their exit codes

After that, I installed Docker-Compose, and used [this](https://docs.docker.com/compose/wordpress) guide on how to set up wordpress on the server, then I ran it and used my other box to connect and finished configuring wordpress via the web client.


