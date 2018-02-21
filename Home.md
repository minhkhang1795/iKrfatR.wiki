Welcome to the iKrfatR Depth Sensing wiki! Below are instructions to run ros on the Intel Real Sense Camera.

**Step 1:** Download Source Code(zip) from [Intel-ros/realsense](https://github.com/intel-ros/realsense/releases).

**Step 2:** Unzip the file and open the `README.MD` file in Atom/Sublime/Pycharm and follow the instructions.

If the camera does not run after executing Step 2, perform the following steps because the current version (Jan 2018) of this ROS integration does not support Ubuntu LTS Kernel 4.10.0. Follow the steps below to change your kernel grade.

**Step 3:** 

a) Downgrade your Ubuntu LTS Kernel to 4.10.0-x instructions:

In terminal:
```
sudo apt-get remove linux-headers-4.13*
sudo apt-get remove linux-image-4.13*
```
To check whether the kernel is removed:
`dpkg -l | grep linux`

b) 