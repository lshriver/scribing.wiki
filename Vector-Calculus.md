# Some Identities
$$\vec\nabla \times \vec\nabla f = 0 $$

$$\vec{\nabla}\cdot \Big(\vec\nabla \times \vec{F}\Big) = 0$$

# Gauss' Divergence Theorem
$$\iint_{S}{\vec{F}\cdot\vec{n}dS} = \iiint_{V}{\vec\nabla\cdot\vec{F}dV}$$

## Conservation of Mass
$$\iiint_{V}{\Bigg( \frac{d\rho}{dt} + \vec\nabla\cdot(\rho\vec{F})\Bigg)dV}=0$$

## Mass Continuity Equation
$$\frac{d\rho}{dt} + \vec\nabla\cdot(\rho\vec{F})=0$$

- Can be used to show that $\vec\nabla\cdot\vec{F}=0$ for incompressible fluids

## Stokes' Theorem
$$\iint_{S}{(\vec\nabla\times\vec{F})\cdot d\vec{A}} = \int_{\partial S}{\vec{F}\cdot d\vec{s}}$$

## Green's Theorem
$$\iint_{S}{\underbrace{\bigg( \frac{\partial F_2}{\partial x} - \frac{\partial F_1}{\partial y} \bigg)}_{\vec\nabla\times\vec{F} \ \text{(2D Cross Product)}} dxdy } = \int_{\partial S}{F_1dx+F_2dy}$$