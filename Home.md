Welcome to the Advanced supervised PCA function SupervisedPCA Wiki
## Contents
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L1"><b>Problem</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L2"><b>Property of Laplacian matrix</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L3"><b>Advanced supervised PCA</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L4"><b>Generalisation of Advanced supervised PCA</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L5"><b>Criteria of cluster validity</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L51"><b>&nbsp;&nbsp;&nbsp;&nbsp;Caliński and Harabasz index</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L52"><b>&nbsp;&nbsp;&nbsp;&nbsp;The Davies - Bouldin index</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L53"><b>&nbsp;&nbsp;&nbsp;&nbsp;The Dunn index family</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L54"><b>&nbsp;&nbsp;&nbsp;&nbsp;Fuzzy hypervolume</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L55"><b>&nbsp;&nbsp;&nbsp;&nbsp;The Xie - Beni index</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L56"><b>&nbsp;&nbsp;&nbsp;&nbsp;The Fukuyama - Sugeno index</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L6"><b>Cluster separation with Advanced supervised PCA</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L61"><b>&nbsp;&nbsp;&nbsp;&nbsp;Artificial set 1</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L62"><b>&nbsp;&nbsp;&nbsp;&nbsp;Artificial set 2</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L63"><b>&nbsp;&nbsp;&nbsp;&nbsp;Breast cancer data set</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L7"><b>Method behaviour investigation</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#Lref"><b></a><br>References

## <a name="L1">Problem
Let us consider set of points 
<img height=25 src="https://github.com/Mirkes/SupervisedPCA/blob/master/WikiFigures/form01_X.png"/>
with several labels (classes). We want to find linear manifold in which distances between points of different classes are big and distances between points of the same class are small.

We use approach of Laplacian matrix, described in [1]. 

## <a name="L2">Property of Laplacian matrix
Let us have Laplacian matrix <img height=25 src="https://github.com/Mirkes/SupervisedPCA/blob/master/WikiFigures/form02_Lambda.png"/>:

<img height=60 src="https://github.com/Mirkes/SupervisedPCA/blob/master/WikiFigures/form03_1.png"/>

Let us have data matrix <img height=25 src="https://github.com/Mirkes/SupervisedPCA/blob/master/WikiFigures/form01_X.png"/>. Each vector <i>x<sup>i</sup></i> is row of matrix _X_.

For any <i>x=</i>(<i>x</i><sup>1</sup>,…,<i>x</i><sup><i>n</i></sup>) we can calculate

<img height=330 src="https://github.com/Mirkes/SupervisedPCA/blob/master/WikiFigures/form04_2.png"/>

After applying the property (1) we have

<img height=450 src="https://github.com/Mirkes/SupervisedPCA/blob/master/WikiFigures/form05_3.png"/>

Now we can calculate

<img height=150 src="https://github.com/Mirkes/SupervisedPCA/blob/master/WikiFigures/form06_4.png"/>



## <a name="L3">Advanced supervised PCA
## <a name="L4">Generalisation of Advanced supervised PCA
## <a name="L5">Criteria of cluster validity
### <a name="L51">Caliński and Harabasz index
### <a name="L52">The Davies - Bouldin index
### <a name="L53">The Dunn index family
### <a name="L54">Fuzzy hypervolume
### <a name="L55">The Xie - Beni index
### <a name="L56">The Fukuyama - Sugeno index
## <a name="L6">Cluster separation with Advanced supervised PCA
### <a name="L61">Artificial set 1
### <a name="L62">Artificial set 2
### <a name="L63">Breast cancer data set
## <a name="L7">Method behaviour investigation
## <a name="Lref">References

