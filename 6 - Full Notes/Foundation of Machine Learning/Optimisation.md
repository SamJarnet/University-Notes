2026-11-12 10:05

Status:

Tags: [[Foundation of Machine Learning]]


# Optimisation

#### Vanishing and Exploding Gradients
- Vanishing gradientes:
	- if the factors are typically $< 1$, the product shrinks exponentially with depth. Early layers barely learn. (The sigmoid's slope is at most 0.25)
- Exploding gradients:
	- if the factors are typically $> 1$, the product grows exponentially. Updates become huge, causing numerical instability (NaN) and divergence

#### Solutions to Vanishing Gradients
- Suitable activations (e.g. ReLU and its variants): the slope is 1 for positive inputs, so the gradient does not shrink there.
- Careful weight initialised (Xavier/Glorot or He): keeps signal variance roughly constant across layers.
- Batch Normalisation (effective and widely used)
- Skip (residual) connections: give the gradient a direct path back to early layers.
- Simplify the architecture (e.g. fewer layers)

#### Solutions to Exploding Gradients 
- Gradient clipping: rescale the gradient whenever its norm exceeds a threshold $c$: 
	![[Pasted image 20261112101059.png]]
	- This keeps the direction and caps the step size
- Careful weight initialisation (Xavier/Glorot or He)
- Batch Normalisation (effective and widely used)
-  A small learning rate and/or a simpler architecture (e.g. fewer layers)

#### Batch




