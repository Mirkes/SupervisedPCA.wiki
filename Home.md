Welcome to the Advanced supervised PCA function SupervisedPCA Wiki
## Contents
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L1"><b>PCA problem</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L15"><b>PCA generalisation</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L2"><b>Property of Laplacian matrix</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L3"><b>Advanced supervised PCA</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L4"><b>Generalisation of Advanced supervised PCA</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L5"><b>Criteria of cluster validity</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L51"><b>&nbsp;&nbsp;&nbsp;&nbsp;Cali&nacute;ski and Harabasz index</a><br>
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
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#L8"><b>Required number of PCs</a><br>
<a href="https://github.com/Mirkes/SupervisedPCA/wiki/home#Lref"><b>References</a><br>

## <a name="L1">PCA problem

Let us consider set of points <img height=25 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form01_X.png"/> where each row <i>x<sup>i</sup></i> of matrix <i>X</i> is one observation. Let us consider centred points: <img height=25 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_01.png"/>

There are four standard definitions of Principal Components (PC) [1].
Let us consider a linear manifold <i>M<sub>k</sub></i> of dimension <i>k</i> in the parametric form <i>M<sub>k</sub></i>  = {<i>v<sup>0</sup>+b<sub>1</sub>v<sup>1</sup>+...+b<sub>k</sub>v<sup>k</sup></i>|<i>b<sub>i</sub>&isin;R</i>},
 <i>v<sup>k</sup>&isin;R<sup>m</sup></i>, and {<i>v<sup>1</sup>,...,v<sup>k</sup></i>} is a set of orthonormal vectors in R<sup>m</sup>. Let us denote dot product as (·,·).

It can be easily shown that for centred data we always have <i>v<sup>0</sup></i>=0.

<b>Definition of PCA problem #1</b> (data approximation by lines and planes): PCA problem consists in finding such sequence <i>M<sub>k</sub></i>, <i>k=1,...,p</i> that the sum of squared distances from data points to their orthogonal projections on <i>M<sub>k</sub></i> is minimal over all linear manifolds of dimension <i>k</i> embedded in <i>R<sup>m</sup></i>:

<img height=77 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_f1.png"/>

<b>Definition of PCA problem #2</b> (variance maximisation): For a set of vectors <i>X</i> and for a given <i>v<sup>i</sup></i>, let us construct a one-dimensional distribution <i>B<sub>i</sub></i>={<i>b:b=</i>(<i>x,v<sup>i</sup> </i>), <i>x&isin;X</i>}. Then let us define empirical variance of <i>X</i> along <i>v<sup>i</sup></i> as var(<i>B<sub>i</sub></i>), where var() is the standard empirical variance. PCA problem consists in finding such <i>M<sub>k</sub></i> that the sum of empirical variances of <i>X</i> along <i>v<sup>1</sup>,...,v<sup>k</sup></i> would be maximal over all linear manifolds of dimension <i>k</i> embedded in <i>R<sup>m</sup></i>:

<img height=77 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_f2.png"/>

Let us consider an orthogonal complement {<i>v<sup>k+1</sup>,...,v<sup>m</sup></i>} of the basis {<i>v<sup>1</sup>,...,v<sup>k</sup></i>}. Then an equivalent definition (minimization of residue variance) is 

<img height=75 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_f3.png"/>

<b>Definition of PCA problem #3</b> (mean point-to-point squared distance maximisation): PCA problem consists in finding such sequence of <i>M<sub>k</sub></i> that the mean point-to-point squared distance between the orthogonal projections of data points on <i>M<sub>k</sub></i> is maximal over all linear manifolds of dimension <i>k</i> embedded in <i>R<sup>m</sup></i>:

<img height=90 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_f4.png"/>

Having in mind that all orthogonal projections onto lower-dimensional space lead to contraction of all point-to-point distances (except for some that do not change), this is equivalent to minimisation of mean squared distance distortion:

<img height=90 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_f5.png"/>

<b>Definition of PCA problem #4</b> (correlation cancellation): Find such an orthonormal basis {<i>v<sup>1</sup>,...,v<sup>k</sup></i>} in which the covariance matrix for <i>x</i> is diagonal. Evidently, in this basis the distributions (<i>v<sup>i</sup>,x</i>) and (<i>v<sup>j</sup>,x</i>), for <i>i&ne;j</i>, have zero correlation.

Equivalence of the above-mentioned definitions in the case of complete data and Euclidean space follows from Pythagorean Theorem and elementary algebra.

In this paper we use the third definition of PCA problem.

## <a name="L15">PCA generalisation

Standard PCA is implemented in SupervisedPCA function. To use standard PCA it is necessary to specify 'usual' in the parameter kind. It is necessary to stress that fastest PCA function is svd and SupervisedPCA is essentially slower.

There are many generalisation of PCA [1]. In SupervisedPCA we implement four of them. In this section we consider problem of search of <i>p</i> principal components.

<b>Normalised PCA</b> [3] requires value 'norm' in the parameter kind. This generalisation is one of the possible weighted PCA with weights equal one divide by distance between points:

<img height=90 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_f6.png"/>

This version of PCA is more robust and similar to PCA in <i>l<sub>1</sub></i> norm.

<b>Supervised PCA</b> [3] is defined for classification problem. Let us consider case when each point belongs to one of <i>k</i> classes <i>L<sub>1</sub>,...,L<sub>k</sub></i>.
Let us change requirement of maximal sum of squared distances of projection of data points onto linear manifold by consideration of pairs with points in different classes only:

<img height=150 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_f7.png"/>

To use supervised PCA it is necessary to specify value 'super' in parameter kind of SupervisedPCA.

<b>Supervised normalised PCA</b> combines both ideas of supervised and normalised PCA:

<img height=150 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_f8.png"/>

The most sophisticated method is <b>Advanced supervised PCA (ASPCA)</b> which is described below. To use ASPCA it is necessary to specify value of Î± in parameter kind.

We want to find linear manifold in which distances between points of different classes are big and distances between points of the same class are small.

This problem is considered in [1] and [2]. In formulas derivation we follows approach of [3].

Let us consider target functional in form

<img height=75 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_f9.png"/>

where <i>D<sub>B</sub></i> is mean squared distance between points of different classes and <i>D<sub>W<sub>i</sub></sub></i> is mean squared distance between points of class <i>i</i>:

<img height=88 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form36_26.png"/>

and

<img height=73 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form15_9.png"/>

and Î± is parameter which define relative cost of closeness of points of the same class in comparison to distance of points of different classes.
Properties of ASPCA are described in section âRequired number of PCsâ.
All formulas are derived below.
It is necessary to stress that usual PCA is not partial case of ASAP but supervised PCA corresponds to ASPCA with Î±=0.

## <a name="L2">Property of Laplacian matrix
Let us have Laplacian matrix <img height=25 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form02_Lambda.png"/>:

<img height=60 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form03_1.png"/>

Let us have data matrix <img height=25 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form01_X.png"/>. Each vector <i>x<sup>i</sup></i> is row of matrix _X_.

For any <i>x=</i>(<i>x</i><sup>1</sup>,...,<i>x</i><sup><i>n</i></sup>) we can calculate

<img height=330 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form04_2.png"/>

After applying the property (1) we have

<img height=450 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form05_3.png"/>

Now we can calculate

<img height=150 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form06_4.png"/>

## <a name="L3">Advanced supervised PCA

Let us consider set of points <img height=25 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form01_X.png"/> with two labels (classes). Indices of points with label 1 belongs to set <i>L</i><sub>1</sub> and indices of point with label 2 belongs to set <i>L</i><sub>2</sub>. Let us denote the power of set <i>S</i> as |<i>S</i>|. We want to find the low dimensional linear manifold with maximal distances between projections of points of different sets and minimal distances between projection points of the same set.
Let us consider centred data:

<img height=76 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form07_5.png"/>

Let us consider set of column vectors <img height=31 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form08_V.png"/> where <img height=24 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form09_delta.png"/> if <img height=24 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form10_inej.png"/> and <img height=24 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form11_delta.png"/> is Kronecker delta. Projection of data points onto <i>p</i> dimensional subspace is 

<img height=24 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form12_6.png"/>

Squared distance between projections of two points <i>x<sup>i</sup></i> and <i>x<sup>j</sup></i> is

<img height=41 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form13_7.png"/>

Average squared distance between projections of points of different sets is

<img height=73 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form14_8.png"/>

Average of squared distances inside one set is

<img height=73 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form15_9.png"/>

Function of interest can be written as

<img height=50 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form16_10.png"/>

Alternative way is

<img height=67 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form17_11.png"/>

Function (10) takes into account equal contribution of internal distances for two classes and function (11) takes into account equal contribution of all pairs of points of the same class.
To simplify algebra we introduce 

<img height=31 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form18_12.png"/>

For function (10) Laplacian matrix has elements:

<img height=240 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form19_13.png"/>

In accordance with (4):

<img height=315 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form20_14.png"/>

For optimization function (11) we have formula 

<img height=77 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form21_15.png"/>

for Laplacian matrix with elements

<img height=170 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form22_16.png"/>

Further we consider problem (10) because for problem (11) results are the same.

<b>Theorem II.1</b> from [3] states: Let <i>A</i> be an <img height=15 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form23_nxn.png"/> symmetric matrix. Denote by 
<img height=24 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form24_eig.png"/> its sorted eigenvalues, and by <i>u</i><sup>1</sup>,...,<i>u<sup>n</sup></i> the corresponding eigenvectors. Then set of vectors <i>u</i><sup>1</sup>,...,<i>u<sup>p</sup></i> is the maximizer of the constrained maximization problem

<img height=77 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form25_17.png"/>

subject to: 

<img height=36 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form26_18.png"/>

In accordance with (14), (12) and (6) we can write

<img height=170 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form27_19.png"/>

<img height=190 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form28_20.png"/>

Matrices (13) and (16) are symmetrical. It means that matrix

<img height=18 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form29_21.png"/>

is symmetrical too because property (1):

<img height=24 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form30_sym.png"/>

In accordance with Theorem II.1 from [1] we can conclude that solution of problems (10) and (11) are the set of the <i>p</i> eigenvectors of matrix <i>A</i> with greatest values of eigenvalues. For problem (10) matrix <i>A</i> is

<img height=24 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form31_22.png"/>

where <img height=24 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form32_LC.png"/> is defined by formula (13) and for problem (11) matrix <i>A</i> is

<img height=24 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form33_23.png"/>

where <img height=24 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form34_LP.png"/> is defined by formula (16).

## <a name="L4">Generalisation of Advanced supervised PCA

In previous section Advanced supervised PCA is defined for problem with two classes. To generalize this method for k classes we need to define: <i>L<sub>i</sub></i> is index of points with label <i>i</i> (points of class <i>i</i>). Functions of interest are

<img height=150 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form35_2425.png"/>

where <i>D<sub>B</sub></i> is

<img height=88 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form36_26.png"/>

Laplacian matrices for problems (24) and (25) are defined as

<img height=375 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form37_2728.png"/>

## <a name="L5">Criteria of cluster validity
There are several types of cluster validity measures [2]: external, internal and relative. External criteria compare result of clustering algorithm application with a priori knowledge of classes. Internal criteria evaluate quality of clustering structure by data only. Relative criteria compare results of application of two clustering algorithms.

We do not apply any clustering algorithms but simple project data to different linear subspaces. It means that we can consider labels as clustering structure and we cannot apply external criteria. We can apply internal criteria to depict regularity and relative criteria to compare projections onto two different low dimensional linear subspaces.

We will consider predefined classes as clusters in projection. Greater validity of classes means better projection.
Let us define several useful values:

Mean of class is

<img height=75 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form38_29.png"/>

Sum of squared class error is

<img height=66 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form39_30.png"/>

Class covariance is

<img height=73 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form40_31.png"/>

### <a name="L51">Cali&nacute;ski and Harabasz index
Cali&nacute;ski and Harabasz index [5] (greater means better) is defined as:

<img height=165 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form41_32.png"/>

### <a name="L52">The Davies - Bouldin index
The Davies - Bouldin index [6] (less means better):

<img height=170 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form42_33.png"/>

### <a name="L53">The Dunn index family
In this study the Dunn index family [7] includes 12 criteria (greater means better):

<img height=75 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form43_34.png"/>

where <i>D</i>(<i>L<sub>i</sub>, L<sub>j</sub></i> ) is distance between two classes and can be calculated by one of the following formulas

<img height=210 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form44_dist.png"/>

and <i>diam</i>(<i>L<sub>i</sub></i>) is diameter of class and can be calculated as

<img height=182 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form45_diam.png"/>

### <a name="L54">Fuzzy hypervolume
Fuzzy hypervolume [8] (less means better):

<img height=77 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form46_35.png"/>

Unfortunately this criterion cannot be used because there is no MatLab implementation of determinant with appropriate accuracy.

### <a name="L55">The Xie - Beni index
The Xie - Beni index [9] (less means better):

<img height=87 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form47_36.png"/>

### <a name="L56">The Fukuyama - Sugeno index
The Fukuyama - Sugeno index [10] (less means better),

<img height=77 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form48_37.png"/>

## <a name="L6">Cluster separation with Advanced supervised PCA
In problems (25) and (26) we have one free parameter <i>&alpha;</i>. If <i>&alpha;</i>=-1 then we have problems which are very similar to standard PCA. For <i>&alpha;</i>=0 we have simple supervised PCA [3]. For positive <i>&alpha;</i> we have new behaviour.

Let us consider the changes of clusters separability with changing of parameter <i>&alpha;</i>. To estimate separability of clusters it is necessary to apply cluster validity measures described in previous section.

We use three dataset to check the work of the method: breast cancer dataset [11] with 30 attributes, 569 cases and 2 classes and two artificial datasets generated by function SupervisedPCATestGeneratorND, presented in the [12] with parameters: 

SupervisedPCATestGeneratorND( 10, 2, 100, 20, 1, 0.3, 2) 

and 

SupervisedPCATestGeneratorND( 10, 3, 100, 20, 1, 0.3, [2, 3]). 

### <a name="L61">Artificial set 1
Changing of projections onto horizontal line (the first PC) for different <i>&alpha;</i> is presented in Figure 1. Figure 2 shows graphs of different measures of cluster validity for one dimensional projection of artificial data set. We can see that all measures of cluster validity are consistent and shows significant changes of validity for 0.6Ã¢â°Â¤<i>&alpha;</i>Ã¢â°Â¤0.67. 

<img height=130 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form49_f1.png"/>

Figure 1. Changing of projections onto the first principal component (horizontal axis) for different values of <i>&alpha;</i>: a -1, b 0, c 0.61, d 0.63, e 0.65

<img height=200 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form50_f2.png"/>

Figure 2. Cluster validity criteria for different <i>&alpha;</i> for one dimensional projection of artificial data set: a Cali&nacute;ski and Harabasz index, b Davies - Bouldin index (blue), Xie - Beni index (red) and Fuzzy hypervolume (yellow), c Fukuyama - Sugeno index and d, e and f Dunn index with different measures of distance between clusters and diameter of cluster.

<img height=270 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form51_f3.png"/>

Figure 3. Cluster validity criteria for different <i>&alpha;</i> for two dimensional projection of artificial data set: a Cali&nacute;ski and Harabasz index, b Davies - Bouldin index, c Xie - Beni index, d Fuzzy hypervolume (yellow), e Fukuyama - Sugeno index and f, g and h Dunn index with different measures of distance between clusters and diameter of cluster.

Figure 3 shows graphs of different measures of cluster validity for two dimensional projection of artificial data set. We can see that all measures of cluster validity are consistent and shows significant changes of validity for 0.98Ã¢â°Â¤<i>&alpha;</i>Ã¢â°Â¤1. Figure 4 shows graphs of different measures of cluster validity for tree dimensional projection of artificial data set. We can see that all measures of cluster validity are consistent and shows significant changes of validity for 0.98Ã¢â°Â¤<i>&alpha;</i>Ã¢â°Â¤1.

<img height=270 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form52_f4.png"/>

Figure 4. Cluster validity criteria for different <i>&alpha;</i> for three dimensional projection of artificial data set: a Cali&nacute;ski and Harabasz index, b Davies - Bouldin index, c Xie - Beni index, d Fuzzy hypervolume (yellow), e Fukuyama - Sugeno index and f, g and h Dunn index with different measures of distance between clusters and diameter of cluster.

Figure 5 shows changing of cluster validity criteria for artificial dataset for different dimension of projection. We can see that the best result corresponds to one dimensional projection. It is true for the first artificial data set.

<img height=270 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form53_f5.png"/>

Figure 5. Graph of validity criteria for different dimensions for <i>&alpha;</i>=10.

### <a name="L62">Artificial set 2
Figure 6 shows graphs of different measures of cluster validity for one dimensional projection of artificial data set. We can see that all measures of cluster validity are consistent and shows significant changes of validity. Values of optimal <i>&alpha;</i> for each measure are presented in Table 1. Corresponding one dimensional projections are presented in Figure 7.

<img height=440 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form54_f6.png"/>

Figure 6. Cluster validity criteria for different <i>&alpha;</i> for one dimensional projection of artificial data set: a Cali&nacute;ski-Harabasz index, b Davies - Bouldin index, c Xie - Beni index, d Fuzzy hypervolume, e Fukuyama - Sugeno index and f-q Dunn index with different measures of distance between clusters and diameter of cluster.

Table 1. Optimal <i>&alpha;</i> for different cluster validity criteria for one dimensional projections

<table><tr><td>Cluster validity criterion</td><td>Fig</td><td><i>&alpha;</i></td><td></td><td>Cluster validity criterion</td><td>Fig</td><td><i>&alpha;</i></tr>
<tr><td>Dunn index 8</td><td>m</td><td>0.13</td><td></td><td>Davies-Bouldin index</td><td>b</td><td>3.33</tr>
<tr><td>Dunn index 5</td><td>j</td><td>0.52</td><td></td><td>Caliski-Harabasz index </td><td>a</td><td>50</tr>
<tr><td>Fuzzy hypervolume</td><td>d</td><td>1</td><td></td><td>Fukuyama-Sugeno index</td><td>e</td><td>50</tr>
<tr><td>Dunn index 11</td><td>p</td><td>1.32</td><td></td><td>Dunn index 1</td><td>f</td><td>50</tr>
<tr><td>Dunn index 4</td><td>i</td><td>1.65</td><td></td><td>Dunn index 2</td><td>g</td><td>50</tr>
<tr><td>Dunn index 7</td><td>l</td><td>1.65</td><td></td><td>Dunn index 3</td><td>h</td><td>50</tr>
<tr><td>Dunn index 10</td><td>o</td><td>1.65</td><td></td><td>Dunn index 6</td><td>k</td><td>50</tr>
<tr><td>Xie-Beni index</td><td>c</td><td>2.67</td><td></td><td>Dunn index 9</td><td>n</td><td>50</tr>
<tr><td>Dunn index 12</td><td>q</td><td>2.93</td></tr></table>

<img height=615 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form55_f7.png"/>

Figure 7. Changing of projections onto the first principal component (horizontal axis) for different values of <i>&alpha;</i>: a 0.13, b 0.52, c 1, d 1.32, e 1.65, f 2.67, g 2.93, h 3.33 and i 50.

Figure 8 shows graphs of different measures of cluster validity for two dimensional projection of artificial data set. We can see that all measures of cluster validity are consistent and shows significant changes of validity. Values of optimal <i>&alpha;</i> for each measure are presented in Table 2. Corresponding two dimensional projections are presented in Figure 9.

<img height=450 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form56_f8.png"/>

Figure 8. Cluster validity criteria for different <i>&alpha;</i> for two dimensional projection of artificial data set: a Cali&nacute;ski-Harabasz index, b Davies - Bouldin index, c Xie - Beni index, d Fuzzy hypervolume (yellow), e Fukuyama - Sugeno index and f-q Dunn index with different measures of distance between clusters and diameter of cluster.

Table 2. Optimal <i>&alpha;</i> for different cluster validity criteria

<table><tr><td>Cluster validity criterion</td><td>Fig</td><td><i>&alpha;</i></td><td></td><td>Cluster validity criterion</td><td>Fig</td><td><i>&alpha;</i></tr>
<tr><td>Dunn index 5</td><td>j</td><td>-1</td><td></td><td>Xie-Beni index</td><td>c</td><td>1.52</tr>
<tr><td>Dunn index 7</td><td>l</td><td>-1</td><td></td><td>Dunn index 4</td><td>i</td><td>1.68</tr>
<tr><td>Dunn index 8</td><td>m</td><td>-1</td><td></td><td>Dunn index 6</td><td>k</td><td>22.56</tr>
<tr><td>Dunn index 12</td><td>q</td><td>-1</td><td></td><td>Calinski-Harabasz index</td><td>a</td><td>50</tr>
<tr><td>Dunn index 2</td><td>g</td><td>-0.82</td><td></td><td>Fukuyama-Sugeno index</td><td>e</td><td>50</tr>
<tr><td>Dunn index 11</td><td>p</td><td>-0.82</td><td></td><td>Dunn index 1</td><td>f</td><td>50</tr>
<tr><td>Fuzzy hypervolume</td><td>d</td><td>1</td><td></td><td>Dunn index 3</td><td>h</td><td>50</tr>
<tr><td>Dunn index 10</td><td>o</td><td>1.48</td><td></td><td>Dunn index 9</td><td>n</td><td>50</tr>
<tr><td>Davies-Bouldin index</td><td>b</td><td>1.52</tr></table>

<img height=630 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form57_f9.png"/>

Figure 9. Changing of projections onto the first two principal component (horizontal axis corresponds to the first component and vertical axis corresponds to the second component) for different values of <i>&alpha;</i>: a -1, b -0.82, c 1, d 1.48, e 1.52, f 1.68, g 22.56 and h 50.

The best result of manual search of separated clusters is presented in Figure 10 and comparison of cluster validity criteria is presented in Table 3. We can see that manual finding contains three isolated clusters but this structure is worse than projections which are presented in Figure 9 for all criteria. Unfortunately we cannot use manual search for high dimensional data.

<img height=180 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form58_f10.png"/>

Figure 10. The best result of manual search of separated clusters in 2D projections

Table 3. Comparison of cluster validity criteria for automatic and manual search

<table><tr><td>Criterion</td><td>Fig</td><td>Automatic</td><td>Manual</tr>
<tr><td>Calinski-Harabasz index</td><td>a</td><td>3972.823</td><td>50.779</tr>
<tr><td>Davies-Bouldin index</td><td>b</td><td>3.694</td><td>7.761</tr>
<tr><td>Xie-Beni index</td><td>c</td><td>0.007</td><td>0.030</tr>
<tr><td>Fuzzy hypervolume</td><td>d</td><td>-204.869</td><td>-63.241</tr>
<tr><td>Fukuyama-Sugeno index</td><td>e</td><td>8381.604</td><td>61751.216</tr>
<tr><td>Dunn index 1</td><td>f</td><td>0.297</td><td>0.089</tr>
<tr><td>Dunn index 2</td><td>g</td><td>0.415</td><td>0.208</tr>
<tr><td>Dunn index 3</td><td>h</td><td>10.780</td><td>1.326</tr>
<tr><td>Dunn index 4</td><td>i</td><td>1.080</td><td>0.307</tr>
<tr><td>Dunn index 5</td><td>j</td><td>2.038</td><td>0.714</tr>
<tr><td>Dunn index 6</td><td>k</td><td>21.075</td><td>4.553</tr>
<tr><td>Dunn index 7</td><td>l</td><td>0.509</td><td>0.254</tr>
<tr><td>Dunn index 8</td><td>m</td><td>1.039</td><td>0.589</tr>
<tr><td>Dunn index 9</td><td>n</td><td>15.953</td><td>3.758</tr>
<tr><td>Dunn index 10</td><td>o</td><td>0.281</td><td>0.108</tr>
<tr><td>Dunn index 11</td><td>p</td><td>0.568</td><td>0.250</tr>
<tr><td>Dunn index 12</td><td>q</td><td>3.684</td><td>1.598</tr></table>

### <a name="L63">Breast cancer data set
Visualisation of Breast cancer dataset is presented in Figure 11 and Figure 12.

<img height=180 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form59_f11.png"/>

Figure 11. Projections of Breast cancer data onto space of the two first advanced principal components for different value of <i>&alpha;</i>: a) -1, b) 0 (supervised PCA) c) 1 and d) 5

<img height=180 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form60_f12.png"/>

Figure 12. Breast cancer database: a in space of the two first features, b in the space of the two first usual PC, and c in the space of the two first advanced supervised PCs

## <a name="L7">Method behaviour investigation
Table 4 contains eigenvalues of matrix (22) for two value of <i>&alpha;</i> for three data set. We can see that for artificial data sets for <i>&alpha;</i>=0.99 most of eigenvalues really equal to zero because value 10<sup>-16</sup> belongs to interval of rounding error. Artificial 1 dataset is approximately one dimensional and Artificial 2 dataset is approximately two dimensional. We observe the same number of positive eigenvalues for these datasets when <i>&alpha;</i>=1. For <i>&alpha;</i>=5/3 all eigenvalues exclude one are negative. Value of <i>&alpha;</i> for which all eigenvalues become negative is different for different datasets: 7 for Breast cancer, 171 for Artificial 1 and 109 for Artificial 2.

Table 4. Eigenvalues of matrix (22) for two value of <i>&alpha;</i> for three data set
<table><tr><td>Data set</td><td colspan="2">Breast cancer</td><td colspan="2">Artificial 1</td><td colspan="3">Artificial 2</td></tr>
<tr><td><i>&alpha;</i></td><td>0.99</td><td>1</td><td>0.99</td><td>1</td><td>0.99</td><td>1</td><td>5/3</td></tr>
<tr><td>1</td><td>0.999889</td><td>1.000094</td><td>1</td><td>1.029187</td><td>0.79322</td><td>0.798897</td><td>5.161371</td></tr>
<tr><td>2</td><td>9.97&times;10<sup>-5</sup></td><td>-8.44&times;10<sup>-5</sup></td><td>2.01&times;10<sup>-18</sup></td><td>-0.028638</td><td>0.20678</td><td>0.205582</td><td>-3.726389</td></tr>
<tr><td>3</sup></td><td>9.75&times;10<sup>-6</sup></td><td>-8.27&times;10<sup>-6</sup></td><td>2.01&times;10<sup>-18</sup></td><td>-4.14&times;10<sup>-5</sup></td><td>5.65&times;10<sup>-18</sup></td><td>-2.60&times;10<sup>-5</sup></td><td>-0.313090</td></tr>
<tr><td>4</td><td>8.87&times;10<sup>-7</sup></td><td>-7.26&times;10<sup>-7</sup></td><td>5.15&times;10<sup>-19</sup></td><td>-9.29&times;10<sup>-5</sup></td><td>5.65&times;10<sup>-18</sup></td><td>-2.76&times;10<sup>-5</sup></td><td>-0.000165</sup></td></tr>
<tr><td>5</td><td>4.95&times;10<sup>-7</sup></td><td>-3.01&times;10<sup>-7</sup></td><td>-5.61&times;10<sup>-19</sup></td><td>-8.50&times;10<sup>-5</sup></td><td>1.64&times;10<sup>-18</sup></td><td>-2.89&times;10<sup>-5</sup></td><td>-0.024547</td></tr>
<tr><td>6</td><td>3.87&times;10<sup>-8</sup></td><td>-2.77&times;10<sup>-8</sup></td><td>-2.71&times;10<sup>-18</sup></td><td>-7.95&times;10<sup>-5</sup></td><td>-5.47&times;10<sup>-18</sup></td><td>-3.21&times;10<sup>-5</sup></td><td>-0.023068</td></tr>
<tr><td>7</td><td>2.29&times;10<sup>-8</sup></td><td>-1.52&times;10<sup>-8</sup></td><td>-2.71&times;10<sup>-18</sup></td><td>-5.33&times;10<sup>-5</sup></td><td>-8.10&times;10<sup>-18</sup></td><td>-3.58&times;10<sup>-5</sup></td><td>-0.021013</td></tr>
<tr><td>8</td><td>4.72&times;10<sup>-9</sup></td><td>-3.24&times;10<sup>-9</sup></td><td>-1.63&times;10<sup>-17</sup></td><td>-6.97&times;10<sup>-5</sup></td><td>-9.28&times;10<sup>-18</sup></td><td>-3.78&times;10<sup>-5</sup></td><td>-0.016608</td></tr>
<tr><td>9</td><td>2.07&times;10<sup>-9</sup></td><td>-1.61&times;10<sup>-9</sup></td><td>-1.43&times;10<sup>-16</sup></td><td>-6.49&times;10<sup>-5</sup></td><td>-9.28&times;10<sup>-18</sup></td><td>-4.20&times;10<sup>-5</sup></td><td>-0.017492</td></tr>
<tr><td>10</td><td>1.03&times;10<sup>-9</sup></td><td>-6.09&times;10<sup>-10</sup></td><td>-2.26&times;10<sup>-16</sup></td><td>-6.20&times;10<sup>-5</sup></td><td>-8.76&times;10<sup>-16</sup></td><td>-0.00425</sup></td><td>-0.018999</td></tr>
<tr><td>11</sup></td><td>4.32&times;10<sup>-10</sup></td><td>-2.84&times;10<sup>-10</sup></td></tr>
<tr><td>12</td><td>9.52&times;10<sup>-11</sup></td><td>-6.56&times;10<sup>-11</sup></td></tr>
<tr><td>13</td><td>4.12&times;10<sup>-11</sup></td><td>-3.03&times;10<sup>-11</sup></td></tr>
<tr><td>14</td><td>2.76&times;10<sup>-11</sup></td><td>-1.89&times;10<sup>-11</sup></td></tr>
<tr><td>15</td><td>1.72&times;10<sup>-11</sup></td><td>-1.26&times;10<sup>-11</sup></td></tr>
<tr><td>16</td><td>8.15&times;10<sup>-12</sup></td><td>-5.40&times;10<sup>-12</sup></td></tr>
<tr><td>17</td><td>4.64&times;10<sup>-12</sup></td><td>-2.68&times;10<sup>-12</sup></td></tr>
<tr><td>18</td><td>2.91&times;10<sup>-12</sup></td><td>-1.86&times;10<sup>-12</sup></td></tr>
<tr><td>19</td><td>2.26&times;10<sup>-12</sup></td><td>-1.30&times;10<sup>-12</sup></td></tr>
<tr><td>20</td><td>2.08&times;10<sup>-12</sup></td><td>-1.34&times;10<sup>-12</sup></td></tr>
<tr><td>21</td><td>9.82&times;10<sup>-13</sup></td><td>-6.25&times;10<sup>-13</sup></td></tr>
<tr><td>22</td><td>7.21&times;10<sup>-13</sup></td><td>-4.57&times;10<sup>-13</sup></td></tr>
<tr><td>23</td><td>4.31&times;10<sup>-13</sup></td><td>-2.72&times;10<sup>-13</sup></td></tr>
<tr><td>24</td><td>3.54&times;10<sup>-13</sup></td><td>-2.08&times;10<sup>-13</sup></td></tr>
<tr><td>25</td><td>2.02&times;10<sup>-13</sup></td><td>-1.29&times;10<sup>-13</sup></td></tr>
<tr><td>26</td><td>1.58&times;10<sup>-13</sup></td><td>-1.05&times;10<sup>-13</sup></td></tr>
<tr><td>27</td><td>4.70&times;10<sup>-14</sup></td><td>-3.18&times;10<sup>-14</sup></td></tr>
<tr><td>28</td><td>3.52&times;10<sup>-14</sup></td><td>-4.34&times;10<sup>-15</sup></td></tr>
<tr><td>29</td><td>2.51&times;10<sup>-14</sup></td><td>-2.15&times;10<sup>-14</sup></td></tr>
<tr><td>30</td><td>8.40&times;10<sup>-15</sup></td><td>-1.60&times;10<sup>-14</sup></td></tr></table>

## <a name="L8">Required number of PCs
Let us consider problem:

<img height=75 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form00_f9.png"/>

where <i>D<sub>B</sub></i> is mean squared distance between points of different classes and <i>D<sub>W<sub>i</sub></sub></i> is mean squared distance between points of class <i>i</i>:

<img height=88 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form36_26.png"/>

and

<img height=73 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form15_9.png"/>

and Î± is parameter which define relative cost of closeness of points of the same class in comparison to distance of points of different classes.

It was shown that this problem is equivalent to

(38)&nbsp;&nbsp;&nbsp;&nbsp;
<sub><sub><sub><sub><sub><sub>
<img height=77 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form80_f1.png"/>
</sub></sub></sub></sub></sub></sub>

where <i>y<sub>i</sub></i> is projection of matrix <i>X</i> onto vector <i>v<sup>i</sup></i>:

<img height=31 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form18_12.png"/>

In [3] is proven that solution <i>V</i> of problem is the set of the first <i>p</i> eigenvectors of matrix 

<img height=18 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form29_21.png"/>

It means that we can consider summands in right hand side of (38) separately. Let us denote ordered eigenvalues of matrix <i>A</i> as &sigma;<sub>1</sub>&ge;...&ge;&sigma;<sub>m</sub>. Numbering of eigenvalues is corresponds to numbering of eigenvectors. Let us consider one summand of (38)

<img height=30 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form80_f2.png"/>

It means that we can rewrite (38) as

<img height=77 src="https://github.com/Mirkes/SupervisedPCA/wiki/WikiFigures/form80_f3.png"/>

The last formula demonstrates principal distinctions of ASPCA and PCA:
1. For usual PCA all eigenvalues of corresponding matrix are positive but for ASPCA it is not correct.
2. For usual PCA increasing of number of PCs always means increasing of target functional but for ASPCA it is true only until corresponding eigenvalues are positive.

## <a name="Lref">References
1.	Gorban, Alexander N., Zinovyev, Andrei Y. "Principal Graphs and Manifolds", Chapter 2 in: Handbook of Research on Machine Learning Applications and Trends: Algorithms, Methods, and Techniques, Emilio Soria Olivas et al. (eds), IGI Global, Hershey, PA, USA, 2009, pp. 28-59.
2.	Zinovyev, Andrei Y. "Visualisation of multidimensional data" Krasnoyarsk: KGTU, p. 180 (2000) (In Russian).
1.	Koren, Yehuda, and Carmel, Liran. "Robust linear dimensionality reduction" IEEE transactions on visualization and computer graphics 10, no. 4 (2004): 459-470.
2.	Xu, Rui, and Wunsch, Don. Clustering. Vol. 10. John Wiley & Sons, 2008.
3.	Cali&nacute;ski, Tadeusz, and Jerzy Harabasz. "A dendrite method for cluster analysis." Communications in Statistics-theory and Methods 3.1 (1974): 1-27.
4.	Davies, David L., and Donald W. Bouldin. "A cluster separation measure." IEEE transactions on pattern analysis and machine intelligence 2 (1979): 224-227.
5.	Dunn, Joseph C. "Well-separated clusters and optimal fuzzy partitions." Journal of cybernetics 4.1 (1974): 95-104.
6.	Gath, Isak, and Amir B. Geva. "Unsupervised optimal fuzzy clustering." IEEE Transactions on pattern analysis and machine intelligence 11.7 (1989): 773-780.
7.	Xie, Xuanli Lisa, and Gerardo Beni. "A validity measure for fuzzy clustering." IEEE Transactions on pattern analysis and machine intelligence 13.8 (1991): 841-847.
10.	Fukuyama, Yoshiki. "A new method of choosing the number of clusters for the fuzzy c-mean method." Proc. 5th Fuzzy Syst. Symp., 1989. 1989.
8.	Lichman, M. (2013). UCI Machine Learning Repository [http://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+%28Diagnostic%29]. Irvine, CA: University of California, School of Information and Computer Science.
9.	Mirkes, Evgeny M., Gorban, Alexander N., Zinovyev, Andrei Y. (2016) Supervised PCA, Available online in https://github.com/Mirkes/SupervisedPCA/wiki

