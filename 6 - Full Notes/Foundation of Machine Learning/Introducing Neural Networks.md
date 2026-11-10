2026-11-03 12:04

Status:

Tags: [[Foundation of Machine Learning]]


# Introducing Neural Networks

#### McCulloch-Pitts Artificial Neuron
- First formal mathematical model of a neuron: a binary threshold unit
- Inputs $x_1, ..., x_n$
- Weights $w_1, ..., w_n$
- Output $y \in \{0, 1\}$
	![[Pasted image 20261108101837.png]]

#### Hebbian Learning
- "cells that fire together, wire together"
- If neuron $A$ repeatedly helps neuron $B$ to fire, the synapse $A \rightarrow B$ strengthens.
- As an update rule: $w_i \leftarrow + \eta x_iy$ 

#### A Linear Classifier
- Decision boundary: the hyperplane $w^TX + b = 0$
	![[Pasted image 20261108102844.png]]
- $w$ is normal to the boundary and points towards class 1
- $b$ shifts the boundary; it's distances from the origin is $|b|/||w||$ 
	![[Pasted image 20261108103115.png]]

#### The Bias Trick
- Absorb the bias into weights by adding a constant input $x_0 = 1$
	![[Pasted image 20261108103242.png]]
- Equivalent to the McCulloch threshold but with $b=-\theta$
- From now on, sums starting at $i=0$ include the bias

#### The Perceptron 
Data: $\{(x^{(j)}, t^{(j)})\}^M_{j=1}$ with targets $t^{(j)}\in \{0, 1\}$, and $x_0 ^{(j)} = 1$.
Initialise: weights $w_0, ..., w_m$ to zero or small random values; choose $\eta > 0$. 
Repeat (one pass over the data $=$ one epoch) until no mistakes or $T$ epochs:
	![[Pasted image 20261108103741.png]]
How does the rule work?
	![[Pasted image 20261108104014.png]]

