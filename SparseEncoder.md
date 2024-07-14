SparseEncoder is an abstract type that includes any concrete type M on which c = [[encode]](M, x) and [[decode]](M, c) are defined for some x.

[[decode]](M, [[encode]](M, x)) should return an estimator of x

~~at least for M to be a *good* SparseEncoder~~

presumably it should also be sparse. ~~like, morally speaking. nothing in the code actually requires this~~

$$
\mathrm{SparseEncoder} := \forall A:\mathrm{Type},B:\mathrm{Type},m:\mathbb{N},d:\mathbb{N} . A^m \to A^m

\mathrm{encode} := \mathrm{SparseEncoder}(A,B,m,d) \to A^m \to B^d

\mathrm{decode} := \mathrm{SparseEncoder}(A,B,m,d) \to B^d \to A^m
$$

***
reminder text goes here (eg link to relevant math, explanation of motivations for design)
***
#todo: add list of concrete types which are SparseEncoders