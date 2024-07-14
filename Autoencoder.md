Autoencoder is a concrete type, of abstract type SparseEncoder
has fields Encoder and Decoder, both of which are callable.

$$
\mathrm{Autoencoder} := \forall A:\mathrm{Type},B:\mathrm{Type},m:\mathbb{N},d:\mathbb{N}.(A^m \to B^d) \to (B^d \to A^m) \to \mathrm{SparseEncoder}(A,B,m,d)
$$

for any Autoencoder M, the following functions must be defined.
```julia
function encode(M::Autoencoder,x)
    return M.encoder(x)
end

function diffuse(M::Autoencoder,X)
    return encode(M,X)
end

function decode(M::Autoencoder,E)
    return M.decoder(E)
end

function (M::Autoencoder)(x)
    return decode(M,encode(M,x))
end
```

