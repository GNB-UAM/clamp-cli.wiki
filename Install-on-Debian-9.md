Steps to get a compatible operative system with clamp-cli   

- Download Debian from www.debian.org

- Install Debian:
    
    - Graphical installer is available, but technical help may be necessary if you want to conserve a previous operative system

    - Choose whatever desktop environment. For low-end machines lightweight options are recommended. If you choose Xfce it can be configured following this instructions: www.github.com/manurs/xfce_config/tree/master/config_files/debian_basic
    
- Configure sudo command: www.github.com/manurs/guides.md/blob/master/sudo.md
    
- Install real time kernel:
```
$ sudo apt install linux-image-rt-amd64
```

- Install Comedi:
```    
$ sudo apt install git build-essential dkms automake linux-headers-rt-amd64
$ git clone hhtps://github.com/Linux-Comedi/comedi.git
$ ./comedi/autogen.sh 
$ sudo dkms add ./comedi
$ sudo dkms install comedi/0.7.76.1+20170502git-1.nodist
$ sudo depmod -a
$ sudo apt install libcomedi0 libcomedi-dev
```

- Download clamp-cli and compile
```
$ git clone https://github.com/manurs/clamp-cli.git
$ cd clamp-cli
$ make
```