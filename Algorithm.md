### Core Algorithm for Naive ICP
* Repeat until convergence:
  * Estimate correspondence via nearest neighbor search
  * Estimate transform between point clouds via linear regression
  * Apply transform to model
* Return estimated transform

<table>
  <tr>
    <th><img src="https://media.giphy.com/media/9FXzZoWxpWUf1bv1Py/giphy.gif" alt="Naive ICP demo" width="400"/></th>
    <th><img src="http://mathurl.com/yaw928gk.png" alt="Linear Transform eqn1"/>
    <br><br>
    <img src="http://mathurl.com/ycnxby99.png" alt="Linear Transform eqn2"/></th>
  </tr>
</table> 

Model (M) and Scene (S) are represented as Nx3 matrices, where each row represents a point in R<sup>2</sup>, with unity appended to allow for offsets (translations) in the estimated transform (T). Normally, finding T via linear regression could be done more easily using a built-in function, but the matrix formulation shown above will be important for the extensions which will be proposed below.

### Motivation for Weighted Least Squares

For neural data, robust methods exist to extract individual neuron footprints via either image segmentation or functional correlation. However, basic registration methods like naive ICP often fail to converge to the desired solution due to their roughly periodic (hex-packed) structure, which regularly causes "off-by-one" errors.

<table>
  <tr>
    <th><img src="http://i67.tinypic.com/1g62hu.png" alt="Real Model Image" width="300"/></th>
    <th><img src="http://i67.tinypic.com/141qtf9.png" alt="Real Scene Image" width="300"/></th>
    <th><img src="http://i68.tinypic.com/2872gg.png" alt="Overlaid Point Clouds" width="300"/></th>
  </tr>
</table> 

By inserting a diagonal weight matrix into the Naive ICP formulation, we gain an extra degree of freedom which can be used to guide the algorithm away from the local minima associated with "off-by-one" errors.

<img src="http://i66.tinypic.com/33jr2g2.png" alt="Weighted Least Squares Formulation" width="300"/>

### Weighting by Image Similarity

When the original images are reduced to point clouds for registration, all of the image information is wasted. Rather than throwing that data away, we can instead use it to generate similarity values which can be used to populate the weight matrix. First, we extract a uniform ROI of image data around each neuron centroid and decompose it into its Zernike moments, which have the desirable properties of being orthogonal and rotation-invariant.

<img src="http://i67.tinypic.com/20faobb.png" alt="Zernike moment demo" width="900"/>

Then, for each pair of estimated corresponding points, we generate a "similarity" value between the two vectors of Zernike moments. There are many principled ways of generating this value, including mutual information, but we use a simple correlation metric from signal processing because it is intuitive and effective.

<table>
  <tr>
    <th><img src="http://i65.tinypic.com/hwjrxd.png" alt="Zernike moment plot" width="300"/></th>
    <th> Correlation <br> <img src="http://i64.tinypic.com/a3fev7.png" alt="Signal processing correlation" width="300"/>
    <br><br>
    Mutual Information <br> <img src="http://i66.tinypic.com/fkvcw4.png" alt="Mutual Information" width="300"/></th>
  </tr>
</table> 