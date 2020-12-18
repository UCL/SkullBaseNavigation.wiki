# List of software installed on Alienware Laptop

## Essential software for running the SBN application

### [3D Slicer](https://download.slicer.org/)

GPU Rendering is preferred in Slicer (CPU can be laggy). To enable for Alienware laptop:

https://discourse.slicer.org/t/can-i-choose-which-gpu-to-use/3149

Then enable GPU Rendering by default in Slicer:
Edit -> Application Settings -> Volume Rendering

### Slicer Extensions

__Slicer IGT Extension__  
In Slicer go to _View Menu -> Extension Manager_. Search for and install _SlicerIGT_ package.

__Slicer OpenIGTLink Extension__  
If using a version of Slicer higher than 4.8.1, the SlicerOpenIGTLink extensions should also be installed. This is because the OpenIGTLinkIF module is not included by default.



### PLUS

A specific, password protected, version is needed, available [here](http://perk-software.cs.queensu.ca/plus/packages/stable/PlusApp-StealthLink.zip).
This has support for the StealthLink, BK5000 and Ultrasonix machines.