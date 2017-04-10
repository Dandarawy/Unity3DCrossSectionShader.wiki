# Welcome to the Unity3DCrossSectionShader wiki!

**This project include different CG shaders that can be used to generate a cross section through the mesh**

<p align="center">
  <img src="https://dl.dropbox.com/s/tkf4qq9o069nqxm/crossSectionGithubHome2.png?dl=0">
</p>

## **Getting Started** 
_**Download the unity package from unity [Asset Store](http://u3d.as/wma) (the link will be available soon).**_ 

### How to Use:

<img align="right" src="https://dl.dropbox.com/s/8hrg8l1ga7uzbre/OnePlaneExampl.png?dl=0">

*  ***OnePlaneBSP Shader***  
This shader divide the space into two partitions, the one under the plane will be rendered, and the partition above the plane will be discarded.  

   The plane represented in the shader using:
  1. **Plane Position** in World Space  
  2. **Plane Normal** which control the orientation of the plane  

   To add a **_Hatching_** effect:
   *  Create a plane/Quad with the StencilledUnlitTexture material and assign the hatching pattern texture to it.  
   *  Make sure the Stencil mask value is the same value that is in the OnePlaneBSP (by default it is 255).
   *  Translate the plane to the same position that is assigned to the OnePlaneBSP shader material, and make its orientation consistent with the normal of the OnePlaneBSP shader material.  

      You can easily connect the Plane/Quad transform with the OnePlaneBSP material by adding a `OnePlaneCuttingController` script to the object that will be cut out, and assign the plane/quad object to it, the script will extract the position and normal from the plane and send them to the shader.

<img align="right" src="https://dl.dropbox.com/s/6rpqrgamg5bc4of/ThreeAAPlanesExample.png?dl=0">

*  ***ThreeAAPlanesBSP Shader***  
This shader uses three planes to divide the space. All fragments above the three planes will be discarded other fragments will be rendered. The three planes are oriented with the Y-Z, X-Z and X-Y planes, you can control their positions only. 

  1. Plane #1 represent Y-Z plane.   

<img align="right" src="https://dl.dropbox.com/s/7i9rw5e3z5wlbhs/ThreeAAPlanesExample2.png?dl=0">

  2. Plane #2 represent X-Z plane.   
  3. Plane #2 represent X-Y plane.   

   **This shader doesn't support hatching.**
*  ***GenericThreePlanesBSP Shader***  
This is the most generic shader in which you can control the planes position and orientation. It does not support hatching too.   
You can use `GenericThreePlanesCuttingController `script with the same way that I mentioned before for the `OnePlaneCuttingController` to extract the positions and normals from existing Quad/Plane





