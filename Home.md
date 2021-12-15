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

***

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

## Installing OpenCV 3.4.4
Link : [Install OpenCV 3.4.4 on Ubuntu 18.04](https://learnopencv.com/install-opencv-3-4-4-on-ubuntu-18-04/) <br/>

Paste All the Code on Textbox to Terminal <br/>
Do it until Step 5 <br/> <br/>
In the Last Step 5, Before do `make -j4`, Check first your Core Processor with typing `nproc` in Terminal. <br/>
The Numbers that Come Out will be your Core Processor, Use `make -j4` that 4 changes to your Core Processor to Faster Process. <br/> <br/>

## Installing Cuda
Link : [Cuda Toolkit 10.2 Download](https://developer.nvidia.com/cuda-10.2-download-archive?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=deblocal)

<br/>
Atau bisa dengan Membuka Link [Cuda Toolkit](https://developer.nvidia.com) dengan Konfigurasi sebagai Berikut <br/> <br/>
![Cuda](https://drive.google.com/file/d/1j7A-l1m-VEwNWgPIR8FKbWnhrbYyQuaz/view?usp=sharing)