So far, we've had success using Docker 18.06.3.

## Setup

1. Configure the amd64 Docker PPA following [the latest instructions](https://docs.docker.com/engine/install/ubuntu/)
2. Install the Docker packages:
```
sudo apt-get update
sudo apt-get install docker-ce
```
3. Images take a lot of space, so move `/var/lib/docker` to Kuri's microSD card and symlink the data back into place:
```
sudo service docker stop
sudo umount /var/lib/docker
sudo mv /var/lib/docker /mayfield/data/docker
sudo ln -s /mayfield/data/docker /var/lib/docker 
sudo service docker start
```


## Usage

The general workflow of running ROS within a Docker container is:
1. Create a **separate workspace** for any nodes you will use within the Docker container.
2. Create a directory with two files: `Dockerfile` and `entrypoint.sh` (see an example below).
3. Build the Docker container (only do this when the `Dockerfile` and/or `entrypoint.sh` have changed).
4. Run the Docker container.
5. Build the workspace inside the Docker container.
6. From _outside the Docker container_, `roslaunch kuri_launch kuri.launch`.
7. From _inside the Docker container_, run your the ROS nodes.

(Note that `tmux` is a convenient way to maintain multiple terminals on Kuri, some inside and some outside the Docker container.)

We go into more details about some of the steps below.

### The Dockerfile and entrypoint.sh

You can run any version of ROS inside a container. See [OSRF's official base-images](https://hub.docker.com/_/ros) as a starting point. Note that communication between nodes running on different versions of ROS is contingent upon the nodes sharing message definitions for the topic. In practice, most core messages have not changed in ROS1 versions since Indigo.

Here's an example `Dockerfile` that extends the `ros:melodic` image:
```
FROM ros:melodic
RUN apt update && \
apt-get install -y -qq iputils-ping \
libboost-all-dev \
ros-melodic-catkin \
ros-melodic-geometry-msgs \
ros-melodic-message-generation \
ros-melodic-message-runtime \
ros-melodic-rosbash \
ros-melodic-roscpp \
ros-melodic-roslaunch \
ros-melodic-rospy \
ros-melodic-std-msgs \
ros-melodic-tf2-ros
COPY ./entrypoint.sh /
ENTRYPOINT ["/entrypoint.sh"]
CMD ["bash"]
```

where the `entrypoint.sh` looks something like:
```
#!/bin/bash
set -e

source "/opt/ros/$ROS_DISTRO/setup.bash"
export ROS_MASTER_URI=http://127.0.0.1:11311
export ROS_IP=127.0.0.01
unset ROS_HOSTNAME
exec "$@"
```

Note that `entrypoint.sh` may have to be executable: `chmod +x entrypoint.sh`.

The packages you'll need will vary, so add whatever turns out to be necessary. For final images, you'll want to copy in your built package, but we don't have instructions for that yet.

### Building Containers

You must build the container everytime the `Dockerfile` or `entrypoint.sh` changes. First, select a name for your image (we use `my-image` below). Then, navigate to the directory with `Dockerfile` and `entrypoint.sh` and run:

```
sudo docker build -t my-image .
```

### Running Containers

Docker isolates containers by default, which will prevent communication with ROS resources running on the outside. Use `host` networking to disable this. If you're actively developing the code that will run in the container, you'll also want to mount your workspace inside. Here's an invocation that does both:

```
sudo docker run --rm --network host -v /home/mayfield/workspaces/my_workspace:/workspace -it my-image
```
You'll get a shell that's already run through the image entrypoint (where you've already configured environment variables and potentially sourced ROS), and you're set to build the workspace and launch nodes.

Note that any other files that you want to access from the host machine (e.g., AWS configuration files) must also be added into the Docker container with additional `-v` flags.

### Saving/Loading/Transporting Images

When developing locally, it can be useful to prepare an image and send it directly to the robot for testing. On the development machine:
```
docker save -o my-image.tar.gz my-image
rsync my-image.tar.gz mayfield@robot-host:/mayfield/data
```

Then to load the image on the robot side:
```
sudo docker load -i /mayfield/data/my-image.tar.gz
```

### Local Network Development with Docker

Docker containers are known to be unable to access `.local` networks (see [this relevant GitHub issue](https://github.com/ianblenke/docker-avahi/issues/2)). Therefore, if you are also using ROS nodes that run on a remote computer, and want the roscore to communicate with both that remote computer _and_ with nodes running inside the Docker container, you must use Kuri's IP address instead of hostname on all computers running ROS (i.e., use `ROS_IP` instead of `ROS_HOSTNAME`).

## Additional Resources

The [Docker documentation](https://docs.docker.com/) is very good and should be able to help with many questions/concerns.