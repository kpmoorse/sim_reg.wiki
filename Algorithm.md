**Core Algorithm for Naive ICP**
* Repeat until convergence:
  * Estimate correspondence via nearest neighbor search
  * Estimate transform between point clouds via linear regression
  * Apply transform to model
* Return estimated transform

![Naive ICP demo](https://media.giphy.com/media/9FXzZoWxpWUf1bv1Py/giphy.gif)  
![Linear transform eqn1](http://mathurl.com/yaw928gk.png)
![Linear transform eqn2](http://mathurl.com/ycnxby99.png)