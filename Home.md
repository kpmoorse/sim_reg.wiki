Welcome to the im_reg wiki!

im_reg is a MATLAB implementation of a "similarity weighted" variant of the popular Iterative Closest Point image registration algorithm. The target application is alignment and correspondence of "functional" and "anatomical" images from the the same plane of neural fluorescence imaging, taken at different time points. Below is an overview of the structure of the program.

![script flowchart](http://i68.tinypic.com/2ltpwg3.png)

[**REGUI**](https://github.com/kpmoorse/im_reg/wiki/REGUI) | Primary user-called function; prompt user input to load files and format them for input to SIM_ICP2

**SIM_ICP2** | Core function; preprocess input data, implement similarity-weighted ICP, and provide a GUI for manual error-checking

**EXCTRS** | Extract centroids from input label matrix, to use as the Scene point cloud in SIM_ICP2

**SAVEDAT** | Save data from SIM_ICP2 output structure in CSV format

**SUBMASK** | Extract a masked subset of the input image around the input centroid

**ZERN2** | Calculates Zernike moments of the input image

**VCORR** | Calculates correlation between input vectors, robust to complex inputs

**MINFO** | Calculates mutual information between input vectors, assuming independence of Re(u) and Im(u) for complex inputs

---

[**MYGINPUT**](https://www.mathworks.com/matlabcentral/fileexchange/12770-myginput) | FileExchange function

[**CAIMAN**](https://github.com/flatironinstitute/CaImAn-MATLAB) | Git repository containing CNMF class

[**NoRMCorre**](https://github.com/flatironinstitute/NoRMCorre) | Git repository containing BIGREAD2 function