Welcome to the baremetal-plic wiki!
This introduction describes how to setup spike isa simulation env. You can use this env to evaluate your algorithm.  
1.   get tool-chain repo from github  
git clone https://github.com/riscv/riscv-tools.git  
2.   get submodules  
`git submodule update --init --recursive`  
3.   set env  
`export RISCV=/path/to/install/riscv/toolchain`  

4.   install dependency libraries  
`sudo apt-get install autoconf automake autotools-dev curl libmpc-dev libmpfr-dev libgmp-dev libusb-1.0-0-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev device-tree-compiler pkg-config libexpat-dev`  

5.   run `./build.sh`  

6.   update your `$PATH`  
`export PATH=$RISCV/bin:$PATH`  

7.   get a sample code for test  
`git clone this project`  

8.   compile your sample code   
`make all`  

9.   run spike to simulate your hwacha elf  
`spike baremetal-example.out`  

10.    you can modify your isa setting in makefile and spike command line  
`ISA = rv32imafcd`  
`spike --isa=rv32imafcd`  

11.   you can use mcycle to estimate your algorithm, but remember, this is calculated by isa simulation, which means no cache miss/instruction branch stall  

12.   you can use `spike -d` in command line interactive debug mode  

**How to debug**  
1. install eclipse    
2. create debug configuration in eclipse for spike  
  ![](https://github.com/ShuyunJia/baremetal-plic/blob/master/images/image0.png)
3. set arguments to spike  
 ![](https://github.com/ShuyunJia/baremetal-plic/blob/master/images/image1.png)
4. press debug configuration button 
5. add expressions  
![](https://github.com/ShuyunJia/baremetal-plic/blob/master/images/image2.png)
6. resume run and type spike debug options in console  
  ![](https://github.com/ShuyunJia/baremetal-plic/blob/master/images/image3.png)