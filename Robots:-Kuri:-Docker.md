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

### Useful Images

You can now run any version of ROS inside a container. See [OSRF's official base-images](https://hub.docker.com/_/ros) as a starting point. Note that communication between nodes running on different versions of ROS is contingent upon the nodes sharing message definitions for the topic. In practice, most core messages have not changed in ROS1 versions since Indigo.

Here's an example extension of the `ros:melodic` image:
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
The packages you'll need will vary, so add whatever turns out to be necessary. For final images, you'll want to copy in your built package, but we don't have instructions for that yet.

### Running Containers

Docker isolates containers by default, which will prevent communication with ROS resources running on the outside. Use `host` networking to disable this. If you're actively developing the code that will run in the container, you'll also want to mount your workspace inside. Here's an invocation that does both:

```
sudo docker run --rm --network host -v /home/mayfield/workspaces/my_workspace:/workspace -it my-image
```
You'll get a shell that's already run through the image entrypoint (where you've already configured environment variables and potentially sourced ROS), and you're set to build the workspace and launch nodes.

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

