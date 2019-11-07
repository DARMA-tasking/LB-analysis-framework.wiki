# Visual artifacts

## VTK
VTK is a visualization tool kit which is used in LBAF to generate visual artifacts to illustrate move counts on the basis of provided data. 

## Paraview
Paraview is another visualisation tool kit which is used in LBAF to generate animations and PNG files representing results simultaed by NodeGossiper.  

## Remarks
There is a version of VTK embedded in distributed Paraview installations. Yet, some modules useful to move counts functionnality are not compiled by default in this embedded version, when included in distributed stand-alone VTK, forcing LBAF to keep distinct both stand-alone VTK and Paraview dependencies. 