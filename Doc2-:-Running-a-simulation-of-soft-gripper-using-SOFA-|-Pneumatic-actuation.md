This document is for those who have read doc1.  

# S.0. Create volume mesh file and surface mesh file
1. Use your favorite software to create your model.  
Export in .stp(.step) and .stl format.  

**--- note : Make sure the units of the export are in [mm] ! ---**

model_1 : body  
![body](https://user-images.githubusercontent.com/96818662/147877916-0e07bfa2-e676-4c32-8836-5f9cdac49c83.png)

model_2 : chamber  
![chamber](https://user-images.githubusercontent.com/96818662/147877922-2e6a1d80-99a9-40fc-b3bc-ede5907769fc.png)

2. 3d mesh  
`$ gmsh`  
Import STEP file from the tab above the Gmsh window.  
The size of the element can be set in the following items.  
`Tools > Options > Mesh > General > Min/Max element size`  
This time, set the element size to 3 mm.

![mesh_size](https://user-images.githubusercontent.com/96818662/147881682-f2ef53ad-5890-4eb2-ab01-f4d754befeae.png)  

mesh_model_1 : body
![body_mesh](https://user-images.githubusercontent.com/96818662/147882075-7213f719-8339-4c63-ba61-8d1236977b27.png)

mesh_model_2 : chamber
![chamber_mesh](https://user-images.githubusercontent.com/96818662/147882083-9628fa4b-85a4-440c-8226-d660473077bf.png)

3. Export to volume mesh file  


# S.1. Load mesh model and Create object 
1. Create body model  
Use this sample file : 