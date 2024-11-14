# $Z$-basis with two qubits
General state as a superposition of basis states:

$$c_0 \ket{00} + c_1\ket{01} + c_2\ket{10} + c_3\ket{11}$$ 

- If we measure two qubits in the $Z#-basis we get...
  - $\ket{00}$ with a probability $|c_0|^2$
  - $\ket{01}$ with a probability $|c_1|^2$
  - $\ket{10}$ with a probability $|c_2|^2$
  - $\ket{11}$ with a probability $|c_3|^2$

# $Z$-basis with three qubits
General state as a superposition of basis states:

$$c_0 \ket{000} + c_1 \ket{001} + c_2 \ket{010} + c_3 \ket{011} + c_4 \ket{100} + c_5 \ket{101} + c_6 \ket{110} + c_7 \ket{111}$$

Sometimes, binary strings are written as decimal numbers:
- For three qubits, the general state of a superposition of basis states in this form can be written as follows:

$$\sum_{j=0}^{7}{c_j\ket{j}}$$

## Little Endian Convention
An arbitrary $Z$-basis state takes the form 

$$\ket{b_2b_1b_0}$$

The decimal representation here is...

$$2^2b_2 + 2^1b_1 + 2^0 b_0$$

✨ Here, the qubit is labeled right-to-left, starting with the $2^0$ digit

## Big Endian Convention
✨ Here, the qubit is labeled left-to-right, starting with the $2^2$ digit

# $Z$-basis with $n$ qubits
If there are $n$ qubits, then there must be $2^n$ $Z$ basis states
- We can label an arbitrary $n$-bit string as follows:

$$\ket{b_{n-1}\dotsb_1b_0}=\ket{2^{n-1}b_{n-1}+\cdots+2^1b_1+2^0b_0}$$

Alternatively, we can write a $n$ qubits, each in a state of $\ket{0}$ as follows:

$$\ket{0^n}$$

## Single Qubits
Recall: We can parameterize a general state on the Bloch sphere as...

$$\cos{\frac{\theta}{2}}\ket{0} + e^{i\phi}\sin{\frac{\theta}{2}}\ket{1}$$

For an $n>1$ qubit system, there are too many parameters to represent in 3D. Thus, there is no Bloch sphere representation for a general multi-qubit state.

# $\text{CNOT}$ Gates
## Some Identities
$$\text{CNOT}_{01} = (H\otimes H)\text{CNOT}(H \otimes H)$$

$$\text{CNOT} = (H\otimes H)\text{CNOT}_{01}(H \otimes H)$$


$$\text{CNOT}\ket{+}\ket{+}=\ket{+}\ket{+}$$
$$\text{CNOT}\ket{+}\ket{-}=\ket{-}\ket{-}$$
$$\text{CNOT}\ket{-}\ket{+}=\ket{-}\ket{+}$$
$$\text{CNOT}\ket{-}\ket{-}=\ket{+}\ket{-}$$

## Bell States
$$\begin{align*} \text{CNOT}\ket{+}\ket{0} &= \text{CNOT}\frac{1}{\sqrt{2}}(\ket{00} + \ket{10}) &= \frac{1}{\sqrt{2}} (\ket{00} + \ket{11}) &= \ket{\Phi^+} \end{align*}$$

$$\begin{align*} \text{CNOT}\ket{-}\ket{0} &= \text{CNOT}\frac{1}{\sqrt{2}}(\ket{00} - \ket{10}) &= \frac{1}{\sqrt{2}} (\ket{00} - \ket{11}) &= \ket{\Phi^-} \end{align*}$$  

$$\begin{align*}\text{CNOT}\ket{+}\ket{1} &= \text{CNOT}\frac{1}{\sqrt{2}}(\ket{01} + \ket{11}) &= \frac{1}{\sqrt{2}} (\ket{01} + \ket{10}) &= \ket{\Psi^+}\end{align*}$$

$$\begin{align*}\text{CNOT}\ket{-}\ket{1} &= \text{CNOT}\frac{1}{\sqrt{2}}(\ket{01} - \ket{11}) &= \frac{1}{\sqrt{2}} (\ket{01} - \ket{10}) &= \ket{\Psi^-}\end{align*}$$

# Kronecker Product Stuff
$$(A\otimes A)(A\otimes A) = I\otimes I$$