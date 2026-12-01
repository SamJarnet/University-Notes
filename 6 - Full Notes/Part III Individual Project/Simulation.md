2026-10-28 13:52

Status:

Tags: 


# Simulation



#### Autonomous spacecraft collision avoidance with a variable number of space debris based on safe reinforcement learning 

- Calculation for collision probability
	![[Pasted image 20261028142537.png]]
- Simplified:
	![[Pasted image 20261028142559.png]]

$P_c$ Estimated probability of collision
$u_x$ Relative position offset along the $x$-axis in the encounter plane
$u_y$ Relative position offset along the $y$-axis in the encounter plane
$\sigma_x$ Position uncertainty standard deviation along the $x$-axis
$\sigma_y$ Position uncertainty standard deviation along the $y$-axis
$r_A$Combined collision radius of the two objects

file:///home/samuel/Documents/Portfolio/ICAART_2025___Col__Avoid____Ret__Man__Paper1.pdf

# for time of closest approach and distance
https://wcl.cs.rpi.edu/pilots/library/papers/collision/coordination_nasa.pdf

# this gives us these equations 
https://ntrs.nasa.gov/api/citations/20050203994/downloads/20050203994.pdf

Gauss’s Form of the Variational Equations (Osculating Orbital Elements)

The paper gives:

$f =$ true anomaly = the angle where the satellite is along its orbit
### From state vectors

For elliptic orbits, the **true anomaly** ν can be calculated from [orbital state vectors](https://en.wikipedia.org/wiki/Orbital_state_vectors "Orbital state vectors") as:
University of Southampton 
$f=\cos⁡^{-1}𝐞⋅𝐫|e||r|$

(if **r** ⋅ **v** < 0 then replace ν by 2π − ν)

where:

- **v** is the [orbital velocity vector](https://en.wikipedia.org/wiki/Orbital_velocity_vector "Orbital velocity vector") of the orbiting body,
- **e** is the [eccentricity vector](https://en.wikipedia.org/wiki/Eccentricity_vector "Eccentricity vector"),
- **r** is the [orbital position vector](https://en.wikipedia.org/wiki/Orbital_position_vector "Orbital position vector") (segment _FP_ in the figure) of the orbiting body.

$\dot a = \frac{2a^2}{h} \left[ eR\sin f+T(1+e\cos f) \right]$

For a purely tangential burn, $(R=0)$, leaving:

$\dot a = \frac{2a^2}{h}T(1+e\cos f)$

The position-dependent component is therefore:

$g(f)=1+e\cos f$

### **2. Normalise against the maximum value**

At periapsis, $(f=0)$:

$g(0)=1+e$

Divide the position-dependent component by its maximum:

$\eta_p(f)=\frac{g(f)}{g(0)}$

Therefore:

$\boxed{\eta_p(f)=\frac{1+e\cos f}{1+e}}$

This produces a dimensionless factor between:

$\frac{1-e}{1+e}\leq\eta_p\leq1$


