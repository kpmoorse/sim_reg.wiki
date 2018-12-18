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