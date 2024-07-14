A concrete type, implementing Anthropic's [Sparse AutoEncoder](https://transformer-circuits.pub/2023/monosemantic-features#appendix-autoencoder) with paired weights, so that the decoder weights are the transpose of the encoder weights.

has fields: weight (AbstractArray), bias (AbstractArray), activation_sigma (a,b => AbstractFloat :: a -> b ) (in practice, a==b==float32)
 
#todo, make type annotations better.