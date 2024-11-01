# Bloch Sphere 🌐
![image](https://github.com/user-attachments/assets/39b8385d-6861-4183-aaed-562e3e0eeafe)

## Z Basis

$$\ket{0}=\begin{bmatrix}1 & 0\end{bmatrix}^T$$ 
$$\ket{1}=\begin{bmatrix}0 & 1\end{bmatrix}^T$$

## X Basis

$$\ket{+}=\frac{1}{\sqrt{2}}\big( \ket{0} + \ket{1} \big)$$
$$\ket{-}=\frac{1}{\sqrt{2}}\big( \ket{0} - \ket{1} \big)$$

### Z basis written in terms of the X basis

$$\ket{0}=\frac{1}{\sqrt{2}}\big( \ket{+} + \ket{-} \big)$$
$$\ket{1}=\frac{1}{\sqrt{2}}\big( \ket{+} - \ket{-} \big)$$

## Y Basis

$$\ket{i}=\frac{1}{\sqrt{2}}\big( \ket{0} + i\ket{1} \big)$$
$$\ket{-i}=\frac{1}{\sqrt{2}}\big( \ket{0} - i\ket{1} \big)$$

### Z basis written in terms of the Y basis

$$\ket{0}=\frac{1}{\sqrt{2}}\big( \ket{i} + \ket{-i}\big)$$
$$\ket{1}=\frac{-i}{\sqrt{2}}\big( \ket{i} - \ket{-i}\big)$$

# 🔮 One-Qubit Quantum Gates
📝 Notes
- Any classically reversible gate is a valid quantum gate
- Matrices corresponding to a quantum gate are Hermitian
  - Quantum gates preserve unity

## Identity Gate

$$I\ket{0}=\ket{0}$$
$$I\ket{1}=\ket{1}$$

## Pauli X Gate (or, the NOT Gate)
🌐 Corresponds with a $180^\circ$ counter-clockwise rotation about the $x$-axis

$$X\ket{0}=\ket{1}$$
$$X\ket{1}=\ket{0}$$

## Pauli Y gate
🌐 Corresponds with a $180^\circ$ counter-clockwise rotation about the $y$-axis  

📝 This is not a classical gate because of the imaginary weights

$$Y\ket{0}=i\ket{1}$$
$$Y\ket{1}=-i \ket{0}$$

## Pauli Z gate 

🌐 Corresponds with a $180^\circ$ counter-clockwise rotation about the $z$-axis

$$Z\ket{0}=\ket{0}$$
$$Z\ket{1}=-\ket{1}$$

---
## Phase gate $S$
📝 $S^2 = Z$

🌐 Corresponds with a $90^\circ$ counter-clockwise rotation about the $z$-axis

$$S\ket{0}=\ket{0}$$
$$S\ket{1}=i\ket{1}$$


## $$T$$ Gate
📝 $T^2 = S$ or the fourth root of the $Z$ gate

🌐 Corresponds with at a $45^\circ$ counter-clockwise rotation about the $z$-axis

$$T\ket{0}=\ket{0}$$
$$T\ket{1}=e^{i\frac{\pi}{4}}\ket{1}$$


## $$R_Z(\theta)$$ Gate
📝 $R_Z(\theta)$ is a generalized version of the $Z$, $S$, and $T$ gates

🌐 Corresponds with a counter-clockwise rotation about the $z$-axis by $\theta$ units of rotation

$$R_Z(\theta)\ket{0}=\ket{0}$$
$$R_Z(\theta)\ket{1}=e^{i\theta}\ket{1}$$


## Hadamard gate $H$
🌐 Corresponds with a $180^\circ$ counter-clockwise rotation about the $x,z$-axis

$$H\ket{0}=\frac{1}{\sqrt{2}}\big( \ket{0} + \ket{1} \big) = \ket{+}$$
$$H\ket{1}=\frac{1}{\sqrt{2}}\big( \ket{0} - \ket{1} \big) = \ket{-}$$

---

![one-qubit quantum gates](https://github.com/user-attachments/assets/008aeb30-0fae-4d12-bc59-c6832a1edc82)


---

A rotation by an angle $\theta$ about an axis $\hat{n}=n_x\hat{x}+n_y\hat{y}+n_z\hat{z}$ can be written as follows:

$$U=e^{i\gamma}\Bigg[ \cos{\bigg(\frac{\theta}{2}\bigg)}I - i\sin{\bigg( \frac{\theta}{2} \bigg)}\big(n_xX + n_yY + n_zZ\big) \Bigg]$$

---

- Quantum gates are unitary matrices, and unitary matrices are quantum gates
- A quantum gate $U$ is always reversible, and its inverse is $U^\dagger$

---
# Online Resources
Bloch Sphere Visualization 🌐
- [https://bloch.kherb.io/](https://bloch.kherb.io/)

Quantum Circuit Tools 🧰 
- [https://algassert.com/quirk](https://algassert.com/quirk)
- [https://thequantumlaend.de/quantum-circuit-designer/](https://thequantumlaend.de/quantum-circuit-designer/)

Quantum Libraries 🐍📚
- [https://pennylane.ai/qml/demos/tutorial_tn_circuits/](https://pennylane.ai/qml/demos/tutorial_tn_circuits/)

