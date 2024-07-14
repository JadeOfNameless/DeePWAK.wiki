SparseEncoder is an abstract type that includes any concrete type M on which c = [[encode]](M, x) and [[decode]](M, c) are defined for some x.

[[decode]](M, [[encode]](M, x)) should return an estimator of x

~~at least for M to be a *good* SparseEncoder~~

presumably it should also be sparse ~~like, morally speaking. nothing in the code actually requires this~~
