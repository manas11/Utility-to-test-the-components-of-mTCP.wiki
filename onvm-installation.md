
Install onvm and get the onvm network manager running 
```
sudo apt-get install build-essential linux-headers-$(uname -r) git

sudo apt-get install libnuma-dev

sudo apt-get update

git clone https://github.com/sdnfv/openNetVM

cd openNetVM

git checkout master

git submodule sync

git submodule update --init

echo export ONVM_HOME=$(pwd) >> ~/.bashrc 

cd dpdk
	
echo export RTE_SDK=$(pwd) >> ~/.bashrc 

cd ..

cd export 

```	
