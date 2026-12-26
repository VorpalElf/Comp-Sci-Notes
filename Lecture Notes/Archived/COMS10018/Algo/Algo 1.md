---
Date & Time: 26-12-2026 12:59
Lecturer:
Course Name:
Lecture Name: Big O Notation
---
## Asymptotic Complexity
- For large enough $n$, constant matters less
- For small $n$, <mark style="background: #FFB86CA6;">most</mark> algorithms are fast anyway
- $f(n) \geq g(n)$
## Racetrack Principle
If the following holds:
1. $f(k) \geq g(k)$
2. $f'(n) \geq g'(n)$ for every $n \geq k$
Then for every $n \geq k$, it holds that $f(n) \geq g(n)$
## Proofs
Prove that $f \in O(g)$
- Find $c, n_0$ such that $f(n) \leq c \cdot g(n)$, for all $n \geq n_0$
Prove that $f \notin O(g)$
- Proof by contradiction
⭐️ $\lim_{n\to\infty}\frac{f(n)}{g(n)}$ to find the range of $c$
💡 You can make all terms with the same max power, when $n \leq n^k$ for all $n \geq 1$



---
