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

Reynolds Number: Re is used to determine whether the fluid flow is laminar or turbulent. It is one of the main controlling parameters in all viscous flows where a numerical model is selected according to a pre-calculated Re. If Re is between 0 and 2000, then the flow of liquid is laminar. If Re is between 2000 and 3000, the flow of liquid is unstable and changing from streamline to turbulent flow. If Re is above 3000, the flow of liquid is turbulent.

Mass Balance Equation: (𝜕𝜌/𝜕𝑡) + ∇ * (𝜌𝑉) = 0

For an incompressible flow the substantial derivative of density is zero,
thus the mass balance equation simplifies for an incompressible flow
to: ∇ · 𝑉 = 0 

Circulation: roughly speaking, circulation measures the rotation of the flow. Circulation is defined from a contour integral.
Γ = ∮ 𝑉 · 𝑑𝑙 = ∫𝑆 (∇ × 𝑉) · 𝑑𝐴
The integral on the left is a contour integral, and the one on the right is
a transformed version using Stoke’s theorem.

Vorticity: 𝜔 = ∇ × (V)(as a vector)
We call a flow field irrotational if vorticity = 0.

𝜕2𝜙/𝜕𝑥2 + 𝜕2𝜙/𝜕𝑦2 + 𝜕2𝜙/𝜕𝑧2 = 0 (Laplace's equation in Cartesian coordinates: applicable if the flow is both irrotational and incompressible.

The governing equation for potential flow is Laplace’s equation: ∇2𝜙 = 0; it is generally useful even up to low transonic Mach numbers.

The main usefulness of introducing the stream function is to note
that both the potential and stream functions satisfy the Cauchy Riemann
equations (used frequently in complex analysis):
𝜕𝜙/𝜕𝑥 = 𝜕𝜓/𝜕𝑦
𝜕𝜙/𝜕𝑦 = −𝜕𝜓/𝜕𝑥
This means that potential lines and streamlines are orthogonal:
∇𝜙 · ∇𝜓 = 𝜕𝜙/𝜕𝑥 * 𝜕𝜓/𝜕𝑥 + 𝜕𝜙/𝜕𝑦 * 𝜕𝜓/𝜕𝑦 = 𝜕𝜙/𝜕𝑥 (−𝜕𝜙/𝜕𝑦) + 𝜕𝜙/𝜕𝑦 * 𝜕𝜙/𝜕𝑥 = 0 

The Kutta-Joukowsi theorem relates circulation to the force generated, which by definition is lift (perpendicular). As a corollary this
equation predicts that the drag is zero for 2D incompressible, inviscid
flow (D’Alembert’s paradox).
⇀𝐿 = 𝜌∞ * ⇀𝑉 * ⇀Γ

<img width="484" alt="image" src="https://github.com/nlehnhof/497R/assets/149182598/60c99655-ef90-40fc-b0a7-7285879ef3fa">

Bernoulli equation:
𝑝 + 0.5𝜌𝑉^2 = constant

The large number of assumptions/limitations required to use the equation should be kept in mind:
applies only along a streamline, flow must be steady, inviscid, and
incompressible, and there cannot be any work or heat transfer along
the streamline.

The main reason to bring it up at this point, is that for an irrotational
flow Bernoulli’s equation applies not just along a streamline, but can
apply between any two points in the flow (assuming no work or heat
transfer). Equating between any two arbitrary points greatly extends
the utility of the equation.

