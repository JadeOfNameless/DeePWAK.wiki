sparseEncoders.jl
contains: 
- SparseEncoders
- - imports: Flux, Functors
- - exports structs: [[SparseEncoder]], [[Autoencoder]], [[SAE]]
- - exports funs: [[encode]], [[decode]], [[diffuse]]
- CuDistances
- - imports: Flux, CUDA, LinearAlgebra
- - exports funs: [[euclidean]], [[inveucl]], [[cossim]], [[sindiff]],[[maskI]],[[invsum]],[[zerodiag]],[[wak]],[[pwak]]
- SparsityLoss
- - imports: CuDistances, SparseEncoders
- - exports funs: [[entropy]], [[L1]], [[L1_scaleinv]], [[L1_cos]], [[L1_normcos]], [[L2]], [[loss]], [[loss_SAE]]
- EncoderBlocks
- - imports: SparseEncoders
- - exports structs: [[EncoderBlock]]
- - exports funs: [[heads]], [[size]], [[conn]], [[map]], [[mapreduce]], [[encode]], [[diffuse]], [[L1]], [[L1_normcos]]
- SparseClassifiers
- - imports SparseEncoders
- - exports structs: [[SparseEncoder]], [[AutoEncoder]], [[SAE]], [[SparseClassifier]], [[PSAE]], ~~[[SparseDict]]~~
- - exports funs: [[encode]], [[decode]], [[diffuse]], [[cluster]], [[centroid]], [[partition]], [[encodepred]]
- DistEncoders
- - imports: Flux, CUDA, CuDistances, SparseEncoders
- - exports structs: [[SparseEncoder]], [[AutoEncoder]], [[SAE]], [[DistEnc]]
- - exports funs: [[euclidean]], [[inveucl]], [[cossim]], [[sindiff]],[[maskI]],[[invsum]],[[zerodiag]],[[wak]],[[pwak]],[[encode]], [[decode]], [[diffuse]],[[kern]], [[dist]]
- DistClassifiers

- DictEncoders
- Ablations

