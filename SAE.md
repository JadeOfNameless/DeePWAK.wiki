A concrete type, implementing Anthropic's [Sparse AutoEncoder](https://transformer-circuits.pub/2023/monosemantic-features#appendix-autoencoder) with paired weights, so that the decoder weights are the transpose of the encoder weights.

has fields: weight (abstractArray), bias (abstractArray), activation_sigma (function)

#todo, make type annotations better.