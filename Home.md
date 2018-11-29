Welcome to the im_reg wiki! im_reg is a matlab implementation of a "similarity weighted" variant of the popular Iterative Closest Point image registration algorithm. The target application is alignment of "functional" and "anatomical" images of the the same plane of neural fluorescence imaging, taken at different time points. Below is an overview of the structure of the program.

![script flowchart](http://i64.tinypic.com/n3oj29.png)

**REGUI**  
SR = regui(num_iters, z, fout, varargin)

The primary function called by a user.

Takes as inputs:
* num_iters: the maximum number of iterations of ICP to run before quitting (ICP will quit automatically if registration stops improving)
* z: the z-plane of the input image stack to process
* fout: the filename which will be used for saving csv-formatted output data
* varargin: a list of optional arguments to pass to SIM_ICP2

The user is prompted with a getfile ui and asked to select:
* Anatomical label matrix (.tif/.tiff): A preprocessed TIFF stack in which each cell's extent is represented by a different integer value
* Anatomical image stack (.tif/.tiff): A raw TIFF stack containing high-quality, time-averaged fluorescence data
* CNMF output (.mat): A MAT file containing a structure with a name matching the format '(?i)cnmf?' and containing output data from the [CNMF package](https://github.com/flatironinstitute/CaImAn-MATLAB)

The desired z-plane is extracted from the TIFF stacks and all input files are formatted (both in-function and via EXCTRS2) for input to the SIM_ICP2 funtion. The SIM_ICP2 function is called, and the results are saved via SAVEDAT.