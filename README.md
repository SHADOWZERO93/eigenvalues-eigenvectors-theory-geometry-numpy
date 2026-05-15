# Eigenvalues & Eigenvectors: Theory, Geometry & NumPy
Eigenvalues and eigenvectors built from scratch alongside 3Blue1Brown Essence of Linear Algebra (Episodes 13–14).

## Topics Covered

* What an eigenvector is — the geometric meaning, not just the formula
* Characteristic equation — derived step by step from (A − λI)v = 0
* Computing eigenvalues by hand — full 2×2 walkthrough with verification
* Key properties — trace, determinant, singular matrices, repeated eigenvalues
* NumPy implementation — `eig`, `eigh`, eigendecomposition, and Av = λv verification
* Connection to PCA — covariance matrix, principal components, variance explained

## What I Learned

* Derived the characteristic equation from first principles — det(A − λI) = 0 is not a formula to memorise, it comes from asking when (A − λI)v = 0 has a non-zero solution
* Understood eigenvectors geometrically — they are the directions a transformation only stretches or flips, never rotates
* Verified Av = λv in NumPy for both eigenvectors and confirmed sum of eigenvalues = trace, product = determinant
* Discovered that `eigh` always returns real, sorted eigenvalues for symmetric matrices — and why that matters for PCA
* Reconstructed a matrix from its eigendecomposition using A = VDV⁻¹ and confirmed with `np.allclose`
* Connected eigenvalues directly to PCA — the covariance matrix eigenvectors are the principal components, eigenvalues are the variance each one captures

## Tools

* Python
* NumPy

## Notebook
Also available on Kaggle: __https://www.kaggle.com/code/shadowsoumya/eigenvalues-eigenvectors-theory-geometry-num__
