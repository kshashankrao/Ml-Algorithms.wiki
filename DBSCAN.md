# DBSCAN Algorithm Description

Density-based spatial clustering of applications with noise is a unsupervised clustering algorithm. The points are considered as inliers if it is highly densed, i.e. neighboring points are closely packed. 

Input parameters:

* Minimum number of neighboring points to be considered as inliers or core point
* Radius parameter

While developing the algorithm it is important to find the following points:

* Core point - If a point satisfies the condition of minimum number of neighboring points in the given radius.

* Points that are reachable from the core point and is within the radius.

* Some points can be reached from neighboring points but not from the core point. It is upto the user to include these points in the cluster.

* The points not reachable are outliers/noise.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/af/DBSCAN-Illustration.svg/1024px-DBSCAN-Illustration.svg.png)

Reference: https://en.wikipedia.org/wiki/DBSCAN