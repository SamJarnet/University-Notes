2026-11-10 12:05

Status:

Tags: [[Foundation of Machine Learning]]


# Gradient Descent

#### Gradient Descent
- repeat until convergence:
	![[Pasted image 20261110120642.png]]
- where $w$ represents the weights in the model and $\eta$ is the learning rate
- In order to get Gradient Descent working in practice, we need to compute $\partial J/ \partial w$. There are two stages to this computation
	- 1. the forward pass
	- 2. the backwards pass

#### Batch Gradient Descent
![[Pasted image 20261110120934.png]]

- Advantages:
	-  All patterns are presented before the weights are updated; the update uses the exact gradient of $J$ 
	- Only one update per epoch, so the cost per epoch is low and the computation vectorises well
	- The gradient is deterministic (there is no randomness), so for a small enough $\eta$ the cost decreases monotonically and convergence is stable
	- Per-pattern gradients are independent, so they can be computed in parallel
- Disadvantages
	- No gradient noise: the algorithm can stall in poor local minima or near saddle points
	- Gradients must be accumulated over all $M$ patterns before a single update is made.
	- Usually requires the whole training set to be in memory
	- Progress per unit of computation is slow for large $M$: $M$ gradient evaluations by just one step

#### Stochastic Gradient Descent
![[Pasted image 20261110123203.png]]

- Advantages:
	- The parameters are updated after each individual pattern
	- Frequent updates give immediate feedback on how training is going and progress per epoch is often much faster then batch GD on large, redundant datasets
	- The noisy updates can help the model escape shallow local minima and saddle points
	- Low memory: only one pattern is needed at a time (works online)
- Disadvantages: 
	- 


#### Backpropagation: The Forward Pass
- We need to compute the multilayer perceptron outputs $y_k$ in order to compute the cost function $J(w)$. For a 2-layer network:
	![[Pasted image 20261110121348.png]]
- To update the weights we need $\partial J/ \partial w$ for every weight. Consider the Mean Squared Error (MSE) loss for one pattern with $K$ output units and a 2-layer network.
	![[Pasted image 20261110121450.png]]
- By the chain rule, for an output-layer weight:
	![[Pasted image 20261110121533.png]]
	- First part:
		![[Pasted image 20261110121552.png]]
	- If we assume a sigmoid activation function, then 
		![[Pasted image 20261110121634.png]]
	- Second part:
		![[Pasted image 20261110121641.png]]
	- Since $z^{(2)}_ k = \sum_ j w ^{(2)}_ {kj} a ^{(1)} _j$ therefore, 
	- Third part:
		![[Pasted image 20261110121821.png]]
- So finally:
	![[Pasted image 20261110121811.png]]

#### Backpropagation: The Backwards Pass
- To compute the weight updates with respect to the input layer:
	![[Pasted image 20261110122217.png]]
- Again this is the derivative of the output of the neuron with respect to the sigmoid activation function. Since:
	![[Pasted image 20261110122300.png]]
- Therefore:
	![[Pasted image 20261110122318.png]]
- Since $z^ {(1)}_ j = \sum _i x_iw ^{(1)}_{ij}$
	![[Pasted image 20261110122435.png]]
- Again we can work out these three partial derivatives as follows:
	![[Pasted image 20261110122509.png]]
	![[Pasted image 20261110122523.png]]
- however, this time we take the derivative with respect to $a_j^{(1)}$ instead of $w_{kj}^{(2)}$ 

#### Backpropagation in General
- Forward pass: with $a^{(0)} = x$ for $I=1,..., L$:
|
|
|
|
|
