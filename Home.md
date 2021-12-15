# Setup PC Zotac
## Configure Bios
* Boot Mode : Legacy
* Fan Start PWM : 30%
* Fan High PWM : 75 %
* Turn On Turbo Mode

## How to Install Ubuntu 18.04 
1. Choose US Language
2. Don't Connect to Network
3. Choose Minimal Installation Check the Third Party Checkbox
4. Choose Erase Disk and Install Ubuntu (Different Device > Different Allocation Disk)
5. Set Time to Jakarta
6. Set Username and Password (Depend on User)

# Ubuntu Setup
## First Setup after Reboot
1. Install Chrome Browser (Optional)
2. Open Terminal <br/>
Press Ctrl + Alt + T at one Time <br/>
`sudo apt-y update` <br/>
`sudo apt-y upgrade`
3. Open Software & Updates
4. Choose Additional & Updates
5. Choose Nvidia-driver-460-server (Zotac) then Apply Changes
6. Reboot
7. Make Sure in Setting > Details, The VGA Hardware is Shown

## Install OpenCV 3.4.4
Source : [Install OpenCV 3.4.4 on Ubuntu 18.04](https://learnopencv.com/install-opencv-3-4-4-on-ubuntu-18-04/)

* Open Terminal <br/>
`echo "OpenCV installation by learnOpenCV.com"` <br/>
`cvVersion="3.4.4"` <br/>
`rm -rf opencv/build` <br/>
`rm -rf opencv_contrib/build` <br/>
`mkdir installation` <br/>
`mkdir installation/OpenCV-"$cvVersion"` <br/>
`cwd=$(pwd)` <br/>
`sudo apt -y update` <br/>
`sudo apt -y upgrade` <br/>

`sudo apt -y remove x264 libx264-dev` <br/>
`sudo apt -y install build-essential checkinstall cmake pkg-config yasm` <br/>
`sudo apt -y install git gfortran` <br/>
`sudo apt -y install libjpeg8-dev libpng-dev` <br/>
`sudo apt -y install software-properties-common` <br/>
`sudo add-apt-repository "deb http://security.ubuntu.com/ubuntu xenial-security main"` <br/>
`sudo apt -y update` <br/>
`sudo apt -y install libjasper1` <br/>
`sudo apt -y install libtiff-dev` <br/>
`sudo apt -y install libavcodec-dev libavformat-dev libswscale-dev libdc1394-22-dev` <br/>
`sudo apt -y install libxine2-dev libv4l-dev` <br/>
`cd /usr/include/linux` <br/>
`sudo ln -s -f ../libv4l1-videodev.h videodev.h` <br/>
`cd "$cwd"` <br/>

`sudo apt -y install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev` <br/>
`sudo apt -y install libgtk2.0-dev libtbb-dev qt5-default` <br/>
`sudo apt -y install libatlas-base-dev` <br/>
`sudo apt -y install libfaac-dev libmp3lame-dev libtheora-dev` <br/>
`sudo apt -y install libvorbis-dev libxvidcore-dev` <br/>
`sudo apt -y install libopencore-amrnb-dev libopencore-amrwb-dev` <br/>
`sudo apt -y install libavresample-dev` <br/>
`sudo apt -y install x264 v4l-utils` <br/>
`sudo apt -y install libprotobuf-dev protobuf-compiler` <br/>
`sudo apt -y install libgoogle-glog-dev libgflags-dev` <br/>
`sudo apt -y install libgphoto2-dev libeigen3-dev libhdf5-dev doxygen` <br/>

`sudo apt -y install python3-dev python3-pip python3-venv` <br/>
`sudo -H pip3 install -U pip numpy` <br/>
`sudo apt -y install python3-testresources` <br/>
`cd $cwd` <br/>
`python3 -m venv OpenCV-"$cvVersion"-py3` <br/>
`echo "# Virtual Environment Wrapper" >> ~/.bashrc` <br/>
`echo "alias workoncv-$cvVersion=\"source $cwd/OpenCV-$cvVersion-py3/bin/activate\"" >> ~/.bashrc` <br/>
`source "$cwd"/OpenCV-"$cvVersion"-py3/bin/activate` <br/>
`pip install wheel numpy scipy matplotlib scikit-image scikit-learn ipython dlib` <br/>
`deactivate` <br/>

`` <br/>
`` <br/>
`` <br/>
`` <br/>
`` <br/>
`` <br/>
`` <br/>
`` <br/>
`` <br/>
`` <br/>
`` <br/>


***