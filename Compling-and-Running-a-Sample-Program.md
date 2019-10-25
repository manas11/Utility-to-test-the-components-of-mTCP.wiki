Inside the dpdk-19.08 directory
```
cd examples/helloworld/
```
Set Points to the DPDK installation directory.
```
export RTE_SDK=$HOME/dpdk-19.08 
export RTE_TARGET=x86_64-native-linux-gcc
```
if you have installed dpdk somewhere other than the home directory then
```
export RTE_SDK=$HOME/path/dpdk-19.08
```

```
ls build/app
```