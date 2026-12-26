## 1. Boolean Algebra
| Name        | Common        | Definition                                        | Notations      |
| ----------- | ------------- | ------------------------------------------------- | -------------- |
| Conjunction | AND           | Both propositions must be true                    | $p \land q$    |
| Disjunction | OR            | Either proposition is true                        | $p \lor q$     |
| Negation    | NOT           | Only one input, flip false to true, true to false | $\neg p$       |
| Implication | IF... THEN... | If $p$ is true, $q$ will be true                  | $p \implies q$ |
### Operator Precedence
1. Parentheses
2. Negation
3. Conjunction
4. Disjunction
5. Implication
E.g. $p \land q \lor r$  means $(p \land q) \lor r$

> 💡 Treat AND as $\times$, OR as $+$

### Laws of Boolean Algebra
| Name        | Axiom 1      | Axiom 2      |
| ----------- | ------------ | ------------ |
| Identity    | $x ∧ 1 ≡ x$  | $x ∨ 0 ≡ x$  |
| Null        | $x ∧ 0 ≡ 0$  | $x ∨ 1 ≡ 1$  |
| Idempotency | $x ∧ x ≡ x$  | $x ∨ x ≡ x$  |
| Inverse     | $x ∧ ¬x ≡ 0$ | $x ∨ ¬x ≡ 1$ |

> ⭐️ Idempotency: It's just the same, so operators doesn't matter


| Name          | Axiom(s)                                                   | Hints 💡                                  |
| ------------- | ---------------------------------------------------------- | ----------------------------------------- |
| Commutativity | $x ∧ y ≡ y ∧ x$                                            |                                           |
| Association   | $(x ∧ y) ∧ z ≡ x ∧ (y ∧ z)$<br>$(x ∨ y) ∨ z ≡ x ∨ (y ∨ z)$ | Move brackets                             |
| Distribution  | $x ∧ (y ∨ z) ≡ (x∧y)∨(x∧z)$<br>$x ∨ (y ∧ z) ≡ (x∨y)∧(x∨z)$ | Multiplications<br>AND -> OR<br>OR -> AND |
| Absorption    | $x ∧ (x ∨ y) ≡ x$                                          |                                           |
| de Morgan     | $¬(x ∧ y) ≡ ¬x ∨ ¬y$                                       | Flip operator                             |
| Equivalence   | $x ≡ y ≡ (x ⇒ y) ∧ (y ⇒ x)$                                | Two-way                                   |
| Implication   | $x ⇒ y ≡ ¬x ∨ y$                                           | one-way                                   |
| Involution    | $¬¬x ≡ x$                                                  |                                           |

---
## 2. Natural Deduction
- Propositions as evidence
- Proof $\approx$ providing evidence
- Assumption: A condition under which we believe the goal follows
- Goal: Proposition trying to prove

|               | Introduction                    | Elimination                                                                            |
| ------------- | ------------------------------- | -------------------------------------------------------------------------------------- |
| Definition    | Constructs information required | Extract information based on assumption and prove something else                       |
| $\Rightarrow$ | Assume $\phi$ and prove $\psi$  | If we have $\phi \Rightarrow \psi$ and we have $\phi$, we may conclude $\psi$          |
| $\land$       | Prove both $\phi$ and $\psi$    | If we have $\phi \land \psi$, we may conclude $\phi$ and separately conclude $\psi$    |
| $\lor$        | Prove $\phi$ and/or $\psi$      | Assuming either $\phi$ or $\psi$, we may prove $\rho$                                  |
| $\neg$        | Assume $\phi$ and derive $\bot$ | If we have both $\phi$ and $\neg \phi$, we may conclude any proposition $\psi$ we like |
| $\top$        | We can always derive $\top$     |                                                                                        |
| $\bot$        |                                 | If we have $\bot$, we may conclude any proposition                                     |

> ⭐️ LEM: $\phi \lor \neg \phi \equiv \top$
> 💡Assume $p$ is true for $\Rightarrow$, as consequent always true if antecedent is false

---

## 3. Predicates & Qualifiers
#### Predicates
- Statements that contain variables
- Can have any number of variables
- E.g. The temperature is greater than 18˚C
### Quantifiers
- A way to create a proposition from a propositional function
- Domain: The set of values that a variable can take
#### Universal
 - $\forall$, "for all" elements
 - $\forall x \space P(x)$ is true, if all elements are true
 - $\forall x \space P(x) \equiv P(x_1) \land P(x_2) \land \space ...$
#### Existential
- $\exists$, one or more elements in the domain
- True if any values of $x$ is true
- The true $x_n$ is called a witness
- $\forall x \space P(x) \equiv P(x_1) \lor P(x_2) \lor \space ...$
#### Empty Domains
- $\forall x \space P(x)$ is vacuously true, because no elements are false
- $\exists x \space P(x)$ is trivially false, because no elements are true

### De Morgan's Laws for Quantifiers
$\neg \forall x \space P(x) \equiv \exists x \space \neg P(x)$
$\neg \exists x \space Q(x) \equiv \forall x \space \neg Q(x)$
- Move negations, change operators

---

## 4. Proofs
### Proof Strategies
| Strategy         | Goal              | Approach                         |
| ---------------- | ----------------- | -------------------------------- |
| Direct           | $P \Rightarrow Q$ | Assume $P$, derive $Q$           |
| Indirect         | $P \Rightarrow Q$ | Assume $\neg Q$, derive $\neg P$ |
| Contradiction    | Prove P           | Assume $\neg P$, derive $\bot$   |
| Case Distinction | Prove P           | Split into exhaustive cases      |
### Informal Proofs
| Informal Strategy                 | Key rule(s)                     | How                                       |
| --------------------------------- | ------------------------------- | ----------------------------------------- |
| Direct proof of $P \Rightarrow Q$ | $\Rightarrow I$                 | Assume $P$, derive $Q$                    |
| Applying $P \Rightarrow Q$ to $P$ | $\Rightarrow E$                 | $Q$ (modus ponens)                        |
| Indirect proof (Contrapositive)   | $\Rightarrow I, \neg I, \neg E$ | Prove $\neg Q \Rightarrow \neg P$ instead |
| Proof by contradiction            | LEM, $\neg E$                   | Split $P \lor \neg P$, rule out $\neg P$  |
| Case Distinction                  | $\lor E$                        | Prove goal in each case                   |

### Quantifiers Proof
#### 1. Witness Strategy
- Applies for $\exists x$
- Show example of any elements in set
#### 2. Arbitrary Element Strategy
- For $\forall x$
1. Assume $x$ is arbitrary
2. Proof it with any proof strategies
3. Conclude, "since $x$ is arbitrary, *CLAIM$"

#### 3. Natural Induction
|           | Introduction                                                                                                                                                                                                      | Elimination                                                                                                  |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| $\forall$ | Let $x$ be an arbitrary element of $D$<br>Make no further assumptions of $x$ beyond $D$<br><br>🚨 $x$ must not be a free variable<br>which ensures x is truly arbitrary and not secretly fixed by some hypothesis | If we have $\forall x$, we can conclude $P(t)$ where $t \in D$                                               |
| $\exists$ | If we have $P(t)$ where $t \in D$, we may conclude & take $t$ as witness                                                                                                                                          | If we have $\exists x$ and from the assumption $P(x_0)$, where $x_0$ is fresh, we may prove and conclude $Q$ |

---

## 5. Set Theory
- Sets: an <mark style="background: #FFB86CA6;">unordered</mark> collection of <mark style="background: #BBFABBA6;">distinct objects</mark> called elements.
- Universal: $\mathcal{U}$, Empty: $\emptyset$
- Difference: $A \backslash B = A \cap B^C$

| Name         | Expressions                                                                                                                |
| ------------ | -------------------------------------------------------------------------------------------------------------------------- |
| De Morgan's  | $(A \cup B)^C = A^C \cap B^C$<br>$(A \cap B)^C = A^C \cup B^C$                                                             |
| Commutative  | $A \cup B = B \cup A$<br>$A \cap B = B \cap A$                                                                             |
| Associative  | $A \cup (B \cup C) = (A \cup B) \cup C$<br>$A \cap (B \cap C) = (A \cap B) \cap C$                                         |
| Distributive | $A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$<br>$A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$                       |
| Idempotent   | $A \cup A = A$<br>$A \cap A = A$                                                                                           |
| LEM          | $A \cap A^C = \emptyset$<br>$A \cup A^C = \mathcal{U}$                                                                     |
| Complement   | $(A^C)^C = A$<br>$\mathcal{U}^C = \emptyset$ and $\emptyset^C = \mathcal{U}$                                               |
| Elimination  | $A \cup \emptyset = A$ and $A \cap \emptyset = \emptyset$<br>$A \cup mathcal{U} = mathcal{U}$ and $A \cap \mathcal{U} = A$ |

> 💡To prove sets, unpack stuff first, then apply combinatorics law

### Subset vs Membership
$\subseteq$ : Element in another set
$\in$ : Set in another set
E.g. $A=\{1\}, B=\{1,2\}$
where $A \subseteq B$ and $A \notin B$
### Peano Construction
Empty sets
- $\emptyset = \{\}$: Empty set contains no elements
- $\{\emptyset\}$: Contains 1 element (the empty set)
- $\{\{\emptyset\}\}$: Contains a set that contains the empty set
### Cardinality
- Number of elements contain in a **finite set**
1. $\emptyset = 0$
2. $|A \cup B| \leq |A|+|B|$, if $|A \cup B| = 0$
3. $|A \cap B| \leq min(|A|,|B|)$
4. $|A \cup B| = |A| + |B| - |A+B|$ (i.e. A, B - A and B)
### Power Set
- Set containing all the subset of A
- Denoted as $\mathcal{P}(A)$ or $2^A$
- Let $A = \{ 1, 2, 3 \}$, then $\mathcal{P}(A) = \{ \emptyset, \{1\}, \{2\}, \{3\}, \{1, 2\}, \{1, 3\}, \{2, 3\}, \{1, 2, 3\} \}$
### Cartesian Product
- Set A & B is the set of ordered pairs $\{ (x,y) \space | \space x \in A \land y \in B\}$
- Let $A = \{ 1, 2, 3 \}$ and $B = \{ x, y \}$, then $$A \times B = \{ (1, x), (1, y), (2, x), (2, y), (3, x), (3, y) \}$$
### Set Restriction vs Projection
- Truth set: $\{ x \space | \space x \in D \land P(x)\}$ (i.e. all elements of $D$, where $P(x)$ is true)
-

---

## 6. Functions
#### Properties of Functions
1. Injective (i.e. one-to-one)
	- If 2 outputs are the same, the inputs of those 2 should also be the same
2. Surjective (i.e. onto)
	- For every element $b$ in $B$, there is an element $a$ in $A$, such that $f(a) = b$
3. Bijective (i.e. one-to-one correspondence)
	- If it's both <mark style="background: #FFB86CA6;">injective & surjective</mark>

| Property               | Definition                                           | Arrow Diagram Intuition                             |
| ---------------------- | ---------------------------------------------------- | --------------------------------------------------- |
| Injective (One-to-One) | $\forall x, y \in A.\, (f(x) = f(y) \implies x = y)$ | Every $b \in B$ has **at most one** incoming arrow  |
| Surjective (Onto)      | $\forall b \in B.\, \exists a \in A.\, f(a) = b$     | Every $b \in B$ has **at least one** incoming arrow |
| Bijective              | Both injective and surjective                        | Every $b \in B$ has **exactly one** incoming arrow  |

| Property    | Definition                                                                                  | Exists          |
| ----------- | ------------------------------------------------------------------------------------------- | --------------- |
| Inverse     | The domain value of a given output (e.g.  $f^{-1}(a) = \{2\}$)                              | Bijective only  |
| Preimage    | Sets of value of a given output (e.g. $f^{-1}(b) = \{2, -2 \} \space \| \space f(b) = b^2$) | All functions   |
| Image       | Folded set of range values (e.g. $\{ -2, -1, 0, 1, 2 \} \rightarrow \{0,1,4,9 \}$)          | Surjective only |
| Composition | Take the value from the previous function as the argument                                   |                 |

---

## 7. Relations
Binary relation of R on A $= R \subseteq A \times A$

| Property                                 | Definition                                                                     | Examples                 |
| ---------------------------------------- | ------------------------------------------------------------------------------ | ------------------------ |
| Reflexive                                | iff $\forall x \in A (x,x) \in R$                                              | ✅ $\leq$ and $=$ <br>❌ < |
| Symmetric<br>(Two-way $\Leftrightarrow$) | iff $\forall x, y \in A ((x,y) \in R \Rightarrow (y,x) \in R)$                 | ✅ $=$<br>❌$\leq$ and <   |
| Antisymmetric                            | Opposite of symmetric                                                          | ✅ $\leq$ and <<br>❌ $=$  |
| Transitive                               | $\forall x,y,z \in A (((x,y) \in R \land (y,z) \in R) \Rightarrow (x,z) \in R$ | ✅ $=$, $\leq$, and <     |
- Powers: $R^n= R \circ R^{n-1}$
- Parital orders: Reflexive, antisymmetric and transitive
- Equivalence Relation: Reflexive, symmetric, and transitive.
---
## 8. Induction
1. Prove base case $S(0)$
2. Prove induction step $S(n) \Rightarrow S(n+1)$

>💡Sub R(n) into L(n), when you've found L(n+1)

### Structural Induction
- Used for recursively defined structures
- To prove $Z$, prove $A \rightarrow B \rightarrow C...$
---
## 9. Advanced Set Theory
- Min: $\cap$, Max: $\cup$
- Partition: Split a large set into smaller sets
- **Powerset of Partitioned Set**: If $A_1, \dots, A_n$ partition $B$, then $|\mathcal{P}(B)| = \prod_{i=1}^n |\mathcal{P}(A_i)| = \prod_{i=1}^n 2^{|A_i|}$.
- **Counting Functions & Pigeonhole Principle**:
  * Total functions: $|A \to B| = |B|^{|A|}$ (so $n$-variable truth tables number $2^{(2^n)}$).
  * **Pigeonhole Principle**: If $|A| > |B|$, no injection $A \to B$ exists; if $|A| < |B|$, no surjection exists. Bijections between finite sets require $|A| = |B|$ (yielding $n!$ bijections).
  * **Infinite Cardinality**: $\mathbb{N}, \mathbb{Z}, \mathbb{N}\times\mathbb{N}$ are <mark style="background: #FFB86CA6;">countably infinite</mark> ($\aleph_0$); no injection exists from $\mathbb{R}$ to $\mathbb{N}$.
* **Fuzzy Sets**: Generalises $\mu_{\tilde{A}} : U \to [0, 1]$ to represent partial degrees of membership (e.g., triangular $\text{tri}(a,b,c)$ or trapezoidal $\text{trap}(a,b,c,d)$).

---

## 10. Combinatorics
### Permutations
- Order/Arrange $m$ elements from $n$ distinct items
- $P(n,m) = \frac{n!}{(n-m)!}$
- Repetition: $N= \frac{n!}{n_1!n_2!...n_k!}$, $n_i$ are the counts of each distinct symbol
- Adjacency: Treat it as one block, then swap within the block (e.g. $7! \cdot 2!$)
- Circular order: $(n-1)!$
### Counting Functions
Arbitrary: $|B|^{|A|}$
Injective: $P(|B|, |A|)$
Bijective: $n!$
### Counting Relations
- from A to B: $2^{mn}$
- on A (i.e. $A \times A$): $2^{m^2}$
- Reflexive on A (i.e. must include all $m$ diagonals): $2^{m(m-1)}$
### Combination
- Choose $k$ out of $n$ items
- $\binom n k = \frac{n!}{k!(n-k)!}$
- Binomial: $(x+y)^n=\sum^n_{k=0} \binom n k x^{n-k}y^k$
- Pascal's Identity: $\binom n k = \binom{n-1}{k-1} + \binom{n-1|}{k}$
- Counting subsets: $\sum^n_{k=0} \binom n k$
- Multinomial: $\binom n {k_1,...,k_m} = \frac{n!}{k_1!...k_m!}$
**Inclusion-Exclusion Principle**:
  * Two sets: $|A \cup B| = |A| + |B| - |A \cap B|$.
  * Three sets: $|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|$.

---

## 11. Probability
| Name                         | Definition                                                    |
| ---------------------------- | ------------------------------------------------------------- |
| Sample space $\Omega$        | Set of all possible outcomes                                  |
| Event $E \subseteq \Omega$   | Subset of outcomes                                            |
| Probability Distribution $P$ | Assign a probability $[0,1]$ to each event in the event space |
### Probability Space
1. $P(\Omega) = 1$, i.e. all probability adds up to 1
2. $P\left(\bigcup_i E_i\right) = \sum_i P(E_i)$, i.e. at most one mutually exclusive events can occur
### Uniform Distribution
- Every individual outcome has the exact same probability, within a finite sample space
### Probability Distribution
- $P(\emptyset) = 0$
- If $S \subseteq T$ then $P(S) \leq P(T)$
- $P(\bar S) = 1 - P(S)$
- $P(S \cup T) \leq P(S) + P(T)$ and $P(S \cap T) \leq min(P(S), P(T))$
- $P(S) = \sum_i P(S \cap T_i)$
### Probability Table
Given that $\Omega = \cup^n_{j=1} \space A_j$

$$\begin{array}{c|cccc}
 & A_1 & A_2 & \dots & A_n \\
\hline
 & P(A_1) & P(A_2) & \dots & P(A_n)
\end{array}$$

If $A$ is a partition, and $B$ is other partition
$$\begin{array}{c|cccc|c}
 & A_1 & A_2 & \dots & A_n & \\
\hline
B_1 & P(A_1 \cap B_1) & P(A_2 \cap B_1) & \dots & P(A_n \cap B_1) & P(B_1) \\
B_2 & P(A_1 \cap B_2) & P(A_2 \cap B_2) & \dots & P(A_n \cap B_2) & P(B_2) \\
\vdots & \vdots & \vdots & \ddots & \vdots & \\
B_m & P(A_1 \cap B_m) & P(A_2 \cap B_m) & \dots & P(A_n \cap B_m) & P(B_m) \\
\hline
 & P(A_1) & P(A_2) & \dots & P(A_n) & 
\end{array}$$

---

## 12. Conditional Probability
- $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$, i.e. Given that B has occurred, find probability of A
- For a partition $\{B_i\}$ of $\Omega$, $P(A) = \sum_i P(A \mid B_i) P(B_i)$.
- Bayes Theorem $$P(A|B) = \frac{P(B|A) \cdot P(A)}{P(B|A) \cdot P(A) + P(B|\bar A) \cdot P(\bar A)}$$
- Independence: Probability of this event won't affect the others' probability

---

## 13. Random Variables
- Probability Mass Function $p_X(x)$: $P(X=x)$
- Cumulative Distribution Function $c_X(x)$: $P(X \leq x)$
- Jointly Distributed: $P(X=2, Y=3)$
- Marginal Distribution: $P(Y=y) = \sum_x P(X=x, Y=y)$

---

## 14. Expectations
### Expected Value
- **Theoretical** <mark style="background: #FFB86CA6;">mean</mark>
- $E[X+Y] = E[X] + E[Y]$
- $E[cX]= c \cdot E[X]$
- Holds even if random variables are not independent
### Variance
- Measures <mark style="background: #FFB86CA6;">how spread out</mark> the distribution <mark style="background: #BBFABBA6;">around its mean</mark>
- $Var[X] = E[(X-E[X])^2]$
* **Scaling & Shifting**: $\text{Var}[aX + b] = a^2 \text{Var}[X]$ (variance is **not** linear).
---
## 15. Distributions
## Bernoulli's Distribution
- A random variable with 2 outcomes
- Specified by a parameter $0 \leq p \leq 1$ probability of success
- Do this $n$ times $\Rightarrow$ Binomial distribution
## Geometric Distribution
- How long until we see a success![[Screenshot 2026-11-30 at 11.25.43 AM.png|490]]
- Memoryless: Past failures won't affect future probability of success
## Poisson Distribution
- Limit of Binomial, where $n \rightarrow \infty$
1. Singly (No 2 events occur at the same time)
2. Occurs independently
3. Occurs at fixed rate
4. Occurs randomly

|                       | $P(X=x)$                                           | E(X)            | Var(X)                 |
| --------------------- | -------------------------------------------------- | --------------- | ---------------------- |
| Binomial $B(n,p)$     | $\binom n x p^x (1-p)^{n-x}$                       | $np$            | $np (1-p)$             |
| Uniform $U(n)$        | $\frac 1 n$                                        | $\frac{n+1}{2}$ | $\frac 1 {12} (n^2-1)$ |
| Geometric $Geo(p)$    | $(1-p)^{x-1}p$                                     | $\frac 1 p$     | $\frac{1-p}p^2$        |
| Poisson $Po(\lambda)$ | $P(X=k) = e^{-\lambda} \cdot \frac{\lambda^k}{k!}$ | $\lambda$       | $\lambda$              |


|                                         | p.d.f                                                                  | $E(X)$            | $Var(X)$               |
| --------------------------------------- | ---------------------------------------------------------------------- | ----------------- | ---------------------- |
| Continuous Uniform Distribution $[a,b]$ | $\frac 1 {b-a}$                                                        | $\frac 1 2 (a+b)$ | $\frac 1 {12} (b-a)^2$ |
| Exponential                             | $\lambda e^{-\lambda x}$                                               | $\frac 1 \lambda$ | $\frac 1 {\lambda^2}$  |
| Normal $N(\mu, \sigma^2)$               | $\frac{1}{\sigma \sqrt{2\pi}}e^{-\frac 1 2 (\frac {x-\mu}{\sigma})^2}$ | $\mu$             | $\sigma^2$             |
|                                         |                                                                        |                   |                        |

---
#Summary