# Prerequisite

To run the applications, please ensure that you have met the prerequisites below. we also provided docker environment for this project

## PC / Nvidia embedded board
a. System level dependencies
- Ubuntu 18.04
- Nvidia driver >= 410.48
- ROS melodic (full-desktop version)
- Gazebo 9
- Python2.7 & Python3
- pip2 & pip3 tools
- Pytorch >= 1.2.0 & torchvision >= 0.4.0

b. Other dependencies (Please check out "Trouble shooting section" once you get installation problem.)
```bash
$ sudo apt-get install -y libavcodec-dev \
  gfortran \
  llvm-8 \
  libswscale-dev \
  libgeographic-dev \
  ros-melodic-geographic-msgs \
  ros-melodic-driver-base \
  ros-melodic-vision-opencv \
  ros-melodic-pcl-ros \
  ros-melodic-camera-info-manager \
  python-pip \
  python3-pip

$ pip2 install --user empy

$ pip3 install --user rospkg \
  empy \
  llvmlite==0.32.1 \
  numba==0.43.1 \
  scipy==1.4.1 \
  filterpy==1.4.5 \
  gdown
```

# Docker image
- TODO for PC (amd64)
- TODO for Nvidia Jetpack (arm64)