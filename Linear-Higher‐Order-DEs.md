💜 **Theorem:** A linear homogenous differential equation $\hat{L}y(x)=0$ of order $n$ always has linearly independent solutions. A general solution $y(x)$ can be formed from linearly independent solutions $\{ y_1(x), y_2(x), \dots , y_n(x)\}$ and constant coefficients $\{ k_1,k_2,\dots k_n \}$ as follows:

$$y(x)=k_1y_1(x)+k_2y_2(x)+\cdots+k_ny_n(x)$$

- E.g., suppose $n=2$ and our linear ODE is homogenous. Then there exists two linearly independent solutions $y_1(x)$ and $y_2(x)$, such that the general solution to the ODE is written as...
 
 $$y(x)=k_`y_1(x)+k_2y_2(x)$$

---
💜 **Theorem:** Let $n=2$ and suppose that $y_h(x)$ is the general solution the homogenous equation $\hat{L}y=0$. I.e., 

$$y_h(x)=k_1y_1(x)+k_2y_2(x)$$

Suppose that $y_p(x)$ is a **particular solution** to the nonhomogenous equation $\hat{L}y=\gamma(x)$. Then the general solution to $\hat{L}y=\gamma(x)$ can be written as follows:

$$y(x)=y_h(x)+y_p(x)$$

- In this context, $y_h(x)$ would be called the **homogenous (or complementary) solution** to the nonhomogenous DE. 

---
💜 **Theorem:** Consider an initial value problem with $\hat{L}y=\gamma(x)$ of order $n$ that includes $n$ initial conditions of the form $y(x_0)=c_0$, $y'(x_0)=c_1$, $y''(x_0)$, thru $y^{(n-1)}(x_0)=c_{n-1}$. If $\gamma(x)$ and the coefficient functions $b_0(x)$ thru $b_{n-1}(x)$ are continuous over $x\in[a,b]$ that includes $x_0$, then there is a unique solution that is defined throughout the interval $a\leq x\leq b$.

E.g., the initial value problem that includes the second-order differential equation,

$$\frac{d^2y}{dx^2}+b_1(x)\frac{dy}{dx}+b_0(x)y=\gamma(x)$$

along with the initial conditions $y(x_0)=c_0$ and $y'(x_0)=c_1$, has a unique solution as long as $b_0(x)$, $b_1(x)$, and $\gamma(x)$ are continuous over the interval that includes $x_0$.

The basic concept that underlies this theorem is that the initial conditions provide a means to solve for the constant coefficients and the general solution discussed in the previous two theorems.
