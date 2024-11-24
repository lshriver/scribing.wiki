# Probability Mass Functions
## Binomial Distribution 🪙

$X\sim\text{Binomial}(n,p)$ represents the number of 'successes' in $n$ independent Bernoulli trials. It has the following probability mass function:

$$\mathbb{P}(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$$

📝 Notes:
- The binomial distribution can be approximated by the Gaussian distribution for $n\gtrapprox 30$ and sufficiently large $p$.
- The binomial distribution can be approximated by the Poisson distribution for sufficiently small $p$.

## Poisson Distribution 🔮
$X\sim\text{Poisson}(\lambda)$ represents the number of 'rare events' that occur over some interval. It has the following probability mass function:

$$\mathbb{P}(X=k)=\frac{\lambda^k}{k!}e^{-\lambda}$$

📝 Notes:
- The Poisson distribution approximates the binomial distribution for sufficiently small $p$.
  - Here, $\lambda = np$
- The Poisson distribution is intimately related to the exponential distribution.
- A sequence of events that occur according to the Poisson distribution are called **Poisson processes**.
- A Poisson process written as the probability of an $k$ events occurring over some time interval $t$ has the following distribution:

$$\mathbb{P}(X=k \text{ events in time } t) = \frac{\lambda^k}{k!}e^{-\lambda t}$$

  where $\lambda=$ the expected number of events per unit time.

## Geometric Distribution

$X\sim\text{Geometric}(p)$ gives the probability that the first 'success' in a sequence of independent Bernoulli trials happens on the $n$th trial. It has the following probability mass function:

$$ \mathbb{P}(X=n) = (1-p)^{n-1}p$$

# Probability Density Functions
## Gaussian Distribution

The probability distribution for $X\sim\mathcal{N}(\mu,\sigma^2)$:

$$f_X(x)=\frac{1}{\sqrt{2\pi}\sigma}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$

📝 Notes:
- The Gaussian distribution approximates the binomial distribution for $n \gtrapprox 30$ and sufficiently large $p$.
  - Here, $\mu \approx np$ and $\sigma^2 \approx np(1-p)$

## Exponential Distribution 💡
$T\sim\text{Exponential}(\lambda)$ gives the probability that the wait time between two consecutive events in a Poisson process is $T=t$. It has the following probability density function:

$$f_T(t)=\begin{cases}
  \lambda e^{-\lambda t} & t\geq 0 \\
  0 & t<0 \\
\end{cases}$$

📝 Notes: 
- The exponential distribution is intimately related to the Poisson distribution.
- The exponential distribution is a special case of the gamma distribution (probability of wait time for $r=1$ st event).

### Memoryless Property

$$\mathbb{P}(T>t+s|T>s)=\mathbb{P}(T>s)$$

### Hazard Rate

$$\mathbb{P} (t \leq T \leq t+dt) = 1-e^{-\lambda dt} \approx \lambda dt $$

## Gamma Distribution
$T_r\sim\text{Gamma}(r,\lambda)$ gives the probability the $r$ th event in a Poisson process occurs at time $t$. It has the following probability density function:

$$f_{T_r}(t)=e^{-\lambda t}\frac{\lambda^r t^{r-1}}{(r-1)!}$$

📝 Notes: 
- The gamma distribution is a generalization of the exponential distribution.