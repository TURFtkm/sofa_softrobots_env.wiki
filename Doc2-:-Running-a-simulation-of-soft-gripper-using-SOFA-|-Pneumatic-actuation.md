# S.1. Create volume mesh file and surface mesh file
1. Use your favorite software to create your model. <br>
Export in .stp(.step) and .stl format. <br>

**--- note : Make sure the units of the export are in [mm] ! ---**

model_1 : body <br>
![body](https://user-images.githubusercontent.com/96818662/147877916-0e07bfa2-e676-4c32-8836-5f9cdac49c83.png)

model_2 : chamber <br>
![chamber](https://user-images.githubusercontent.com/96818662/147877922-2e6a1d80-99a9-40fc-b3bc-ede5907769fc.png)

2. 3d mesh <br>
`$ gmsh`
Import STEP file from the tab above the Gmsh window
Tools > Options > Mesh > 2D element faces : ON
3d mesh from the tree on left side
Modules > Mesh > 3D
