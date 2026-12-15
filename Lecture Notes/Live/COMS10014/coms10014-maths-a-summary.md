# COMS10014: Mathematics for Computer Science A — Complete Summary

A concise, topic-ordered reference covering Lectures 01 through 20, structured for rapid review across logic, proofs, sets, combinatorics, and probability.

---

## 1. Booleans & Boolean Algebra (Lectures 01–02)

Propositions evaluate to true ($\top$ or $1$) or false ($\bot$ or $0$), and compound formulas are built from core Boolean operators whose semantics are defined by truth tables.

| Name | Common | Definition | Notation |
| --- | --- | --- | --- |
| Conjunction | AND | Both propositions must be true | $p \land q$ |
| Disjunction | OR | Either proposition is true | $p \lor q$ |
| Negation | NOT | Flips $\top$ to $\bot$ and $\bot$ to $\top$ | $\neg p$ |
| Implication | IF... THEN... | False only when $p$ is $\top$ and $q$ is $\bot$ | $p \implies q$ |
| Exclusive Or | XOR | True when exactly one input is true | $p \oplus q$ |

* **Operator Precedence**: Parentheses $>$ Negation ($\neg$) $>$ Conjunction ($\land$) $>$ Disjunction ($\lor$) $>$ Implication ($\implies$). Implication associates to the right ($p \implies q \implies r$ means $p \implies (q \implies r)$).
* **Functional Completeness**: $\{\land, \lor, \neg\}$ can express any Boolean function (by taking the disjunction of conjunctions for every true row in a truth table).
* **Equivalence ($p \equiv q$)**: Two formulas have identical truth tables; $\phi \equiv \top$ is a **tautology**.

### Laws of Boolean Algebra

The following equivalences allow algebraic simplification of propositional formulas without truth tables.

| Name | Axiom 1 | Axiom 2 | Hints |
| --- | --- | --- | --- |
| Identity | $x \land \top \equiv x$ | $x \lor \bot \equiv x$ | Neutral elements |
| Null (Domination) | $x \land \bot \equiv \bot$ | $x \lor \top \equiv \top$ | Absorbing constants |
| Idempotency | $x \land x \equiv x$ | $x \lor x \equiv x$ | Same operand |
| Inverse / LEM | $x \land \neg x \equiv \bot$ | $x \lor \neg x \equiv \top$ | Unsatisfiable vs valid |
| Commutativity | $x \land y \equiv y \land x$ | $x \lor y \equiv y \lor x$ | Order-insensitive |
| Associativity | $(x \land y) \land z \equiv x \land (y \land z)$ | $(x \lor y) \lor z \equiv x \lor (y \lor z)$ | Move brackets |
| Distributivity | $x \land (y \lor z) \equiv (x \land y) \lor (x \land z)$ | $x \lor (y \land z) \equiv (x \lor y) \land (x \lor z)$ | Distribute over other op |
| Absorption | $x \land (x \lor y) \equiv x$ | $x \lor (x \land y) \equiv x$ | Absorbs redundant term |
| De Morgan | $\neg(x \land y) \equiv \neg x \lor \neg y$ | $\neg(x \lor y) \equiv \neg x \land \neg y$ | Negate and flip op |
| Implication | $x \implies y \equiv \neg x \lor y$ | — | One-way conditional |
| Equivalence | $x \equiv y$ matches $(x \implies y) \land (y \implies x)$ | — | Two-way biconditional |
| Involution | $\neg\neg x \equiv x$ | — | Double negation |

---

## 2. Natural Deduction: Propositional (Lectures 03–04)

Natural deduction treats propositions as evidence, proving a **goal** from **assumptions** currently in **scope** using introduction ($\text{I}$) and elimination ($\text{E}$) rules.

| Connective | Introduction (Construct) | Elimination (Extract) |
| --- | --- | --- |
| $\implies$ | Assume $\phi$ and prove $\psi$ | From $\phi \implies \psi$ and $\phi$, conclude $\psi$ (modus ponens) |
| $\land$ | Prove both $\phi$ and $\psi$ | From $\phi \land \psi$, conclude $\phi$ and separately conclude $\psi$ |
| $\lor$ | Prove $\phi$ alone, or prove $\psi$ alone | From $\phi \lor \psi$, prove $\rho$ assuming $\phi$ and prove $\rho$ assuming $\psi$ |
| $\neg$ | Assume $\phi$ and derive $\bot$ | From $\phi$ and $\neg\phi$, conclude any $\psi$ (or $\bot$) |
| $\top$ | Always derivable with no assumptions | — |
| $\bot$ | — | From $\bot$, conclude any proposition $\psi$ |

* **Law of Excluded Middle (LEM)**: $\phi \lor \neg\phi$ may be introduced at any point without assumptions.
* **Scope**: Assumptions introduced inside an indentation block (e.g., for $\implies\text{I}$ or $\lor\text{E}$) are unavailable once that block closes.

---

## 3. Predicates & Quantifiers (Lecture 05)

Predicate logic extends propositional logic with variables, $n$-ary functions, $n$-ary predicates, and quantifiers over a specified **domain** $D$.

* **Free vs Bound Variables**: A variable is **bound** if it lies within the scope of $\forall x$ or $\exists x$; otherwise it is **free**. A formula with no free variables is **closed**. Bound variables can be renamed via **$\alpha$-renaming** to any name not appearing free in the body.
* **Quantifier Precedence**: Quantifiers bind tighter than all propositional connectives ($\forall x\, P(x) \lor Q(x)$ means $(\forall x\, P(x)) \lor Q(x)$).

| Quantifier | Meaning | Finite Domain $D = \{x_1, \dots, x_n\}$ | Empty Domain ($D = \emptyset$) | Disproving |
| --- | --- | --- | --- | --- |
| Universal ($\forall x : D.\, P(x)$) | Holds for every $x \in D$ | $P(x_1) \land \dots \land P(x_n)$ | Vacuously **true** | Find one **counterexample** $x_0$ with $\neg P(x_0)$ |
| Existential ($\exists x : D.\, P(x)$) | Holds for at least one $x \in D$ | $P(x_1) \lor \dots \lor P(x_n)$ | Trivially **false** | Prove $\forall x : D.\, \neg P(x)$ |

* **De Morgan's Laws for Quantifiers**: $\neg(\forall x\, P(x)) \equiv \exists x\, \neg P(x)$ and $\neg(\exists x\, Q(x)) \equiv \forall x\, \neg Q(x)$.
* **Nested Quantifiers**: Order matters. $\exists x\, \forall y\, P(x,y) \models \forall y\, \exists x\, P(x,y)$, but the converse does not generally hold.
* **Natural Language Translation**:
  * Universal ("All $X$ satisfy $P$") uses $\implies$: $\forall x : D.\, (X(x) \implies P(x))$.
  * Existential ("Some $X$ satisfies $P$") uses $\land$: $\exists x : D.\, (X(x) \land P(x))$. Never use $\implies$ with $\exists$, as non-$X$ elements make it vacuously true.

---

## 4. Proofs & Predicate Natural Deduction (Lecture 06)

Informal mathematical proofs unpack definitions, calculate, and pack results back, corresponding directly to formal natural deduction rules.

| Strategy | Goal | Approach | Formal Rules |
| --- | --- | --- | --- |
| Direct | $P \implies Q$ | Assume $P$, derive $Q$ | $\implies\text{I}$ (and $\implies\text{E}$ for modus ponens) |
| Indirect (Contrapositive) | $P \implies Q$ | Assume $\neg Q$, derive $\neg P$ | $\implies\text{I}, \neg\text{I}, \neg\text{E}$ |
| Contradiction | Prove $P$ | Assume $\neg P$, derive $\bot$ | LEM, $\neg\text{E}$ |
| Case Distinction | Prove $P$ | Split into exhaustive cases, prove $P$ in each | $\lor\text{E}$ |

### Quantifier Proof Strategies & Rules

Universal and existential statements extend natural deduction with rules governing arbitrary elements and fresh witnesses.

| Quantifier | Introduction (Proving) | Elimination (Using Hypothesis) |
| --- | --- | --- |
| $\forall$ ($\forall\text{I}, \forall\text{E}$) | **Arbitrary Element**: Let $x \in D$ be arbitrary (no extra assumptions; $x$ must not appear free in current assumptions), prove $P(x)$ | **Instantiate**: From $\forall x : D.\, P(x)$, conclude $P[t/x]$ for any term $t \in D$ |
| $\exists$ ($\exists\text{I}, \exists\text{E}$) | **Witness**: Construct $t \in D$ and prove $P(t)$ | **Fresh Witness**: From $\exists x : D.\, P(x)$, introduce fresh $x_0$ (not in proof or conclusion $Q$), assume $P(x_0)$ to prove $Q$ |

* **Uniqueness Proofs ($\exists! x.\, P(x)$)**: Equivalent to $\exists x.\, P(x) \land \forall y.\, (P(y) \implies y = x)$. Requires two steps: (1) **Existence** (find a witness), and (2) **Uniqueness** (assume $P(a)$ and $P(b)$ and show $a = b$, or assume $a \neq b$ and derive $\bot$).

---

## 5. Set Theory Fundamentals & Operations (Lectures 07–08)

A **set** is an unordered collection of distinct elements, completely determined by its members: $X = Y \iff \forall a\, (a \in X \iff a \in Y)$.

* **Core Relations & Operators** (within universe $U$):
  * **Subset**: $X \subseteq Y \iff \forall a\, (a \in X \implies a \in Y)$. To prove $X = Y$, show $X \subseteq Y$ and $Y \subseteq X$. Note $\emptyset \subseteq S$ for every set $S$.
  * **Union**: $A \cup B = \{x \in U \mid x \in A \lor x \in B\}$
  * **Intersection**: $A \cap B = \{x \in U \mid x \in A \land x \in B\}$
  * **Difference**: $A \setminus B = \{x \in A \mid x \notin B\} = A \cap B^c$
  * **Complement**: $A^c = U \setminus A = \{x \in U \mid x \notin A\}$

| Set Law         | Identity 1                                       | Identity 2                                       |
| --------------- | ------------------------------------------------ | ------------------------------------------------ |
| De Morgan       | $(A \cup B)^c = A^c \cap B^c$                    | $(A \cap B)^c = A^c \cup B^c$                    |
| Distributive    | $A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$ | $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ |
| Excluded Middle | $A \cup A^c = U$                                 | $A \cap A^c = \emptyset$                         |
| Elimination     | $A \cup \emptyset = A$, $A \cup U = U$           | $A \cap \emptyset = \emptyset$, $A \cap U = A$   |
| Complement      | $(A^c)^c = A$                                    | $U^c = \emptyset$, $\emptyset^c = U$             |

* **Indexed Families**: $\bigcup_{i \in I} A_i$ (elements in at least one $A_i$) and $\bigcap_{i \in I} A_i$ (elements in every $A_i$).
* **Sets of Sets ($\in$ vs $\subseteq$)**: All four combinations of $X \in Y$ and $X \subseteq Y$ are possible (e.g., for $A = \{1\}$ and $D = \{\{1\}\}$, $A \in D$ holds but $A \subseteq D$ does not).
* **Cardinality ($|A|$)**: Number of elements in finite $A$. $|\emptyset| = 0$, $|A \cup B| = |A| + |B| - |A \cap B|$, $|A^c| = |U| - |A|$.
* **Powerset ($\mathcal{P}(A)$)**: Set of all subsets of $A$ ($T \in \mathcal{P}(A) \iff T \subseteq A$). Never empty ($\emptyset \in \mathcal{P}(A)$); $|\mathcal{P}(A)| = 2^{|A|}$.
* **Cartesian Product ($A \times B$)**: $\{(a, b) \mid a \in A \land b \in B\}$, where $(a,b) = (c,d) \iff a=c \land b=d$. $|A \times B| = |A| \cdot |B|$.
* **Set Restriction vs Projection**: Restriction $\{x \in D \mid P(x)\}$ forms the **truth set** of predicate $P$ ($\forall x:D.\, P(x)$ holds iff truth set is $D$; $\exists! x.\, P(x)$ iff singleton). Projection $\{f(a) \mid a \in A\}$ applies $f$ to each $a \in A$ and need not be a subset of $A$.

---

## 6. Functions (Lecture 09)

For non-empty sets $A$ (domain) and $B$ (codomain), a **function** $f : A \to B$ is a subset of $A \times B$ where every $a \in A$ appears **exactly once** on the left-hand side of a pair $(a, b)$.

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
- **Inverse ($f^{-1} : B \to A$)**: Exists iff $f$ is bijective; $f^{-1}(b) = a \iff f(a) = b$.
* **Preimage ($f^* : B \to \mathcal{P}(A)$)**: Always exists for any function: $f^*(b) = \{a \in A \mid f(a) = b\}$. For bijections, $f^*(b) = \{f^{-1}(b)\}$.
* **Image**: $\{f(a) \mid a \in A\} = \{b \in B \mid \exists a \in A.\, f(a) = b\}$. Equals $B$ iff $f$ is surjective. Direct image of $S \subseteq A$ is $f_*(S) = \{f(s) \mid s \in S\}$.
* **Composition ($g \circ f : A \to C$)**: For $f: A \to B$ and $g: B \to C$, $(g \circ f)(a) = g(f(a))$. Composition preserves injectivity and surjectivity.

---

## 7. Relations (Lecture 10)

A **binary relation** $R$ on sets $A, B$ is any subset $R \subseteq A \times B$ (allowing empty sets and multiple outputs per input). Domain $\text{dom}(R) = \{x \mid (x,y) \in R\}$, range $\text{ran}(R) = \{y \mid (x,y) \in R\}$, inverse $R^{-1} = \{(y,x) \mid (x,y) \in R\}$.

| Property (on $R \subseteq A \times A$) | Formal Condition | Examples |
| --- | --- | --- |
| Reflexive | $\forall x \in A.\, (x, x) \in R$ | $=$, $\le$ (not $<$) |
| Symmetric | $\forall x, y \in A.\, (x, y) \in R \implies (y, x) \in R$ | $=$ (not $\le$) |
| Antisymmetric | $\forall x, y \in A.\, ((x, y) \in R \land (y, x) \in R \implies x = y)$ | $=$, $\le$, $\subseteq$ |
| Transitive | $\forall x, y, z \in A.\, ((x, y) \in R \land (y, z) \in R \implies (x, z) \in R)$ | $=$, $\le$, $<$, $\subseteq$ |

* **Composition & Powers**: For $R \subseteq A \times B$ and $S \subseteq B \times C$, $S \circ R = \{(a,c) \mid \exists b \in B.\, (a,b) \in R \land (b,c) \in S\}$. Powers on $A$: $R^0 = \text{id}$, $R^1 = R$, $R^{n+1} = R^n \circ R$.
* **Partial Order (Poset)**: Reflexive, antisymmetric, and transitive (e.g., $\subseteq$). A **total order** additionally satisfies $\forall x, y \in A.\, (x,y) \in R \lor (y,x) \in R$ (e.g., $\le$ on $\mathbb{Z}$).
* **Equivalence Relation**: Reflexive, symmetric, and transitive. Every equivalence relation corresponds to equality after applying a function: $(a,b) \in R \iff f(a) = f(b)$.
* **Equivalence Class ($[a]_R$)**: $\{s \in A \mid (a, s) \in R\}$. For modular arithmetic ($\equiv \pmod n$), $\mathbb{Z}_n = \{0, 1, \dots, n-1\}$ partitions $\mathbb{Z}$ into remainder classes.

---

## 8. Induction (Lecture 11)

Induction proves universal statements over infinite, well-ordered or recursively defined domains by reducing larger cases to smaller ones.

* **Induction over $\mathbb{N}$**: To prove $S(n)$ for all $n \ge k$:
  1. **Base Case**: Prove $S(k)$ (usually $k=0$ or $k=1$).
  2. **Induction Step**: Assume $S(n)$ (the induction hypothesis, with $n \ge k$ free) and prove $S(n+1)$.
  * *Equality Template ($L(n) = R(n)$)*: Expand $L(n+1)$, split off the last term to expose $L(n)$, substitute $R(n)$ via the IH, and simplify to $R(n+1)$.
* **Well-Ordering Principle**: Every non-empty subset of $\mathbb{N}$ has a smallest element. This justifies induction over $\mathbb{N}$ (and fails for $\mathbb{Z}, \mathbb{Q}, \mathbb{R}$).
* **Structural Induction**: For any **Recursively Defined Structure (RDS)** (e.g., arithmetic terms, context-free grammars, Peano naturals $0$ and $S(N)$):
  1. Prove $P(A)$ for every **basic rule** producing $A$.
  2. For every **recursive rule** building $Z$ from $A, B, \dots$, assume $P(A), P(B), \dots$ (IH) and prove $P(Z)$.
* **Loop Invariants**: A property true before a loop and preserved by each iteration holds on termination (induction); paired with a strictly decreasing **loop variant** to prove termination.

---

## 9. Advanced Set Theory (Lecture 12)

Membership functions convert set operations into arithmetic on $\{0, 1\}$, while partitions link equivalence relations, counting, and cardinality.

* **Membership (Characteristic) Function**: $\mu_A : U \to \{0,1\}$ where $\mu_A(x) = 1$ if $x \in A$ and $0$ if $x \in A^c$.
  * $\mu_{A^c}(x) = 1 - \mu_A(x)$, $\mu_{A \cap B}(x) = \min(\mu_A(x), \mu_B(x))$, $\mu_{A \cup B}(x) = \max(\mu_A(x), \mu_B(x))$.
  * **Membership Tables**: List all $\{0,1\}$ combinations to prove set equalities without algebra.
* **Partition of $A$**: A family $\{A_i\}_{i \in I}$ such that (1) $A_i \subseteq A$ and $A_i \neq \emptyset$, (2) $\bigcup_{i \in I} A_i = A$, and (3) $i \neq j \implies A_i \cap A_j = \emptyset$.
  * Equivalence classes of any equivalence relation partition $A$.
  * **Powerset of Partitioned Set**: If $A_1, \dots, A_n$ partition $B$, then $|\mathcal{P}(B)| = \prod_{i=1}^n |\mathcal{P}(A_i)| = \prod_{i=1}^n 2^{|A_i|}$.
* **Counting Functions & Pigeonhole Principle**:
  * Total functions: $|A \to B| = |B|^{|A|}$ (so $n$-variable truth tables number $2^{(2^n)}$).
  * **Pigeonhole Principle**: If $|A| > |B|$, no injection $A \to B$ exists; if $|A| < |B|$, no surjection exists. Bijections between finite sets require $|A| = |B|$ (yielding $n!$ bijections).
  * **Infinite Cardinality**: $\mathbb{N}, \mathbb{Z}, \mathbb{N}\times\mathbb{N}$ are countably infinite ($\aleph_0$); no injection exists from $\mathbb{R}$ to $\mathbb{N}$.
* **Fuzzy Sets**: Generalises $\mu_{\tilde{A}} : U \to [0, 1]$ to represent partial degrees of membership (e.g., triangular $\text{tri}(a,b,c)$ or trapezoidal $\text{trap}(a,b,c,d)$).

---

## 10. Combinatorics (Lectures 13–14)

Combinatorics counts discrete structures using independent stages, disjoint cases, and overcount corrections.

* **Fundamental Rules**:
  * **Product Rule**: Independent stages with $a$ and $b$ options give $a \cdot b$ outcomes.
  * **Sum Rule**: Disjoint cases with $a$ and $b$ options give $a + b$ outcomes.
* **Permutations & Arrangements** (order matters):
  * **Basic**: $n!$ ways to order $n$ items ($0! = 1$). Choosing and arranging $m$ of $n$ distinct items: $P(n, m) = \frac{n!}{(n-m)!}$.
  * **With Repetition**: Multiset of $n$ items with counts $n_1, \dots, n_k$: $\frac{n!}{n_1! n_2! \cdots n_k!}$.
  * **Restricted**: Relative order (e.g., $A$ before $M$) halves total by symmetry; adjacency treats a pair as one block ($\times 2!$ internal order); circular seating around a round table is $(n-1)!$.
* **Counting Functions & Relations** ($|A| = m, |B| = n$):
  * Functions $A \to B$: $n^m$; Injections ($n \ge m$): $\frac{n!}{(n-m)!}$; Bijections ($n = m$): $n!$.
  * Relations $A \to B$: $2^{mn}$; Relations on $A$: $2^{m^2}$; Reflexive relations on $A$: $2^{m(m-1)}$.
* **Double-Counting & Handshaking Lemma**: Counting the same set two ways yields equality. In an undirected graph $G=(V,E)$, $\sum_{v \in V} \deg(v) = 2|E|$, so the number of odd-degree vertices is always even.
* **Combinations & Binomials** (order does not matter):
  * $\binom{n}{k} = \frac{n!}{k!(n-k)!} = \binom{n}{n-k}$, with $\sum_{k=0}^n \binom{n}{k} = 2^n$.
  * **Pascal's Identity**: $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$.
  * **Binomial Theorem**: $(x + y)^n = \sum_{k=0}^n \binom{n}{k} x^{n-k} y^k$.
  * **Multinomials**: Splitting $n$ items into an ordered tuple of disjoint sets of sizes $k_1, \dots, k_m$: $\binom{n}{k_1, \dots, k_m} = \frac{n!}{k_1! \cdots k_m!}$.
* **Inclusion-Exclusion Principle**:
  * Two sets: $|A \cup B| = |A| + |B| - |A \cap B|$.
  * Three sets: $|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|$.

---

## 11. Probability Spaces (Lecture 15)

A **probability space** $(\Omega, P)$ pairs a **sample space** $\Omega$ of outcomes with a **probability distribution** $P : \mathcal{P}(\Omega) \to [0, 1]$ assigning likelihoods to **events** $E \subseteq \Omega$.

* **Axioms**: (1) $P(\Omega) = 1$; (2) **Countable Additivity**: for mutually exclusive events ($E_i \cap E_j = \emptyset$), $P\left(\bigcup_i E_i\right) = \sum_i P(E_i)$.
* **Uniform Distribution** (finite $\Omega$): $P(S) = \frac{|S|}{|\Omega|}$, reducing probability to counting.
* **Core Properties**:
  * $P(\emptyset) = 0$, $P(S^c) = 1 - P(S)$, and $S \subseteq T \implies P(S) \le P(T)$.
  * $P(S \cup T) = P(S) + P(T) - P(S \cap T) \le P(S) + P(T)$.
  * $P(S \cap T) \le \min(P(S), P(T))$.
* **Law of Total Probability**: For any partition $\{T_i\}$ of $\Omega$, $P(S) = \sum_i P(S \cap T_i)$.
* **Joint Probability Tables**: Cross-tabulate two partitions $\{A_j\}$ and $\{B_i\}$ with cell entries $P(A_j \cap B_i)$; row/column sums give marginal probabilities $P(B_i)$ and $P(A_j)$, and all inner entries sum to $1$.

---

## 12. Conditional Probability & Bayes' Theorem (Lecture 16)

Conditional probability updates probabilities when partial evidence $B$ (with $P(B) > 0$) is observed, effectively restricting the sample space to $B$.

* **Definition**: $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$. Conditioning on $B$ defines a valid probability space $(\Omega, P_B)$, so identities hold in the first argument ($P(S^c \mid B) = 1 - P(S \mid B)$), but **not** the second.
* **Law of Total Probability (Conditional Form)**: For a partition $\{B_i\}$ of $\Omega$, $P(A) = \sum_i P(A \mid B_i) P(B_i)$.
* **Bayes' Theorem**: Reverses conditioning to update a **prior** $P(A)$ to a **posterior** $P(A \mid B)$:
  $$P(A \mid B) = \frac{P(B \mid A) P(A)}{P(B)} = \frac{P(B \mid A) P(A)}{P(B \mid A) P(A) + P(B \mid A^c) P(A^c)}$$
* **Interpretations**: **Frequentist** (limiting relative frequency $\lim_{n\to\infty} e(n)/n$) vs **Bayesian** (degree of belief updated via Bayes' theorem).
* **Independence**: Events $A, B$ are independent iff $P(A \cap B) = P(A)P(B)$ (equivalently $P(A \mid B) = P(A)$ when $P(B) > 0$). Never assume independence without verifying or being told.

---

## 13. Random Variables (Lecture 17)

A **random variable** is a function $X : \Omega \to S$ mapping outcomes of a single underlying probability space $(\Omega, P)$ to values in $S$, inducing a distribution via preimages: $P(X \in E) = P(X^*(E)) = P(\{\omega \in \Omega \mid X(\omega) \in E\})$.

* **Probability Mass Function (PMF)** (discrete $S$): $p_X(x) = P(X = x)$.
* **Cumulative Distribution Function (CDF)** ($S \subseteq \mathbb{R}$): $c_X(x) = P(X \le x)$.
* **Joint & Conditional Distributions**: For $A: \Omega \to \mathcal{A}$ and $B: \Omega \to \mathcal{B}$ on the **same** $\Omega$:
  * $P(A \in E \land B \in F) = P(\{\omega \in \Omega \mid A(\omega) \in E \land B(\omega) \in F\})$.
  * $P(A \in E \mid B \in F) = \frac{P(A \in E \land B \in F)}{P(B \in F)}$.
  * Real-valued r.v.s combine pointwise: $(A + B)(\omega) = A(\omega) + B(\omega)$, $(cX)(\omega) = c \cdot X(\omega)$.

---

## 14. Expectation & Variance (Lecture 18)

Real-valued random variables split into two main disjoint classes—discrete and continuous—with parallel summation and integration formulas.

* **CDF Properties**: $c_X(x)$ is non-decreasing, right-continuous, $\lim_{x\to-\infty} c_X(x) = 0$, $\lim_{x\to\infty} c_X(x) = 1$, and $P(x < X \le y) = c_X(y) - c_X(x)$.

| Feature | Discrete Random Variable | Continuous Random Variable |
| --- | --- | --- |
| Requirement | Image $S$ is countable; $c_X$ piecewise constant with jumps | $c_X$ is continuous |
| Point Probability $P(X = x)$ | $p_X(x)$ (PMF) | $0$ |
| CDF $c_X(x) = P(X \le x)$ | $\sum_{s \in S, s \le x} p_X(s)$ | $\int_{-\infty}^x f_X(s)\,ds$ (PDF $f_X(s) \ge 0$) |
| Event Probability $P(X \in E)$ | $\sum_{s \in E} p_X(s)$ | $\int_E f_X(s)\,ds$ |
| Expected Value $E[X]$ | $\sum_{s \in S} s \cdot p_X(s)$ | $\int_S s \cdot f_X(s)\,ds$ |

* **Linearity of Expectation**: For any real-valued r.v.s $X_i$ and constants $c_i \in \mathbb{R}$ (even if **not independent**):
  $$E\left[\sum_i c_i X_i\right] = \sum_i c_i E[X_i]$$
* **Variance & Standard Deviation**: $\text{Var}[X] = E[(X - E[X])^2] = E[X^2] - E[X]^2$, and standard deviation $\sigma = \sqrt{\text{Var}[X]}$.
  * **Scaling & Shifting**: $\text{Var}[aX + b] = a^2 \text{Var}[X]$ (variance is **not** linear).

---

## 15. Discrete Distributions (Lecture 19)

Four standard discrete distributions model binary trials, repeated successes, rare-event limits, and waiting times until first success.

| Distribution | Models | PMF $p_X(k)$ | $E[X]$ | $\text{Var}[X]$ |
| --- | --- | --- | --- | --- |
| **Bernoulli($p$)** | Single trial ($0 < p < 1$) | $p$ if $k=1$, $1-p$ if $k=0$ | $p$ | $p(1-p)$ |
| **Binomial($n, p$)** | Successes in $n$ independent trials ($0 \le k \le n$) | $\binom{n}{k} p^k (1-p)^{n-k}$ | $np$ | $np(1-p)$ |
| **Poisson($\lambda$)** | Limit of Binomial as $n \to \infty$ ($k \in \mathbb{N}$) | $e^{-\lambda} \frac{\lambda^k}{k!}$ | $\lambda$ | $\lambda$ |
| **Geometric($p$)** | Trials until 1st success ($k \in \mathbb{N}^+$) | $(1-p)^{k-1} p$ | $\frac{1}{p}$ | $\frac{1-p}{p^2}$ |

* **Geometric CDF & Memorylessness**: For $s \in \mathbb{Z}$, $c_X(s) = 1 - (1-p)^s$ ($s \ge 0$), $0$ ($s < 0$). Satisfies **memorylessness**: $P(X > x + y \mid X > y) = P(X > x)$ (refutes the Gambler's Fallacy).

---

## 16. Continuous Distributions & Central Limit Theorem (Lecture 20)

Continuous distributions replace point masses with probability density functions integrated over intervals (note: the Normal distribution and CLT material is marked non-examinable in Lecture 20).

| Distribution | PDF $f_X(s)$ | CDF $c_X(x)$ | $E[X]$ | $\text{Var}[X]$ |
| --- | --- | --- | --- | --- |
| **Uniform($a, b$)** | $\frac{1}{b-a}$ for $a < s < b$ ($0$ otherwise) | $0$ ($x \le a$), $\frac{x-a}{b-a}$ ($a < x < b$), $1$ ($x \ge b$) | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ |
| **Exponential($\lambda$)** | $\lambda e^{-\lambda s}$ for $s \ge 0$ ($0$ for $s < 0$) | $1 - e^{-\lambda x}$ ($x \ge 0$), $0$ ($x < 0$) | $\frac{1}{\lambda}$ | $\frac{1}{\lambda^2}$ |
| **Standard Normal** | $\frac{1}{\sqrt{2\pi}} e^{-s^2/2}$ | $\Phi(z) = \int_{-\infty}^z f_X(s)\,ds$ | $0$ | $1$ |
| **Normal($\mu, \sigma$)** | $\frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(s-\mu)^2}{2\sigma^2}}$ | $\Phi\left(\frac{x-\mu}{\sigma}\right)$ | $\mu$ | $\sigma^2$ |

* **Exponential Memorylessness**: The unique continuous memoryless distribution: $P(X > x + y \mid X > y) = P(X > x)$ for all $x, y \ge 0$.
* **Standardisation ($z$-scores)**: If $Y \sim \text{Normal}(\mu, \sigma)$, then $X = \frac{Y - \mu}{\sigma}$ is standard Normal, so $P(Y \le y) = \Phi(z)$ where $z = \frac{y-\mu}{\sigma}$. By symmetry, $\Phi(-z) = 1 - \Phi(z)$.
* **68–95–99.7 Rule**: For any Normal distribution, $P(\mu - k\sigma \le Y \le \mu + k\sigma) = 2\Phi(k) - 1$, giving approximately **68%** ($k=1$), **95%** ($k=2$), and **99.7%** ($k=3$).
* **Central Limit Theorem (CLT)**: For i.i.d. random variables $X_1, \dots, X_n$ with finite mean $\mu$ and finite non-zero variance $\sigma^2$, as $n \to \infty$ the standardised sample mean $\frac{\bar{X} - \mu}{\sigma / \sqrt{n}}$ converges in distribution to a standard Normal random variable (regardless of the underlying distribution of $X_i$).
