Plot different SVM classifier in the iris dataset

Comparison of different linear SVM classifiers on a 2D prediction of the iris data. We only consider the first 2 features of this dataset.
1. Sepal Length
2. Sepal Width

This example shows how to plot the decision surface for four SVM classifiers with different kernels. 
The linear models LinearSVC() and SVC(kernel = 'linear') yield slightly different decision boundaries. This can be a consequence of the following differences:-

LinearSVC minimizes the squared hinge loss while SVC minimizes the regular loss
LinearSVC uses the one-vs-all(also known as one-vs-rest) multiclass reduction while SVC uses the one-vs-one multiclass reduction
Both linear models have linear decision boundaries (intersecting hyperplanes) while the non-linear kernel models(polynomial or Gaussian RBF) have more flexible non-linear decision boundaries with shapes
that depend on the kind of kernel and its parameters. Note: While plotting the decision function of classifier for toy 2D datasets can help get an intuitive understanding of their respective expressive power, 
be aware that these intuitions don't always generalize to more realistic high-dimensional problems.
