# Installing CUDA
Run the following commands:
```sh
$ sudo apt-get update && sudo apt-get upgrade
$ sudo apt-get install build-essential
$ wget http://developer.download.nvidia.com/compute/cuda/7_0/Prod/local_installers/cuda_7.0.28_linux.run
```

This package also includes an NVIDIA proprietary driver. Now we extract the CUDA 7.0 installer:
```sh
$ chmod +x cuda_7.0.28_linux.run
$ mkdir nvidia_installers
$ ./cuda_7.0.28_linux.run -extract=`pwd`/nvidia_installers
$ cd nvidia_installers
$ sudo ./cuda-linux64-rel-7.0.28-19326674.run
$ sudo ./cuda-samples-linux-7.0.28-19326674.run
```

Compile and test the samples:
```sh
$ cd /usr/local/cuda/samples/
$ sudo make
$ cd 1_Utilities/deviceQuery/
$ sudo ./deviceQuery
```
# Installing cuDNN

To download cuDNN you must register with NVIDIA’s Accelerated Computing Developer Program. Do so here https://developer.nvidia.com/cudnn. Select cuDNN v4 Library for Linux and download it to the home folder of your local machine. 
```sh
$ tar -zxf cudnn-7.0-linux-x64-v4.0-prod.tgz
$ cd cuda
$ sudo cp lib64/lib* /usr/local/cuda/lib64/
$ sudo cp include/cudnn.h /usr/local/cuda/include/
```

Now we update your path variables. Run ```nano ~/.bashrc``` and add the following lines:
```sh
export PATH=$PATH:/usr/local/cuda-7.0/bin
export LD_LIBRARY_PATH=:/usr/local/cuda-7.0/lib64
```

Login with root user:

```sh
$ sudo su
$ echo "/usr/local/cuda-7.0/lib64" > /etc/ld.so.conf.d/cuda.conf
$ reboot
```
# Installing Caffe

Install the dependencies:
```sh
$ sudo apt-get install -y libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libboost-all-dev libhdf5-serial-dev protobuf-compiler gfortran libjpeg62 libfreeimage-dev libatlas-base-dev git python-dev python-pip libgoogle-glog-dev libbz2-dev libxml2-dev libxslt-dev libffi-dev libssl-dev libgflags-dev liblmdb-dev python-yaml python-numpy
```

Download the repository:
```sh
$ git clone https://github.com/NVIDIA/caffe.git
$ cd caffe
$ cd python
$ for req in $(cat requirements.txt); do sudo pip install $req; done

$ cd ../
$ cp Makefile.config.example Makefile.config
$ sed -i '/^# USE_CUDNN := 1/s/^# //' Makefile.config
```
Use the command htop to check how many CPU cores you have, then we can compile caffe. Execute the following commands with X as your number of CPU cores:
```sh
$ make all -jX
$ make test -jX
$ make runtest
```


## Testing Caffe
Run the following code to confirm Caffe is working properly:
```sh
$ ./data/mnist/get_mnist.sh;
$ ./examples/mnist/create_mnist.sh;
$ ./examples/mnist/train_lenet.sh;
```