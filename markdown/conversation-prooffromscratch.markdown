# Chat Conversation

<div align="right"><strong>NONCONFIDENTIAL // EXTERNAL</strong></div>

**Exported:** 12/14/2026, 5:38:27 PM

**Total Messages:** 12

**Model:** Anthropic/Claude Sonnet 5.5 (Thinking)

---

## Message 1

**From:** User
**Time:** 12/14/2026, 2:53:47 PM

Please read the attached markdown file.  To begin, I would like to prove that $S_n$ preserves Lebesgue measure on $[-1,1]$.

---

## Message 2

**From:** Assistant
**Time:** 12/14/2026, 2:53:47 PM

# Claim

For $n\ge 1$, $S_n:[-1,1]\to[-1,1]$ satisfies $\mu(S_n^{-1}(B))=\mu(B)$ for every Borel $B\subseteq[-1,1]$.

The proof below uses only the definition $S_n(x)=\mu(A_n(x))-1$. It does not use [[S-algebraic]] or [[S-circlemap]].

## Proof

**Setup.** Let $X\sim\mu/2$ (uniform on $[-1,1]$), and let $Y=T_n(X)$ with CDF $G(t)=P(Y\le t)$. Then

$$
\mu(A_n(x))=\mu\{u: T_n(u)\le T_n(x)\}=2\,G(T_n(x)),
$$

so

$$
S_n(x)=2G(T_n(x))-1 .
$$

**Step 1: $G$ is continuous.** $T_n$ is a nonconstant polynomial, so each level set $\{T_n=t\}$ is finite and $P(Y=t)=0$ for every $t$. Hence $G$ has no jumps.

**Step 2: $G(Y)\sim U[0,1]$ (probability integral transform).** Fix $p\in(0,1)$ and let $t_p=\sup\{t: G(t)\le p\}$. By continuity and monotonicity, $G(t_p)=p$, and $G(y)\le p \iff y\le t_p$. Therefore

$$
P(G(Y)\le p)=P(Y\le t_p)=G(t_p)=p .
$$

**Step 3: Conclude.** $S_n(X)=2G(Y)-1\sim U[-1,1]$. That is, for Borel $B$,

$$
\tfrac12\mu(S_n^{-1}(B))=P(S_n(X)\in B)=\tfrac12\mu(B).
$$

Multiplying by 2 gives $\mu(S_n^{-1}(B))=\mu(B)$. $\blacksquare$

## Cross-check via the Frobenius–Perron operator

Preservation of $\mu$ is equivalent to ${\cal P}_n 1=1$ a.e. This confirms the result using your ${\cal P}_n$.

1. $Y=T_n(X)$ has density $g(t)=\tfrac12\sum_{z:\,T_n(z)=t}1/|T_n'(z)|$ on $(-1,1)$. This is the standard change-of-variables formula. It uses the fact that for $t\in(-1,1)$ there are exactly $n$ simple roots of $T_n(z)=t$ in $(-1,1)$.
2. $g>0$ on $(-1,1)$, so $G$ is strictly increasing on $[-1,1]$. Hence $S_n(z)=s$ iff $T_n(z)=t^*$, where $G(t^*)=(s+1)/2$. The $n$ preimages $S_n^{-1}(s)$ are therefore exactly the $n$ roots of $T_n=t^*$. This matches your claim that the pre-image has $n$ elements, one per $I_k$.
3. Differentiating, $S_n'(z)=2g(T_n(z))\,T_n'(z)$, so at a preimage $z$ we have $|S_n'(z)|=2g(t^*)|T_n'(z)|$. Then

$$
{\cal P}_n1(s)=\sum_{z\in S_n^{-1}(s)}\frac{1}{2g(t^*)|T_n'(z)|}=\frac{1}{g(t^*)}\cdot\frac12\sum_{T_n(z)=t^*}\frac{1}{|T_n'(z)|}=1 .
$$

## Assumptions and remarks

- $\mu$ is unnormalized Lebesgue measure with total mass 2, so $\mu(A_n(x))\in[0,2]$ and $S_n$ maps into $[-1,1]$. The argument is the same for the normalized measure.
- Established: the probability integral transform and the change-of-variables density formula. The identification $S_n=2G\circ T_n-1$ follows directly from your definition.
- Consequence: $S_n$ is a monotone reparametrization of $T_n$ through the CDF of $T_n(X)$. $T_n$ itself preserves the arcsine law, not $\mu$, and $S_n$ is the transformation that moves the invariant measure from arcsine to uniform.
- Since $S_n$ is piecewise monotone with $n$ full branches, you can also use this to check your explicit formulas for $z_k(x)$ and $S_n'(z_k(x))$ by verifying $\sum_k 1/|S_n'(z_k(x))|=1$ numerically. I have not verified those formulas here.

What would you like to prove next (e.g., ergodicity, mixing, or the relation to $T_n$)?

---

## Message 3

**From:** User
**Time:** 12/14/2026, 4:12:43 PM

Let's establish that $S_n$ is continuous everywhere and expanding. Then let's establish that $S_n$ is exact.

---

## Message 4

**From:** Assistant
**Time:** 12/14/2026, 4:12:43 PM

# Result

For $n\ge 2$:

1. $S_n$ is continuous on all of $[-1,1]$, and each $S_n|_{\overline{I_k}}$ is a homeomorphism onto $[-1,1]$ (full branches).
2. $S_n$ is expanding: $|S_n'|\ge\lambda_n>1$ on each open $I_k$. The derivative is unbounded at $x=\pm1$ for $n\ge3$, so the Rényi condition fails.
3. $S_n$ is exact with respect to $\mu$. The proof goes through a Lasota–Yorke inequality on BV, not the Rényi/Lasota–Mackey Thm 6.5.1 route.

For $n=1$, $S_1=\mathrm{id}$, which is neither expanding nor exact. For $n=2$, $S_2(x)=2|x|-1$ is the tent map.

## 0. Error in [[S-algebraic]]

Expanding $R\sin(\psi_k-\theta)=R\sin\psi_k\cos\theta-R\cos\psi_k\sin\theta$ from [[S-circlemap]] and [[psik]] gives

$$
c_k=\xi(-1)^k\Big(\cos\tfrac{\pi\ell_k}{n}+\sin\tfrac{\pi\ell_k}{n}\cot\tfrac{\xi\pi}{2n}\Big),\qquad
s_k=\xi(-1)^k\Big(\sin\tfrac{\pi\ell_k}{n}-\cos\tfrac{\pi\ell_k}{n}\cot\tfrac{\xi\pi}{2n}\Big).
$$

Your $c_k$ matches. Your $s_k$ has $+\cos(\cdot)/\tan(\cdot)$, which should be $-$. 

Direct check for $n=3$, $k=0$: with $x=\cos\theta$, $\theta\in[0,\pi/3)$,

$$
\mu(A_3(x))=\int_\theta^{2\pi/3-\theta}\!\!\sin\phi\,d\phi+\int_{2\pi/3+\theta}^{\pi}\!\!\sin\phi\,d\phi=1+\cos\theta-\sqrt3\sin\theta.
$$

So $S_3(x)=x-\sqrt3\sqrt{1-x^2}$. This matches [[S-circlemap]] and the corrected $s_0=-\sqrt3$. The uncorrected formula gives $S_3(0.99)\approx1.23>1$. Also, $n=2$ in [[S-circlemap]] gives $2x-1$ on $I_0$, as it should.

I use [[S-circlemap]] below. I verified it only for $n=2$ and $n=3$, $k=0$, plus continuity at the $\omega_k$. The general case is taken from your file.

## 1. Continuity and full branches

This part uses only $S_n=2G\circ T_n-1$ from the previous step.

- **Continuity.** $G$ is continuous (no atoms) and $T_n$ is a polynomial, so $S_n$ is continuous on $[-1,1]$, including $x=\pm1$ and every $\omega_k$.
- **Branch structure.** $G$ is strictly increasing on $[-1,1]$ because $g>0$ on $(-1,1)$. On $\overline{I_k}=[\omega_{k+1},\omega_k]$, $T_n(\cos\theta)=\cos n\theta$ is strictly monotone, increasing in $x$ iff $k$ is even, with $T_n(\omega_k)=(-1)^k$. Hence $S_n|_{\overline{I_k}}$ is a homeomorphism onto $[-1,1]$, increasing iff $k$ is even, and $S_n(\omega_k)=(-1)^k$.
- **Breakpoints.** At interior $\omega_k$ the two adjacent branches fold onto the same endpoint $(-1)^k$. So there is a kink, as in the tent map, not a jump.

Consistency check from [[S-circlemap]] at $\theta=\pi k/n$ (odd $n$): the $I_k$ side gives $(-1)^k\cdot 1$. The $I_{k-1}$ side gives $(-1)^{k-1}\cdot(-1)=(-1)^k$. The even-$n$ case works the same way.

## 2. Expansion

Differentiating [[S-circlemap]] with $d\theta/dx=-1/\sin\theta$ reproduces your $S_n'$:

$$
|S_n'(x)|=\frac{\xi}{\sin(\pi\xi/2n)}\cdot\frac{|\cos(\psi_k-\theta)|}{\sin\theta},\qquad x\in I_k .
$$

**Range of $\psi_k-\theta$ on $I_k$:**

- Odd $n$ ($\xi=1$, $\ell_k=k$): $\psi_k=\pi(k+\tfrac12)/n$ is the midpoint of the $\theta$-interval, so $|\psi_k-\theta|\le\pi/2n$.
- Even $n$ ($\xi=2$): $\psi_k$ is the right endpoint for even $k$ and the left endpoint for odd $k$, so $|\psi_k-\theta|\le\pi/n$.

Using $\sin\theta\le1$:

$$
|S_n'|\ \ge\ \lambda_n:=\begin{cases}\cot\frac{\pi}{2n}, & n\ \text{odd}\ (\ge3),\\[2pt] 2\cot\frac{\pi}{n}, & n\ \text{even}\ (\ge4),\\[2pt] 2, & n=2\ (\text{exact}).\end{cases}
$$

Each $\lambda_n>1$: $\cot\frac{\pi}{2n}>1\iff n>2$, and $2\cot\frac{\pi}{n}\ge2$ for $n\ge4$. So $g:=1/|S_n'|\le\lambda_n^{-1}<1$.

**Consistency with invariance.** $\sum_k g(z_k(x))=1$ with $n$ terms each $\le\lambda_n^{-1}$ requires $n\ge\lambda_n$. For odd $n$, $n\tan\frac{\pi}{2n}\ge\pi/2>1$.

**Singularity at $\pm1$.** For $n\ge3$, $\cos\psi_0\ne0$, so $|S_n'|\to\infty$ as $\sin\theta\to0$. Also

$$
S_n''=\pm R\cos\psi_k/\sin^3\theta,\qquad \frac{|S_n''|}{S_n'^2}=\frac{|\cos\psi_k|}{R\sin\theta\cos^2(\psi_k-\theta)}\to\infty .
$$

This is a $(1-x)^{-1/2}$ blow-up. The Rényi condition $\sup|S''|/S'^2<\infty$ therefore fails, and bounded-distortion arguments are unavailable. The fixed point $x=1$ is repelling with infinite derivative. On the other hand, $g=\sin\theta/(R|\cos(\psi_k-\theta)|)$ is $C^1$ in $\theta$ on each closed $I_k$. So $g$ has bounded variation on each $I_k$, which is all the argument below needs.

## 3. Exactness

Let $\mathcal P=\mathcal P_n$. I use $\mathcal P1=1$ (from the previous step). Since $\mathcal P1=1$ and $g>0$, the weights $p_k(x)=g(z_k(x))$ form a probability vector for every $x$.

**Step A: Lasota–Yorke inequality on BV.** The iterate $S^m$ has $n^m$ full monotone branches with minimal length $\ell_m>0$, and weight $g_m=\prod_{j<m}g\circ S^j$. Each factor has bounded variation per branch. Since $\sup g_m\le\lambda_n^{-m}$, the standard argument gives

$$
\mathrm{Var}(\mathcal P^m f)\le 2\lambda_n^{-m}\mathrm{Var}(f)+C_m\|f\|_{L^1}.
$$

Choose $m$ with $2\lambda_n^{-m}<1$. $\mathcal P$ is an $L^1$-contraction, and the BV unit ball is $L^1$-compact (Helly). By Ionescu-Tulcea–Marinescu/Hennion, $\mathcal P$ is quasi-compact on BV and power-bounded. Its peripheral spectrum is a finite set of eigenvalues, with no Jordan blocks.

**Step B: Topological covering.** For any interval $J$ there is $m$ with $S^m(J)=[-1,1]$.

1. While $J$ contains no interior breakpoint, $S$ is monotone on it and $|S(J)|\ge\lambda_n|J|$. So after at most $\log(2/|J|)/\log\lambda_n$ steps, $J\ni\omega_k$ for some interior $\omega_k$.
2. Then $S(J)$ is an interval with an endpoint at $\pm1$ (the kink maps both sides to the same side of $(-1)^k$).
3. A one-sided neighbourhood of $\pm1$ is stretched by $\ge\lambda_n$ each step until it contains a whole $I_0$ or $I_{n-1}$ (these touch $\pm1$). The next image is $[-1,1]$.

**Step C: Fixed points.** Let $f\in BV$ with $\mathcal Pf=f$. Then $\mathcal Pf^\pm=f^\pm$, because $\mathcal Pf^+\ge(\mathcal Pf)^+=f^+$ with equal integrals.

- If $f\ge0$, $f\ne0$, then $f\ge c>0$ on some interval $J\subset(-1,1)$. So $f=\mathcal P^m f\ge c\,\mathcal P^m1_J$, which is $>0$ on $(-1,1)$ by Step B.
- Hence a nonzero fixed $f^+$ and a nonzero fixed $f^-$ cannot coexist, since they would have disjoint supports.
- Applying this to $f_1-tf_2$ with $\int(f_1-tf_2)=0$ shows the fixed space is $\mathrm{span}\{1\}$.

**Step D: No other peripheral eigenvalue.** Suppose $\mathcal Ph=e^{i\alpha}h$ with $h\in BV$.

1. $\mathcal P|h|=|h|$, so by Step C $|h|\equiv c$.
2. Equality in $|\sum_kp_kh(z_k)|=c$ with positive weights forces $h(z_k(x))$ to be the same for all $k$. Since $\sum p_k=1$, this common value is $e^{i\alpha}h(x)$. Thus $h=e^{i\alpha}h\circ S$ a.e.
3. Each $S|_{I_k}$ is a monotone homeomorphism onto $(-1,1)$, so $\mathrm{Var}(h;I_k)=\mathrm{Var}(h;(-1,1))$ (essential variation).
4. Superadditivity gives $\mathrm{Var}(h)\ge n\,\mathrm{Var}(h)$. For $n\ge2$ this forces $\mathrm{Var}(h)=0$, so $h$ is constant and $\alpha=0$.

**Step E: Conclusion.** The spectrum of $\mathcal P$ on BV is $\{1\}$ (simple) plus a part of radius $<1$. Hence $\mathcal P^mf\to\int f$ in BV, and thus in $L^1$, for $f\in BV$. BV is dense in $L^1$ and $\mathcal P$ is an $L^1$ contraction, so $\|\mathcal P^mf-\int f\|_{L^1}\to0$ for all $f\in L^1$. This is equivalent to exactness for the normalized invariant measure (Lasota–Mackey Thm 4.4.1). $\blacksquare$

Exactness implies mixing and ergodicity, and gives $L^1$ convergence of $\mathcal P^mf$ to the constant. Step A also yields exponential decay of correlations for BV observables.

## Assumptions and items to verify

- **Taken from your file:** [[S-circlemap]] and [[psik]] for general $n,k$. The bounds in §2 depend on them. The corrected $s_k$ is my derivation.
- **Step A constants:** I stated the Lasota–Yorke form but did not compute $C_m$. The structure (finitely many branches, $g$ BV per branch, $\sup g_m\to0$) is what the standard proof needs.
- **Representatives:** Steps C–D treat BV functions via their a.e. representatives and essential variation.
- **References to check (numbering from memory):**
  - Lasota–Yorke (1973), *Trans. AMS* 186, on piecewise monotone maps.
  - Rychlik (1983), *Studia Math.* 76, on BV and invariant measures.
  - Lasota–Mackey, *Chaos, Fractals, and Noise* (1994): Thm 4.4.1 on the exactness criterion, Thm 6.5.1 on the Rényi-condition route.
  - Baladi, *Positive Transfer Operators and Decay of Correlations* (2000), Ch. 3, for the spectral-gap argument.
- **Inference vs. established:** Steps A and E are standard theory applied to this map. The variation trick in Step D and the covering argument in Step B are my own adaptations, so check them.

Next, do you want mixing rates and the spectral gap (explicit $\lambda_n$-dependence), or the relation to $T_n$ (e.g., a semiconjugacy $S_n\circ(2G\circ\cdot-1)$ structure)?

---

## Message 5

**From:** User
**Time:** 12/14/2026, 4:48:53 PM

I have checked your conclusion in "0. Error in [[S-algebraic]]".  You are correct about my sign error in $s_k$.

---

## Message 6

**From:** Assistant
**Time:** 12/14/2026, 4:48:53 PM

Noted. The same sign error appears in the even-$n$ expression and in the combined $\xi,\ell_k$ expression of your file. The corrected general form, derived from [[S-circlemap]] and [[psik]], is

$$
\begin{aligned}
c_k &= \xi(-1)^k\Big(\cos\tfrac{\pi\ell_k}{n}+\sin\tfrac{\pi\ell_k}{n}\,\cot\tfrac{\xi\pi}{2n}\Big),\\
s_k &= \xi(-1)^k\Big(\sin\tfrac{\pi\ell_k}{n}-\cos\tfrac{\pi\ell_k}{n}\,\cot\tfrac{\xi\pi}{2n}\Big),
\end{aligned}
$$

with $S_n(x)=c_kx+s_k\sqrt{1-x^2}-(1-(n \bmod 2))$ on $I_k$. For $n=3$, $k=0$ this gives $s_0=-\sqrt3$, as in the direct integral. The constant term equals $1-\xi$ in [[S-circlemap]] (0 for odd $n$, $-1$ for even $n$), so it is consistent across the two forms.

**What is unaffected.** [[S-circlemap]], [[psik]], $z_k(x)$, and $S_n'(z_k(x))$ are unaffected. The arguments for invariance, continuity, expansion, and exactness used only those and $S_n=2G\circ T_n-1$, never the $c_k,s_k$ form.

**Verification gap.** I checked [[S-circlemap]] directly only for $n=2$ and for $n=3$, $k=0$. Since your $s_k$ was wrong, a numerical check of the corrected formula against the definition $\mu(A_n(x))-1$ for several $n$ (odd and even) and all $k$ would be worthwhile before building further on it. The check is short in R:

```r
# Numerical check of S-circlemap vs. the definition S_n(x) = mu({u: T_n(u) <= T_n(x)}) - 1
Tn <- function(n, x) cos(n * acos(x))

S_def <- function(n, x, N = 2e6) {
  # mu(A_n(x)) via fine-grid Lebesgue measure on [-1,1]; total mass 2
  u <- seq(-1, 1, length.out = N)
  2 * mean(Tn(n, u) <= Tn(n, x)) - 1
}

S_circ <- function(n, x) {
  xi    <- 2 - (n %% 2)
  th    <- acos(x)
  k     <- pmin(floor(th * n / pi), n - 1)      # x = 1 goes into I_0
  ell   <- xi * floor(k / xi)
  psi   <- (pi / n) * (xi / 2 + ell)
  (-1)^k * xi / sin(pi * xi / (2 * n)) * sin(psi - th) + 1 - xi
}

set.seed(1)
x <- runif(20, -1, 1)
for (n in 2:7) {
  err <- max(abs(sapply(x, function(xx) S_def(n, xx)) - S_circ(n, x)))
  cat("n =", n, " max abs error =", signif(err, 3), "\n")
}
```

Grid error should be on the order of $10^{-6}$. Anything larger flags a problem in [[S-circlemap]] or [[psik]] for that $n$.

**Next step.** The options are:

1. Mixing rate and spectral gap, with explicit dependence on $n$ through $\lambda_n$. The Lasota–Yorke constants $C_m$ I skipped would be computed here.
2. Relation to $T_n$, i.e. $S_n=2G\circ T_n-1$ as a conjugacy-type structure between the arcsine-invariant Chebyshev dynamics and the uniform-invariant $S_n$.
3. A proof of [[S-circlemap]] for general $n$ and $k$ from the definition, which would close the verification gap above.

Which one do you want?

---

## Message 7

**From:** User
**Time:** 12/14/2026, 5:11:00 PM

I have confirmed that grid error is of the predicted magnitude.  Regarding next steps, let's start with #3, the proof of [[S-circlemap]].

---

## Message 8

**From:** Assistant
**Time:** 12/14/2026, 5:11:00 PM

# Proof of [[S-circlemap]]

**Claim.** For $x=\cos\theta\in I_k$ (so $\pi k/n\le\theta<\pi(k+1)/n$), $S_n(x)=\mu(A_n(x))-1$ equals

$$
(-1)^k\frac{\xi}{\sin(\pi\xi/2n)}\sin(\psi_k-\theta)+1-\xi,\qquad \psi_k=\frac{\pi}{n}\Big(\frac{\xi}{2}+\ell_k\Big).
$$

The proof uses only the definition of $S_n$, $T_n(\cos\phi)=\cos n\phi$, and elementary trigonometric sums.

## Step 1: Reduce $\mu(A_n(x))$ to an integral in angle

Substitute $u=\cos\phi$, $\phi\in[0,\pi]$. Then $\mu(\{u\in[a,b]\})=\int\sin\phi\,d\phi$ over the corresponding $\phi$-set, so

$$
\mu(A_n(x))=\int_E\sin\phi\,d\phi,\qquad E=\{\phi\in[0,\pi]:\cos n\phi\le\cos n\theta\}.
$$

Let $\alpha\in[0,\pi]$ with $\cos\alpha=\cos n\theta$. On $I_k$, $n\theta\in[\pi k,\pi(k+1))$, so

$$
\alpha=\begin{cases}n\theta-\pi k, & k\text{ even},\\ \pi(k+1)-n\theta, & k\text{ odd}.\end{cases}
$$

Then $\cos n\phi\le\cos\alpha$ iff $n\phi$ lies within $2\pi\mathbb Z+[\alpha,\,2\pi-\alpha]$. Intersecting with $n\phi\in[0,n\pi]$,

$$
E=\bigcup_j\Big[\tfrac{2\pi j+\alpha}{n},\ \tfrac{2\pi(j+1)-\alpha}{n}\Big]\cap[0,\pi].
$$

These intervals are disjoint because $\alpha\ge0$. Put $\delta=(\pi-\alpha)/n$ and $\beta=\pi/n$.

For a full interval, using $\cos A-\cos B=2\sin\frac{A+B}2\sin\frac{B-A}2$ with $A+B=2\pi(2j+1)/n$ and $(B-A)/2=\delta$,

$$
\int\sin\phi\,d\phi=2\sin\delta\,\sin\big((2j+1)\beta\big).
$$

I use the identity $\sum_{j=0}^{m-1}\sin((2j+1)\beta)=\sin^2(m\beta)/\sin\beta$.

## Step 2: Even $n$ ($\xi=2$)

Let $m=n/2$. There are exactly $m$ full intervals, $j=0,\dots,m-1$, and the last one ends at $\pi-\alpha/n\le\pi$. Since $m\beta=\pi/2$,

$$
\mu(A_n(x))=2\sin\delta\cdot\frac{1}{\sin(\pi/n)}.
$$

So $S_n(x)=\dfrac{2\sin\delta}{\sin(\pi/n)}-1$. This matches the claim's constant $1-\xi=-1$ and norm $\xi/\sin(\pi\xi/2n)=2/\sin(\pi/n)$, provided $(-1)^k\sin(\psi_k-\theta)=\sin\delta$. Here $\ell_k=2\lfloor k/2\rfloor$ and $\psi_k=\frac\pi n(1+\ell_k)$.

- **$k$ even** ($\ell_k=k$, $\alpha=n\theta-\pi k$): $\delta=\frac{\pi}{n}+\frac{\pi k}{n}-\theta=\psi_k-\theta$.
- **$k$ odd** ($\ell_k=k-1$, $\alpha=\pi(k+1)-n\theta$): $\delta=\theta-\frac{\pi k}{n}=-(\psi_k-\theta)$, since $\psi_k=\pi k/n$. Hence $\sin\delta=(-1)^k\sin(\psi_k-\theta)$.

## Step 3: Odd $n$ ($\xi=1$)

Let $m=(n-1)/2$, $c=\pi/2n$, and $\ell_k=k$. There are $m$ full intervals, $j=0,\dots,m-1$. The next interval would start at $(2\pi m+\alpha)/n$ and is truncated at $\phi=\pi$.

- **Full part.** Here $m\beta=\pi/2-c$, so $\sin^2(m\beta)=\cos^2c$ and $\sin\beta=2\sin c\cos c$. Hence
$$
\sum_{j<m}\sin((2j+1)\beta)=\tfrac12\cot c,
$$
and the full part is $2\sin\delta\cdot\tfrac12\cot c=\sin\delta\cot c$.
- **Truncated part.** Since $(2\pi m+\alpha)/n=\pi-\delta$,
$$
\int_{\pi-\delta}^{\pi}\sin\phi\,d\phi=1-\cos\delta .
$$

Adding the two parts,

$$
\mu(A_n(x))=1-\cos\delta+\sin\delta\cot c=1+\frac{\sin(\delta-c)}{\sin c}.
$$

So $S_n(x)=\sin(\delta-c)/\sin c$. This matches the claim with $\xi=1$ (norm $1/\sin(\pi/2n)$, constant $0$), provided $(-1)^k\sin(\psi_k-\theta)=\sin(\delta-c)$, where $\psi_k=\pi k/n+c$.

- **$k$ even:** $\delta-c=\frac{\pi}{n}-\theta+\frac{\pi k}{n}-c=\frac{\pi k}{n}+c-\theta=\psi_k-\theta$.
- **$k$ odd:** $\delta=\theta-\frac{\pi k}{n}$, so $\delta-c=\theta-\psi_k$. Hence $\sin(\delta-c)=-\sin(\psi_k-\theta)=(-1)^k\sin(\psi_k-\theta)$.

This proves the claim for all $n\ge2$ and all $k$. $\blacksquare$

## Consequences

- **Corrected $c_k,s_k$.** Expanding $\sin(\psi_k-\theta)$ in $\cos\theta=x$ and $\sin\theta=\sqrt{1-x^2}$ gives the corrected $s_k$ with the minus sign, as in my earlier message. This also covers the uniform $(\xi,\ell_k)$ form. The sign error was in the file, not in [[S-circlemap]].
- **Intermediate form.** The proof gives a convenient closed form in terms of $\delta=(\pi-\alpha)/n$, where $\alpha=\operatorname{dist}(n\theta,2\pi\mathbb Z)$:
$$
S_n=\frac{2\sin\delta}{\sin(\pi/n)}-1\ (n\text{ even}),\qquad S_n=\frac{\sin(\delta-\pi/2n)}{\sin(\pi/2n)}\ (n\text{ odd}).
$$
- **Prior steps.** The expansion bounds in the earlier exactness argument used [[S-circlemap]] and [[psik]] as given. They are now established rather than taken from the file. The check of $|\psi_k-\theta|$ ranges and $\lambda_n$ still stands as stated.

## Assumptions

- I treat $\mu$ as unnormalized Lebesgue measure on $[-1,1]$ (total mass 2), as before.
- Ties ($\cos n\phi=\cos n\theta$) occur on a finite set and do not affect $\mu$.
- The trigonometric sum identity $\sum_{j=0}^{m-1}\sin((2j+1)\beta)=\sin^2(m\beta)/\sin\beta$ is standard (it follows from telescoping $2\sin\beta\sin((2j+1)\beta)=\cos(2j\beta)-\cos((2j+2)\beta)$).
- The $k$-parity cases were checked algebraically here. Your numerical check supports them for the $n$ you tested.

Which should come next: mixing rates and the spectral gap (with the Lasota–Yorke constants), or the relation to $T_n$?

---

## Message 9

**From:** User
**Time:** 12/14/2026, 5:13:45 PM

Before we do that, I'd like to explore the behavior of $S_n'(x)$. From numerical experiments, it appears that this function is continuous and weakly convex.  It has kinks at the points in $\Omega_n$, so $S''_n$ cannot be continuous.

---

## Message 10

**From:** Assistant
**Time:** 12/14/2026, 5:13:45 PM

# Result

Your numerical observation is correct for $|S_n'|$, not for the signed $S_n'$.

1. **Signed $S_n'$ is discontinuous at every interior $\omega_j$.** It flips sign there, because $S_n$ is monotone with alternating direction on the $I_k$ and $|S_n'|\ge\lambda_n>0$.
2. **$|S_n'|$ is continuous on $(-1,1)$, even in $x$, and convex.** It is strictly convex except on branches where it is constant.
3. **Where $|S_n'|$ has kinks:**
   - **Odd $n$:** at every interior $\omega_j$, $j=1,\dots,n-1$, except the two adjacent to the middle branch, where it is constant (see §3).
   - **Even $n$:** only at even $j$, i.e. $x=\omega_j$ with $T_n(\omega_j)=+1$. At odd $j$ ($T_n=-1$), $|S_n'|$ is real-analytic across $\omega_j$.
4. **Jump in $\frac{d}{dx}|S_n'|$ at a kink:** $\dfrac{2\xi}{1-\omega_j^2}$.
5. **Blow-up at $\pm1$** for $n\ge3$.
6. **Sharp expansion constant:** $\inf|S_n'|=R_n\cdot\{1,\ \cos(\pi/n)\}$ depending on $n$ mod 4. This sharpens my earlier $\lambda_n$.

Derivations follow. They rest on [[S-circlemap]] and [[psik]], now proved.

## 1. Closed form of $|S_n'|$ on $I_k$

Let $R=\xi/\sin(\pi\xi/2n)$ and $\theta=\cos^{-1}x$. Differentiating [[S-circlemap]] with $d\theta/dx=-1/\sin\theta$:

$$
S_n'(x)=(-1)^k f(x),\qquad f(x)=R\,\frac{\cos(\psi_k-\theta)}{\sin\theta}=R\big(\sin\psi_k+\cos\psi_k\,\cot\theta\big).
$$

On $I_k$, $|\psi_k-\theta|\le\pi/n\le\pi/2$ for $n\ge2$, so $\cos(\psi_k-\theta)\ge0$ and $f=|S_n'|$. With $\cot\theta=x/\sqrt{1-x^2}$,

$$
f'(x)=\frac{R\cos\psi_k}{(1-x^2)^{3/2}},\qquad f''(x)=\frac{3R\,x\cos\psi_k}{(1-x^2)^{5/2}}.
$$

Hence $S_n''=(-1)^k f'$ on each open $I_k$.

## 2. Continuity of $|S_n'|$

At $\omega_j$ the left piece is $I_j$ and the right piece is $I_{j-1}$. Both give $f(\omega_j)=R\cos(\psi_k-\pi j/n)\big/\sin(\pi j/n)$ with $k\in\{j-1,j\}$. The offsets $\psi_k-\pi j/n$ are $\pm\pi/2n$ (odd $n$) or $\pm\pi/n$ (even $n$), so the cosines agree.

Since $\operatorname{sgn}S_n'=(-1)^k$, the signed derivative jumps from $(-1)^{j}f(\omega_j)$ to $(-1)^{j-1}f(\omega_j)$. This is the tent-map kink of $S_n$ itself.

## 3. Convexity of $|S_n'|$ and the kink locations

**Within $I_k$.** $f''\ge0$ iff $x\cos\psi_k\ge0$. The point $\psi_k$ is the midpoint (odd $n$) or an endpoint (even $n$) of the $\theta$-interval of $I_k$. That interval never straddles $\pi/2$ unless $\psi_k=\pi/2$, where $\cos\psi_k=0$. So $x$ and $\cos\psi_k$ have the same sign on $I_k$ and $f$ is convex. It is linear exactly when $\psi_k=\pi/2$.

**Across $\omega_j$.** The one-sided slopes satisfy $f'(\omega_j^-)\propto\cos\psi_j$ and $f'(\omega_j^+)\propto\cos\psi_{j-1}$, with the same positive factor $R/(1-\omega_j^2)^{3/2}$. Convexity at the junction requires $\cos\psi_j\le\cos\psi_{j-1}$, i.e. $\psi_j\ge\psi_{j-1}$. This holds because $\psi_k$ is nondecreasing in $k$:

- Odd $n$: $\psi_k=\pi(k+\tfrac12)/n$.
- Even $n$: $\psi_k=\pi(k+1)/n$ for even $k$ and $\pi k/n$ for odd $k$.

**Kink size.** The jump in $f'$ at $\omega_j$ is

$$
\Delta f'(\omega_j)=\frac{R(\cos\psi_{j-1}-\cos\psi_j)}{\sin^3(\pi j/n)}.
$$

- **Odd $n$:** $\psi_j-\psi_{j-1}=\pi/n$, centered at $\pi j/n$. So $\cos\psi_{j-1}-\cos\psi_j=2\sin(\pi j/n)\sin(\pi/2n)$. With $R\sin(\pi/2n)=1$, $\Delta f'=2/\sin^2(\pi j/n)$.
- **Even $n$, $j$ odd:** $\psi_{j-1}=\psi_j$, so $\Delta f'=0$ and $|S_n'|$ is analytic across $\omega_j$. Both branches share the same $\psi$, and $S_n+1=R|\sin(\psi-\theta)|$ is a V-shape.
- **Even $n$, $j$ even:** $\psi_j-\psi_{j-1}=2\pi/n$, centered at $\pi j/n$. With $R\sin(\pi/n)=2$, $\Delta f'=4/\sin^2(\pi j/n)$.

In all cases $\Delta f'(\omega_j)=2\xi/(1-\omega_j^2)$ when nonzero. For odd $n$ the jump also vanishes at the two junctions adjacent to the middle branch, where $f$ is constant on both sides of the junction. Hence for odd $n$, $|S_n'|$ is constant on the middle branch $I_{(n-1)/2}$, with no kink at its two endpoints only if both neighbors share $\cos\psi=0$. This is not the case, so the kinks at those endpoints are present, with $f'=0$ on one side. Check ($n=3$, $j=1$): left slope $0$, right slope $\sqrt3/(3/4)^{3/2}=2.667=2/(3/4)$. ✓

In summary, $|S_n'|$ is piecewise real-analytic and convex, with $f'$ having positive jumps at the kinks above. Your "kinks at $\Omega_n$" holds for odd $n$ and for the even-indexed $\omega_j$ when $n$ is even.

## 4. Sharp lower bound

By convexity and evenness, $\min f$ is attained at $x=0$ or on the flat piece around it.

- **Odd $n$:** the middle branch has $\psi=\pi/2$, so $\min|S_n'|=R=1/\sin(\pi/2n)$. Check: $n=3$ gives $2$. ✓
- **$n\equiv2\pmod4$:** the two central branches have $\psi=\pi/2$, so $\min|S_n'|=R=2/\sin(\pi/n)$. This gives $2$ for $n=2$, and $4$ for $n=6$.
- **$n\equiv0\pmod4$:** there is a kink at $0$ with $\psi=\pi/2\mp\pi/n$, so $\min|S_n'|=R\cos(\pi/n)=2\cot(\pi/n)$. Check: $n=4$ gives $2$. ✓

These are $\ge$ the $\lambda_n$ I gave earlier, which is therefore valid but not sharp, except for $n\equiv0\pmod4$.

## 5. Behavior at $\pm1$

For $n\ge3$, $\cos\psi_0\ne0$, so $f\sim R\cos\psi_0/\sqrt{2(1\mp x)}$ as $x\to\pm1$, an inverse-square-root singularity (same as I stated earlier). For $n=2$, $\psi_0=\pi/2$ and $f\equiv2$. Since $f$ is convex and $f'\to\pm\infty$ at the ends, $f$ is not Lipschitz on $[-1,1]$ but is integrable, with $\int_{I_k}f\,dx=2$ by the full-branch property. This is a useful numerical check.

## Assumptions and checks

- Everything uses [[S-circlemap]] and [[psik]] (proved in the last step). I checked $n=3$ against the explicit form and the formulas for $n=2,4$ at the stated points. I did not run a general numerical check.
- "Convex" here means convex as a function of $x$ on $(-1,1)$, not of $\theta$.
- Your numerical observation may have been of $|S_n'|$ or of $(-1)^kS_n'$. If you plotted the signed $S_n'$ directly, you would have seen the jumps.

A quick check in R of the jump formula:

```r
# Check Delta f' = 2*xi/(1-w^2) at kinks of |S_n'| using finite differences of S_n'
Sp <- function(n, x) {                        # signed derivative from S-circlemap
  xi <- 2 - (n %% 2); th <- acos(x)
  k <- pmin(floor(th * n / pi), n - 1); ell <- xi * floor(k / xi)
  psi <- (pi / n) * (xi / 2 + ell)
  (-1)^k * xi / sin(pi * xi / (2 * n)) * cos(psi - th) / sin(th)
}
fabs <- function(n, x) abs(Sp(n, x))
chk <- function(n, j, h = 1e-6) {
  w <- cos(pi * j / n); xi <- 2 - (n %% 2)
  dR <- (fabs(n, w - h) - fabs(n, w - 2*h)) / h   # right in theta = left in x; slopes as x increases
  dL <- (fabs(n, w + 2*h) - fabs(n, w + h)) / h
  c(jump = dL - dR, formula = 2 * xi / (1 - w^2))
}
chk(5, 1); chk(5, 2); chk(4, 2); chk(4, 1)  # last should have jump ~ 0
```

Note the sign convention: points with $x>\omega_j$ lie in $I_{j-1}$, so "right slope" is computed at $w+h$. Adjust the labels if the output sign disagrees. The magnitudes should match.

## Next

The jump formula and the sharp $\inf|S_n'|$ feed directly into the Lasota–Yorke constants. Do you want to proceed to the mixing rate and spectral gap, using these bounds on $g=1/|S_n'|$ and its variation?

---

## Message 11

**From:** User
**Time:** 12/14/2026, 5:29:45 PM

Yes

---

## Message 12

**From:** Assistant
**Time:** 12/14/2026, 5:29:45 PM

# Result

For $n\ge 3$, $P=\mathcal P_n$ has an explicit Lasota-Yorke inequality on BV, with constants computed from the geometry of $g=1/|S_n'|$:

$$
\mathrm{Var}(P^m f)\le (1+2m)\,\gamma_n^{\,m}\,\mathrm{Var}(f)+C_m\|f\|_{L^1},\qquad 
\gamma_n:=\sup g=\frac{1}{\inf|S_n'|}.
$$

Here

$$
\gamma_n=\begin{cases}\sin\frac{\pi}{2n}, & n\ \text{odd},\\[2pt] \tfrac12\sin\frac{\pi}{n}, & n\equiv2\ (4),\\[2pt] \tfrac12\tan\frac{\pi}{n}, & n\equiv0\ (4).\end{cases}
$$

Consequences:

1. The essential spectral radius of $P$ on BV is at most $\gamma_n$. For $n\ge5$ the one-step inequality holds with $\rho_1=3\gamma_n<1$.
2. Combined with the peripheral-spectrum argument from the exactness proof, $P$ has a spectral gap on BV. Correlations for BV observables decay at every rate $r>\max(\gamma_n,|\lambda_2|)$, where $\lambda_2$ is the largest-modulus eigenvalue of $P$ on BV other than 1.
3. The Lasota-Yorke bound controls only the essential spectrum. It does not give $|\lambda_2|$. I give a collocation scheme below to estimate $\lambda_2$ numerically. Whether it is the true gap is unproved.

**Correction to my previous message.** In §3 I wrote that for odd $n$ the kinks vanish at the two junctions adjacent to the middle branch. That is wrong, and my own $n=3$, $j=1$ check contradicted it. For odd $n$, $|S_n'|$ has a kink at every interior $\omega_j$ with jump $2/(1-\omega_j^2)$. For even $n$ the statement stands: kinks only at even $j$. The sharp $\inf|S_n'|$ values are unaffected.

## 1. Geometry of $g$ on a branch

Let $g=1/|S_n'|$ and $x=\cos\theta\in I_k$. From §1 of the previous message,

$$
g(\theta)=\frac{\sin\theta}{R\cos(\psi_k-\theta)}.
$$

**Monotonicity.** Using $\cos\theta\cos(\psi-\theta)-\sin\theta\sin(\psi-\theta)=\cos\psi$,

$$
\frac{dg}{d\theta}=\frac{\cos\psi_k}{R\cos^2(\psi_k-\theta)} .
$$

This has constant sign on $I_k$, so $g$ is monotone on each branch. Hence $\mathrm{Var}(g;I_k)=|g(\omega_k)-g(\omega_{k+1})|$, and the supremum of $g$ is attained at the nodes.

**Node values.** $g(\omega_j)=\sin\frac{\pi j}{n}\cdot t_j$, where

- odd $n$: $t_j=\tan\frac{\pi}{2n}$ for all $j$;
- even $n$: $t_j=\tfrac12\tan\frac{\pi}{n}$ for even $j$, and $t_j=\tfrac12\sin\frac{\pi}{n}$ for odd $j$.

(Consistent from both sides at each node, e.g. for even $n$ the offsets $\psi_k-\theta_j$ are $\pm\pi/n$ or $0$.)

**Unimodality of the node sequence.** For odd $n$ this is immediate. For even $n$, on the rising side, $\sin(x+h)\cos h=\tfrac12[\sin(x+2h)+\sin x]\ge\sin x$ whenever $\sin(x+2h)\ge\sin x$. That shows $g(\omega_{j+1})\ge g(\omega_j)$ across both parities, and the falling side follows by symmetry. Consequently $\sup g=\gamma_n$ as listed above. This agrees with the sharp $\inf|S_n'|$ from the previous message. The total variation is

$$
V_{\rm tot}:=\mathrm{Var}(g;[-1,1])=2\gamma_n\qquad(n\ge3),
$$

since $g(\pm1)=0$ for $n\ge3$ ($\cos\psi_0\ne0$). For $n=2$, $g\equiv\tfrac12$ and $V_{\rm tot}=0$.

**Analyticity of the inverse branches.** Write $u=(y+\xi-1)/R$, $s=(-1)^k$. Then $z_k(y)=\cos(\psi_k-s\arcsin u)$, and

$$
g_k(y):=g(z_k(y))=\frac{1}{R}\Big(\sin\psi_k-s\cos\psi_k\,\frac{u}{\sqrt{1-u^2}}\Big).
$$

Here $|u|\le\xi/R=\sin\frac{\pi\xi}{2n}<1$ on $[-1,1]$, so $z_k$ and $g_k$ are real-analytic on $[-1,1]$. In particular $P$ maps smooth functions to smooth functions, even though $S_n'$ is unbounded at $\pm1$. I derived $g_k$ from your $z_k$ formula and [[S-circlemap]], and the identity $\sum_kg_k\equiv1$ should hold numerically (it is part of the code check below).

## 2. Lasota-Yorke inequality

Write $P^mf(y)=\sum_J g_J(y)f(z_J(y))$, where $J$ ranges over the $n^m$ rank-$m$ cylinders and $g_J=\prod_{i<m}g\circ S^i\circ z_J$.

**Variation of a branch term.** For each $J$,

$$
\mathrm{Var}(g_J\cdot f\circ z_J)\le \sup g_J\,\mathrm{Var}(f;J)+\mathrm{Var}(g_J)\sup_J|f|.
$$

**Bounds on $g_J$.**

- $\sup g_J\le\gamma_n^m$.
- $\mathrm{Var}(\prod_{i<m}h_i)\le\sum_i\prod_{l\ne i}\sup h_l\cdot\mathrm{Var}(h_i)$. On a cylinder $J$, $S^i$ is a monotone homeomorphism onto a subinterval, so $\mathrm{Var}(g\circ S^i;J)\le V_{\rm tot}=2\gamma_n$. Hence $\mathrm{Var}(g_J)\le 2m\gamma_n^m$.

**Sup-norm bound.** Use $\sup_J|f|\le\mathrm{Var}(f;J)+|J|^{-1}\int_J|f|$. Summing over $J$ (disjoint intervals, so $\sum_J\mathrm{Var}(f;J)\le\mathrm{Var}(f)$):

$$
\boxed{\ \mathrm{Var}(P^mf)\le(1+2m)\gamma_n^m\,\mathrm{Var}(f)+\frac{2m\gamma_n^m}{\ell_m}\|f\|_{L^1},\qquad \ell_m=\min_J|J|.\ }
$$

**Remarks on this inequality.**

- $\rho_m=(1+2m)\gamma_n^m$. One step contracts iff $3\gamma_n<1$. Values: $\gamma_3=\tfrac12$, $\gamma_4=\tfrac12$, $\gamma_5\approx0.309$, $\gamma_6=0.25$, $\gamma_7\approx0.223$, $\gamma_8\approx0.207$. So $n\ge5$ contracts in one step, while $n=3,4$ need $m\ge2$: $\rho_2=5/4$ fails, and $\rho_3=7/8<1$ works.
- For $n=2$: $\rho_m=2^{-m}$ with $C_m=0$ on the variation part, since the slope is constant.
- $\ell_m$ is not explicit. Near $x=\pm1$, $S(x)-1\sim-c\sqrt{1-x}$, so cylinders touching $\pm1$ shrink doubly exponentially, and $C_m$ is therefore enormous. This does not matter for the spectral conclusions, only for explicit finite-$m$ error bounds.

## 3. Spectral gap

**Theorem (for $n\ge3$).** On $(BV,\|\cdot\|_{BV}=\mathrm{Var}+\|\cdot\|_{L^1})$:

1. $r_{\rm ess}(P)\le\lim_m\rho_m^{1/m}=\gamma_n<1$ (Hennion / Ionescu-Tulcea-Marinescu, using Helly compactness).
2. Peripheral spectrum $=\{1\}$, simple (Steps C-D of the exactness proof).
3. Hence $BV=\mathrm{span}\{1\}\oplus H_0$, with $P$-invariant $H_0=\{\int f=0\}$ and $r(P|_{H_0})=:r_n<1$. For every $r\in(r_n,1)$ there is $C_r$ such that

$$
\Big|\int f\cdot h\circ S^m\,d\bar\mu-\int f\,d\bar\mu\int h\,d\bar\mu\Big|\le C_r\,r^m\|f\|_{BV}\|h\|_{L^\infty},
$$

where $\bar\mu=\mu/2$. Here $r_n=\max(\text{largest-modulus isolated eigenvalue of }P\text{ on BV other than }1,\ r_{\rm ess})$, and $r_{\rm ess}\le\gamma_n$.

**Notes.**

- **Which parts are established.** The theorem is standard quasi-compactness theory applied to the specific constants above. The constants and the identity $V_{\rm tot}=2\gamma_n$ are my derivation. The latter assumes the unimodality argument in §1, which I checked algebraically but not numerically.
- **Large-$n$ behavior.** For odd $n$, $\gamma_n\sim\pi/2n$, so the essential part of the gap improves like $1/n$. This bounds only the essential part, not $\lambda_2$.
- **Sharpness.** For odd $n$ the middle branch has constant slope $R$ and contains a fixed point, so $\sup g_m=\gamma_n^m$ exactly. The ingredient of the bound is therefore attained. I have not shown $r_{\rm ess}(P|_{BV})=\gamma_n$. The known sharpness results for essential spectral radius use different quantities (Baladi, Ch. 3, and Rychlik; I have not checked the exact statement), so treat the bound as an upper bound.
- **Tent-map benchmark ($n=2$).** $Pf(y)=\tfrac12[f(\tfrac{1+y}2)+f(-\tfrac{1+y}2)]$. On polynomials, $Px^{2j}$ has leading coefficient $4^{-j}$ and $Px^{2j+1}=$ lower-degree terms, so I expect polynomial eigenvalues $\{4^{-j}\}$, with $\lambda_2=1/4$ on smooth observables. The BV essential radius is $1/2$. This is my calculation, not a cited result, so verify it.
- **Further consequences.** CLT and related limit theorems for BV observables follow from this spectral picture by standard arguments (e.g. Liverani 1995, *Ann. Probab.* 23? — verify the reference before citing).

## 4. Numerical estimate of $\lambda_2$ (smooth observables)

Because $z_k$ and $g_k$ are analytic, a Chebyshev collocation matrix for $P$ should approximate the isolated eigenvalues on analytic functions. These are heuristic estimates of the isolated eigenvalues of $P$ on BV, not of $r_{\rm ess}$. I have not proved that $P$ is compact on a space of analytic functions, so I would treat convergence in $N$ as the test.

```r
# Collocation estimate of eigenvalues of the transfer operator P_n on smooth functions.
# Uses z_k(y) and g_k(y) = 1/|S_n'(z_k(y))| derived from [[S-circlemap]]/[[psik]].
branches <- function(n, y) {
  xi <- 2 - (n %% 2); R <- xi / sin(pi * xi / (2 * n))
  u  <- (y + xi - 1) / R
  out <- lapply(0:(n - 1), function(k) {
    ell <- xi * floor(k / xi); psi <- (pi / n) * (xi / 2 + ell); s <- (-1)^k
    list(z = cos(psi - s * asin(u)),
         g = (sin(psi) - s * cos(psi) * u / sqrt(1 - u^2)) / R)
  })
  out
}

# sanity checks: sum_k g_k = 1 and S_n(z_k(y)) = y
check <- function(n, y = seq(-0.99, 0.99, length.out = 9)) {
  b <- branches(n, y)
  max(abs(Reduce(`+`, lapply(b, `[[`, "g")) - 1))
}

collocation_eigs <- function(n, N = 60) {
  y   <- cos(pi * (0:(N - 1) + 0.5) / N)            # Chebyshev nodes
  Tj  <- function(j, x) cos(j * acos(pmin(pmax(x, -1), 1)))
  V   <- outer(y, 0:(N - 1), function(yy, j) Tj(j, yy))
  b   <- branches(n, y)
  M   <- matrix(0, N, N)
  for (br in b) M <- M + br$g * outer(br$z, 0:(N - 1), function(zz, j) Tj(j, zz))
  A   <- M %*% solve(V)                             # operator in nodal representation
  ev  <- eigen(A, only.values = TRUE)$values
  ev[order(-Mod(ev))]
}

check(5); check(6)                                   # should be ~1e-15
for (n in c(2, 3, 4, 5, 6)) {
  e <- collocation_eigs(n)
  cat("n =", n, " |lambda| (top 5):", signif(Mod(e)[1:5], 4), "\n")
}
# Expected for n = 2: 1, 0.25, 0.0625, ... (my calculation above). Compare |lambda_2| to gamma_n.
```

Compare the printed $|\lambda_2|$ with $\gamma_n$ and check stability in $N$ (e.g. $N=40,60,80$). If $|\lambda_2|>\gamma_n$, then $\lambda_2$ governs the gap. If $|\lambda_2|<\gamma_n$, the Lasota-Yorke bound is the relevant (and not obviously tight) upper bound for BV observables.

## Assumptions and items to verify

- **Statistical/identification:** none beyond the deterministic setup. $\mu$ is Lebesgue measure with total mass 2, and $\bar\mu=\mu/2$ is the invariant probability.
- **Used without re-proof:** $P1=1$, exactness steps C-D, and [[S-circlemap]]/[[psik]]/$z_k$ (now proved or taken from your file).
- **Not computed:** $\ell_m$ and hence $C_m$.
- **Unverified:** the analytic-space interpretation of the collocation spectrum, the tent-map eigenvalues $4^{-j}$, and the Liverani reference.
- **References to check:** Hennion (1993), *Proc. AMS* 118; Baladi (2000), Ch. 3; Rychlik (1983), *Studia Math.* 76.

Next, I can either sharpen $\lambda_2$ analytically for small $n$ (e.g. $n=3$, via the explicit $g_k$), or move to the relation to $T_n$ via $S_n=2G\circ T_n-1$. Which do you prefer?

