# S.0. Preparing the environment
* Environment : VM VirtualBox
* Guest OS : ubuntu18.04.5


# S.1. SOFA constraction
1. Download the binaries of SOFA with SoftRobots plugins from  [GitHub(SoftRobots)](https://github.com/SofaDefrost/SoftRobots/releases)  
(I downloaded **SOFA_v20.12.02_Defrost_Linux.zip**)  
`/home/user/sofa`

2. Install **libopengl0**  
`$ sudo apt install libopengl0`  

3. Install the necessary packages  
`$ sudo add-apt-repository ppa:deadsnakes/ppa`  
`$ sudo apt-get update`  
`$ sudo apt install python2.7-dev python-pip`  
`$ python2.7 -m pip install --upgrade "pip < 21.0" && python2.7 -m pip install "numpy < 1.17" "scipy < 1.3"`  

4. Launch **runSofa**  
`$ ./sofa/bin/runSofa`  

5. Manage plugins <br>
Add a plugin from the tab above the sofa window  
`Edit > Plugin Manager... > Add...`  
`/home/sofa/share/sofa/plugins/SofaPython/lib/libSofaPython.so`  
`/home/sofa/share/sofa/plugins/SoftRobots/lib/libSoftRobots.so`  
`/home/sofa/share/sofa/plugins/STLIB/lib/libSTLIB.so`  

![plugin_manager](https://user-images.githubusercontent.com/96818662/147663106-7de8c20f-3434-4e1e-b85c-00c863bb478c.png)


# S.2. Create volume mesh file and surface mesh file
1. Create a model in 3dCAD (Inventor, SolidWorks, FreeCad, ...)  
Use your favorite software to create your model.  
Export in **.stp**(.step) and **.stl** format.  

**--- note : Make sure the units of the export are in [mm] ! ---**  

![3dcad](https://user-images.githubusercontent.com/96818662/147666624-4ec590ca-b4e8-4c41-9a45-6cd4551b7d2c.png)

2. Get the software you need to mesh  
Here I will use [gmsh](https://gmsh.info).  
`$ cd ~/Downloads`  
`$ wget https://gmsh.info/bin/Linux/gmsh-4.9.2-Linux64.tgz`  
`$ tar zxvf gmsh-4.9.2-Linux64.tgz`  
`$ cd gmsh-4.9.2-Linux64`  
`$ sudo su`  
`$ cp bin/gmsh /usr/bin/`  
`$ cp -r share/doc/gmsh /usr/share/doc/`  
`$ cp share/man/man1/gmsh.1 /usr/share/man/man1/`  
`$ gmsh -version`  

2. Run Gmsh  
`$ gmsh`  
Import STEP file from the tab above the Gmsh window  
`File > Merge...`  

3. Mesh setting  
Import STEP file from the tab above the Gmsh window  
`File > Merge...`
To make the elements more visible, you can change the settings.  
`Tools > Options > Mesh > 2D element faces : ON`  
The size of the element can be set in the following items.  
`Tools > Options > Mesh > General > Min/Max element size`  


![mesh_size](https://user-images.githubusercontent.com/96818662/147881682-f2ef53ad-5890-4eb2-ab01-f4d754befeae.png)

![gmsh_3dmesh2](https://user-images.githubusercontent.com/96818662/147673320-e52705d0-d599-427a-bfcb-d00309507f17.png)


4. 3d mesh
3d mesh from the tree on left side  
`Modules > Mesh > 3D`  

![mesh_3d](https://user-images.githubusercontent.com/96818662/147673486-c429a129-1352-4bc1-a131-345c84dbab5b.png)

5. Export to volume mesh file  
Export in **.vtk** format.  
`File > Export...`  
`Format : Mesh-VTK(*.vtk), Filename : filename.vtk`  
`VTK Options : Format : Binary`  


# S.3. Check the meshed model
1. Create **.pyscn** file for checking **volume mesh file (.vtk)**  
Use this sample file : ["mesh_check.pyscn"](https://github.com/TURFtkm/sofa_softrobots_env/blob/main/mesh_check.pyscn).  

**--- note : If you use your own pyscn, don't forget to write the following two lines first! ---**  
`import sys`  
`sys.path.append("/home/takumi/sofa/plugins/STLIB/python")`  

2. Load and run pyscn

![mesh_pyscn](https://user-images.githubusercontent.com/96818662/147675361-135c3657-86d6-41fd-ba77-d9d80bded4be.png)

3. Create **.pyscn** file for checking the consistency of the coordinate systems of **volume mesh file (.vtk)** and **surface mesh file (.stl)**  
Use this sample file : ["volume_surface_check.pyscn"](https://github.com/TURFtkm/sofa_softrobots_env/blob/main/volume_surface_check.pyscn).  

4. Load and run pyscn  
If successful, it will look like this.  

![vol_sur_check2](https://user-images.githubusercontent.com/96818662/147680130-ac32e37c-e42f-4438-b605-a12fe800f72d.png)

* Failure Example 1 : The orientation of the coordinate system is different  
Recheck your modeling coordinate system.  

![vol_sur_check3](https://user-images.githubusercontent.com/96818662/147681721-1e743526-bbc7-469d-9dcb-ca60a6a1d0ab.png)

* Failure Example 2 : There is a gap between the coordinates of Volume mesh model and Surface mesh model.  
This may be due to the fact that you are exporting .stl in 3d print mode.  
Please follow the steps below to export.  
`File > Export > CAD Format > format : .stl`  

![vol_sur_check](https://user-images.githubusercontent.com/96818662/147681819-18a9f835-b5e2-4345-b3f2-3fb4c2231953.png)  


# S.4. Simulate soft finger with cable
1. Create a cable  
Use this sample file : ["cable2.json"](https://github.com/TURFtkm/sofa_softrobots_env/blob/main/cable2.json).  
Determine the coordinates of the cable from the dimensions of the model.  

![cable](https://user-images.githubusercontent.com/96818662/147691793-65eae474-4b93-4cbc-b0dd-011510aa1c5e.png)

2. Simulate single soft gripper  
Use this sample file : ["finger2_cable.pyscn"](https://github.com/TURFtkm/sofa_softrobots_env/blob/main/finger2_cable.pyscn).  

![grip_one1](https://user-images.githubusercontent.com/96818662/147692498-5647fa0c-a22c-4046-931c-bbd8fecdbbff.png)
![grip_one2](https://user-images.githubusercontent.com/96818662/147692531-6af04ba7-90e8-42ac-82aa-7dd0e06a1b15.png)


# S.5. Simulate soft gripper with cable
1. Move fingers  
Use this sample file : ["triple_fingers.pyscn"](https://github.com/TURFtkm/sofa_softrobots_env/blob/main/triple_fingers.pyscn), ["finger2.py"](https://github.com/TURFtkm/sofa_softrobots_env/blob/main/finger2.py), ["gripper2.py"](https://github.com/TURFtkm/sofa_softrobots_env/blob/main/gripper2.py)  
"i" option, it will be automatically requested when "gripper2.py" is changed.  
`$ ./runSofa -i`  
Press `Ctrl` and `+`or`-` to operate the finger.  

![gripper](https://user-images.githubusercontent.com/96818662/147696883-85f79912-4a42-44ed-bcee-8b5221e101f1.png)  

2. Grasping a object  
Use this sample file : ["grasping.pyscn"](https://github.com/TURFtkm/sofa_softrobots_env/blob/main/grasping.pyscn)  
Press `Ctrl` and `+`or`-` to operate the finger.  
Press `Ctrl` and `Arrow key` to move the gripper.  

![grasping](https://user-images.githubusercontent.com/96818662/147734848-d927af56-1aab-4b7a-aea0-684355bbb806.gif)  

