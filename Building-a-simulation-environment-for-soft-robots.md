# S0. Preparing the environment
* Environment : VM VirtualBox
* Guest OS : ubuntu18.04.5

# S1. SOFA constraction
1. Download the binaries of SOFA with SoftRobots plugins from  [GitHub](https://github.com/SofaDefrost/SoftRobots/releases) (I downloaded **SOFA_v20.12.02_Defrost_Linux.zip**) <br>
`/home/user/sofa`

2. Install **libopengl0** <br>
`$ sudo apt install libopengl0`

3. Install the necessary packages <br>
`$ sudo add-apt-repository ppa:deadsnakes/ppa` <br>
`$ sudo apt-get update` <br>
`$ sudo apt install python2.7-dev python-pip` <br>
`$ python2.7 -m pip install --upgrade "pip < 21.0" && python2.7 -m pip install "numpy < 1.17" "scipy < 1.3"` <br>

4.Launch **runSofa**
`VirtualBox:~/sofa$ ./bin/runSofa`


