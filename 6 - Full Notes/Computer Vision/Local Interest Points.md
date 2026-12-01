2026-11-06 16:02

Status:

Tags: [[Computer Vision]]


# Local Interest Points

#### What makes a good interest point?
- Invariance to brightness change (local changes as well as global ones)
- Sufficient texture variation in the local neighbourhood
	- but not too much
- Invariance to changes between the angle/position of the scene to the camera

#### How do we find interest points?
- Lots of different types of interest points types to choose from
	- We will focus on two specific types and look in detail at common detection algorithms
		- Corner Detection
		- Blob Detection
			- A blob is a region of an image in which some properties are constant or approximately constant


#### The Harris and Stephens Corner Detector
- Search for corners by looking through a small window
- Shifting that window by a small amount in any direction should give a large change in intensity
	![[Pasted image 20261106160721.png]]

- Weighted average change in intensity between a window and a shifted version (by $(\Delta x,\Delta y)$ )) of that window:
	![[Pasted image 20261106160951.png]]

- The Taylor expansion allows us to approximate the shifted intensity
- Taking the first order terms we get this:
	![[Pasted image 20261106161142.png]]
- Substitute and simplifying gives:
	![[Pasted image 20261106161243.png]]

#### Structure Tensor
- The square symmetric matrix $M$ is called the Structure Tensor or the Second Moment matrix
	![[Pasted image 20261106161329.png]]
- It concisely encodes how the local shape intensity function of the window changes with small shifts
- The eigenvalues and vectors tell us the rates of change and their respective directions
- Eigenvalues of the structure tensor:
	![[Pasted image 20261106161432.png]]
	![[Pasted image 20261106161441.png]]![[Pasted image 20261106161531.png]]
	
	![[Pasted image 20261106161604.png]]
- if both eigenvalues are large its a corner 
- if one is larger than the other its an edge

- Rather than computing eigenvalues directly, they defined a corner response function in terms of the determinant and trace of $M$:
	![[Pasted image 20261106161910.png]]
- $k$ is a small empirically set constant (usually 0.04 - 0.06)

	![[Pasted image 20261106161958.png]]
- now we just calculate R and if R is small then its a corner 
- Simple algorithm:
	- Take all points with a response value above a threshold
	- Then keep only the points that are a local maxima (i.e. where the current response is bigger than the 8 neighbouring pixels)

#### Scale space theory
- As an object moves closer to the camera it gets larger and with more detail and vise versa
- If you use a technique that has a fixed size processing window (Harris corners or anything with fixed kernel) then it is a problem

- Scale space theory is a formal framework for handling the scale problem.
	- Represents the image by a series of increasingly smoothed/blurred images parameterised by a scale parameter $t$
	- $t$ represents the amount of smoothing
	- Key notion: Image structures smaller than sqrt$(t)$ have been smoothed away at scale $t$

