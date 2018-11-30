Welcome to the sim_reg wiki!

sim_reg is a MATLAB implementation of a "similarity-weighted" variant of the popular Iterative Closest Point (ICP) image registration algorithm. In other words, at each iteration, sim_reg checks local similarity between scene and model images, and uses those values as weights for the linear regression step of registering the corresponding point clouds.

The target application is alignment and correspondence of "functional" and "anatomical" images from the the same plane of neural fluorescence imaging, taken at different time points. Below is an overview of the structure of the program.

![script flowchart](http://i66.tinypic.com/r20pz9.png)

[**REGUI**](https://github.com/kpmoorse/im_reg/wiki/REGUI) | Primary user-called function; prompt user input to load files and format them for input to SIM_ICP2

[**SIM_ICP2**](https://github.com/kpmoorse/sim_reg/wiki/SIM_ICP2) | Core function; preprocess input data, implement similarity-weighted ICP, and provide a GUI for manual error-checking

[**EXCTRS2**](https://github.com/kpmoorse/sim_reg/wiki/EXCTRS2) | Segment input image by pixel value and extract the centroid for each value

[**SAVEDAT**](https://github.com/kpmoorse/sim_reg/wiki/SAVEDAT) | Save selected data from a structure in CSV format

[**SUBMASK**](https://github.com/kpmoorse/sim_reg/wiki/SUBMASK) | Extract a masked subset of the input image around the input centroid

[**ZERN2**](https://github.com/kpmoorse/sim_reg/wiki/ZERN2) | Calculate Zernike moments of the input image

[**VCORR**](https://github.com/kpmoorse/sim_reg/wiki/VCORR) | Calculate correlation between input vectors, robust to complex inputs

[**MINFO**](https://github.com/kpmoorse/sim_reg/wiki/MINFO) | Calculate mutual information between input vectors, assuming independence of Re(u) and Im(u) for complex inputs

---

[**MYGINPUT**](https://www.mathworks.com/matlabcentral/fileexchange/12770-myginput) | FileExchange function

[**CAIMAN**](https://github.com/flatironinstitute/CaImAn-MATLAB) | Git repository containing CNMF class

[**NoRMCorre**](https://github.com/flatironinstitute/NoRMCorre) | Git repository containing BIGREAD2 function