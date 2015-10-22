
***
# Parameters

![](https://github.com/simonlegrand/reflector/blob/master/Image/schemaFarField.png)  

Several parameters have to be set before using the reflector application. You have to define the geometry of your problem i.e. the target plane position, the source and target size and the source and target densities.

You use a parameter file to define source and target densities and the position of the target plane. It has to respect the following rules:

Reflector parameter file  
source	path/to/source/file	width	height  
target	path/to/target/file	width	height  
e_eta   e_etax   e_etay   e_etaz  
e_xi    e_xix    e_xiy    e_xiz  
n_plan  n_planx  n_plany  n_planz  
  
All the fields are separated by tabulations. Note that the target plane is in the far field, meaning that the ensemble source+reflector are considered as a point at the origin by the target plane. The basis of (e_eta,e_ksi,n_plan) is expressed in (x,y,z) cartesian coordinates and the norm of n_plan is the distance between the target plan and the ensemble source+reflector.  
This [file](https://github.com/simonlegrand/reflector/blob/master/examples/param.txt) can be used as a starting example.