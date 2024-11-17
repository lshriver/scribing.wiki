# Some Identities
$$\vec\nabla \times \vec\nabla f = 0 $$

$$\vec{\nabla}\cdot \Big(\vec\nabla \times \vec{F}\Big) = 0$$

# Gauss' Divergence Theorem
$$\iint_{S}{\vec{F}\cdot\vec{n}dS} = \iiint_{V}{\vec\nabla\cdot\vec{F}dV}$$

📝 The LHS of the equal sign is defined as the "flow through $S$"

## Conservation of Mass
$$\iiint_{V}{\Bigg( \frac{d\rho}{dt} + \vec\nabla\cdot(\rho\vec{F})\Bigg)dV}=0$$

## Mass Continuity Equation
$$\frac{d\rho}{dt} + \vec\nabla\cdot(\rho\vec{F})=0$$

- Can be used to show that $\vec\nabla\cdot\vec{F}=0$ for incompressible fluids

## Stokes' Theorem
$$\iint_{S}{(\vec\nabla\times\vec{F})\cdot d\vec{A}} = \int_{\partial S}{\vec{F}\cdot d\vec{s}}$$

## Green's Theorem
$$\iint_{S}{\bigg( \frac{\partial F_2}{\partial x} - \frac{\partial F_1}{\partial y} \bigg) dxdy } = \int_{\partial S}{F_1dx+F_2dy}$$

Green's Theorem is essentially a 2D version of Stokes' Theorem
- Left Hand Side:
   -  $\frac{\partial F_2}{\partial x} - \frac{\partial F_1}{\partial y} = \ \text{2D Cross Product}$
   -  $dxdy=dA$
- Right Hand Side
   - $F_1dx + F_2dy = \vec{F}\cdot d\vec{s}$

# Conservative Vector Fields
A vector field $\vec{F}$ is a **gradient flow** if $\vec{F}=\vec\nabla f$. 
- If $\vec{F}=\vec\nabla f$, then $\vec\nabla \times \vec{F}=0$

Moreover, a $\vec{F}=\vec\nabla f$ is a **potential flow** if...
- $\vec\nabla\times \vec{F}=0$ (irrotational) AND $\vec\nabla\cdot\vec{F}=0$ (incompressible) 

## Helmholtz Decomposition
A generic vector field $\vec{F}$ can be broken up into the sum of a irrotational vector field (i.e., zero curl) and an incompressible vector field (i.e., zero divergence)

$$\vec{F} = -\vec\nabla\phi + \vec\nabla \times \vec{A}$$

- $-\vec\nabla\phi$ is the gradient field
- $\vec\nabla\times\vec{A}$ is the solenoidal field

Called the **Hodge Decomposition** in higher dimensions