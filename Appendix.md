Welcome to the 497R wiki!

# # Glossary

Density: 
A simple definition: density = mass per volume
A more complex definition for fluids: density = the limit as the change in Volume approaches the continuum volume of the change in the mass divided by the change in the volume

<img width="118" alt="image" src="https://github.com/nlehnhof/497R/assets/149182598/f6026d28-38bb-4898-8d84-1a56d6a7867e">

𝜌 = lim = Δ𝑚/Δ𝑉
 Δ𝑉→Δ𝑉c

An Incompressible fluid is a fluid with constant density, but that is an overly restrictive definition of incompressibility.

Pressure: the limit at which the change in Area approaches 0 of the change in Force divided by the change in Area.

<img width="88" alt="image" src="https://github.com/nlehnhof/497R/assets/149182598/9f210a8b-75b7-490e-8a1a-f38f8e74f0c9">

𝑝 = lim Δ𝐹/Δ𝐴
   Δ𝐴→0

No slip condition is when the air particles near a solid surface have an average velocity of zero (in the reference frame of the solid object).

The layer of slow moving air near a solid surface is called a boundary layer. The velocity gradient creates a shear stress...
shear stress is equal to the dynamic viscosity of the fluid multiplied by the derivative of the velocity over the change in distance from the solid surface.

𝜏 = 𝜇(𝜕𝑉/𝜕y)

An inviscid fluid is one where the viscosity is zero.

_All aerodynamics forces and moments arise from just pressure and shear stresses. Pressure can only act normal to a body, shear stresses act tangential to the surface but can have a component in the normal direction as well. Once we know pressure and shear stress everywhere on the surface of a body we can integrate to get total forces._

Nondimensional pressure coefficient = 
𝐶𝑝 = (𝑝 − 𝑝∞)/(0.5*𝜌𝑉∞^2)

Adverse pressure gradient is where the flow of a fluid moves from a low pressure region to a high pressure one.

Lift and Drag as related by a simple coordinate transformation:

𝐿 = 𝑁 cos 𝛼 − 𝐴 sin 𝛼
𝐷 = 𝑁 sin 𝛼 + 𝐴 cos 𝛼

Lift and drag coefficients where S is a reference area:

𝐶𝐿 = 𝐿 / (0.5*𝜌𝑉∞^2*S)

𝐶𝐷 = D / (0.5*𝜌𝑉∞^2*𝑆)

The Pitching Moment is normalized where c is an additional reference length (chord for an airfoil):

𝐶𝑀 = 𝑀 / (0.5*𝜌𝑉∞^2*𝑆𝑐) 

***A moment causing the body to nose-up is typically considered positive.***

Lowercase indicates 2D expressions for the aerodynamic coefficients:

𝑐ℓ = l / (0.5*𝜌*𝑉∞^2*c)
𝑐𝑑 = 𝑑 / (0.5*𝜌*𝑉∞^2*c)
𝑐𝑚 = 𝑚 / (0.5*𝜌*𝑉∞^2*c^2)

The lift coefficient is a function of angle of attack (and potentially other nondimensional parameters like Reynolds number and Mach number). 

Buckingham-Pi Theorem: Buckingham's Pi theorem states that:
If there are n variables in a problem and these variables contain m primary dimensions (for example M, L, T)
the equation relating all the variables will have (n-m) dimensionless groups.
Buckingham referred to these groups as π groups.
The final equation obtained is in the form of :
πl = f(π2, π3 ,….. πn-m )
The π groups must be independent of each other and no one group should be formed by multiplying together powers
of other groups.
This method offers the advantage of being more simple than the method of solving simultaneous equations for obtaining the values of the indices (the exponent values of the variables).
In this method of solving the equation, there are 2 conditions:
a. Each of the fundamental dimensions must appear in at least one of the m variables
b. It must not be possible to form a dimensionless group from one of the variables within a recurring set. A recurring set is a group of variables forming a dimensionless group.