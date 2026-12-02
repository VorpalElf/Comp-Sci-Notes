---
Date & Time: 30-11-2026 11:00
Lecturer:
  - Eddie Jones
Course Name:
  - COMS10014
Lecture Name: Discrete Distribution
---
## Bernoulli's Distribution
- A random variable with 2 outcomes
- Specified by a parameter $0 \leq p \leq 1$ probability of success
- $X \sim Ber(p)$
$$E[X] = \sum^1_{x=0} x \cdot p_X(x) = p$$
$$Var(x) = E[X^2]-E[X]^2 = p(1-p)$$
- Do this $n$ times $\Rightarrow$ Binomial distribution
## Binomial Distribution
$$P(X=k) = {n \choose k} p^k (1-p)^{n-k}$$
$$E[X] = E[\sum^{n-1}_{i=0}X_i] = np$$
$$Var[X] = np (1-p)$$
## Geometric Distribution
- How long until we see a success![[Screenshot 2026-11-30 at 11.25.43 AM.png|490]]
$$P(X=k)=(1-p)^{k-1}\cdot p$$
$$E[X] = \frac{1}{p}$$
$$Var[X]=\frac{1-p}{p^2}$$
- Memoryless: Past failures won't affect future probability of success
## Poisson Distribution
- Limit of Binomial, where $n \rightarrow \infty$
$$P(X=k) = e^{-\lambda} \cdot \frac{\lambda^k}{k!}$$
$$E[X]= Var[X] = \lambda$$
1. Singly (No 2 events occur at the same time)
2. Occurs independently
3. Occurs at fixed rate
4. Occurs randomly



---
