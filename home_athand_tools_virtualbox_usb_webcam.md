# VirtualBox USB webcam | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/tools/virtualbox/usb_webcam

**Path:** home/athand/tools/virtualbox/usb_webcam

---

VirtualBox USB Webcam

Host Webcam passthrough into Ubuntu Guest

需要安装：

VirtualBox-7.0.14-161095-Win.exe
Oracle_VM_VirtualBox_Extension_Pack-7.0.14.vbox-extpack

USB设备需要设置成 USB 3.0 xHCI控制器

进入ubuntu下， lsusb查看usb是否直通到ubuntu vm

guvcview或者cheese打开webcam，能够打开这个摄像头

FAQ
VirtualBox虚拟机中安装OpenCL
https://blog.csdn.net/qq_40456702/article/details/134283013
当前VM里面仿真的GPU外设的型号是：VMware SVGA II Adapter
目前只要AMD SDK支持，Intel SDK不支持
https://askubuntu.com/questions/809450/installing-opencl-for-svga-ii-adapter
VirtualBox实现宿主机访问虚拟机以及虚拟机联网的方法
https://blog.csdn.net/ljss321/article/details/53589806

 