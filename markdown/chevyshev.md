I am interested in exploring the mathematical properties of a class of measure preserving transformation connected to Chebyshev polynomials.  This markdown file is to provide you with the necessary definitions prior to posing questions for you to resolve.  Note that I use labels in double brackets to refer to specific equations.  For example, I might write 

```
[[Euler-Identity]]

\[
e^{ix} = \cos x + i\sin x
\]
```
and then subsequently refer to "[[Euler-Identity]]" as a reference. 

Let $T_n$ denote the degree-$n$ Chebyshev polynomial of the first kind.  Let $\mu$ denote the Lebesue measure on $[-1,1]$. Let $A_n(x)$ be the set $\{u\in [-1,1] | T_n(u)\leq T_n(x) \}$. Define the transform $S_n(x) = \mu(A_n(x))-1$, which I can show takes the form

[[S-algebraic]]
\[
S_n(x) = c_k x + s_k \sqrt{1-x^2} - (1-(n \mod 2))
\]

where $k$ indexes subintervals $I_0, \ldots, I_{n-1}$ in $[-1,1]$ defined by
\[
x\in I_k \Leftrightarrow \frac{\pi k}{n} \leq \cos^{-1}(x) < \frac{\pi (k+1)}{n},
\]
or, equivalently, that $k=\lfloor \cos^{-1}(x) n/\pi\rfloor$. For completeness, we can include the value $x=1$ in $I_0$. 

Observe that the intervals are ordered so that $I_{k+1}$ is to the left of $I_k$.  Also observe that for convenience we drop the subscript $n$ from $I_k$ and from notation defined below.  In general, all the terms in the solution to $S_n$ will depend on $n$.

Let $\omega_k=\cos(\pi k/n)$ for $k=0,\ldots,n$.  Observe that these are the extremal points of the Chebyshev polynomial $T_n$ and that $I_k$ is the interval $[\omega_{k+1},\omega_k)$.  For convenience, define $\Omega_n=\{\omega_0,\ldots,\omega_n\}$.  It is straightforward to verify that $S_n(x)=T_n(x)$ and $|S_n(x)|=1$ for all $x\in\Omega_n$.

For odd $n$, the constants $c_k, s_k$ are given by
$$
\begin{aligned}
c_k &= (-1)^k \left(\cos(\pi k/n) + \sin(\pi k/n)/\tan(\pi/(2n))\right) \\
s_k &= (-1)^k \left(\sin(\pi k/n) - \cos(\pi k/n)/\tan(\pi/(2n))\right),
\end{aligned}
$$
whereas for even $n$ the constants are
$$
\begin{aligned}
c_k &= 2(-1)^k \left(\cos(\pi \tilde{k}/n) + \sin(\pi \tilde{k}/n)/\tan(2\pi/(2n))\right) \\
s_k &= 2(-1)^k \left(\sin(\pi \tilde{k}/n) - \cos(\pi \tilde{k}/n)/\tan(2\pi/(2n))\right),
\end{aligned}
$$
where $\tilde{k}= 2\lfloor k/2\rfloor$.

We can combine the odd and even cases. Letting $\xi=2-(n \mod 2)$ and $\ell_k = \xi \lfloor k/\xi\rfloor$, we have
$$
\begin{aligned}
c_k &= \xi(-1)^k \left(\cos(\pi \ell_k/n) + \sin(\pi \ell_k/n)/\tan(\xi\pi/(2n))\right) \\
s_k &= \xi(-1)^k \left(\sin(\pi \ell_k/n) - \cos(\pi \ell_k/n)/\tan(\xi\pi/(2n))\right).
\end{aligned}
$$
Note that we will frequently make use of $\xi$ and $\ell_k$ in our conversation.

$S_n$ can be represented more elegantly as a piecewise circle map for the regions $I_k$ defined earlier. Letting $\theta(x)=\cos^{-1}(x)$, we have for $x\in I_k$

[[S-circlemap]]

\[
S_n(x) = (-1)^k \frac{\xi}{\sin(\pi\xi/(2n))} \sin(\psi_k - \theta(x)) + 1-\xi
\]

where the rotation $\psi_k$ is

[[psik]]

\[
\psi_k = \frac{\pi}{n} \left(\frac{\xi}{2} + \ell_k\right).
\]

In equation [[S-circlemap]], $\frac{\xi}{\sin(\pi\xi/(2n))}$ acts as the norm of the circle map. It might be helpful to note that we can rewrite this norm as $\frac{\xi}{\sin(\psi_0)}$.


For a function $f\in L^1([-1,1])$, we can represent the Frobenius-Perron operator ${\cal P}_n$ associated with $S_n$ as
\[ {\cal P}_n f(x) = \sum_{z\in S_n^{-1}(x)}\frac{f(z)}{\vert S'_n(z)\vert}. \]
The pre-image $S_n^{-1}(x)$ contains $n$ elements. Letting $z_k(x)$ be the element in $I_k$, we have
\[
z_k(x) = \cos\left(\psi_k - (-1)^k\sin^{-1}\left((x+\xi-1)\frac{\sin(\pi\xi/(2n))}{\xi}\right)\right). 
\]
The derivative $S_n'$ at these points can be written
\[
S_n'(z_k(x)) = (-1)^k \frac{\xi}{\sin(\pi\xi/(2n))} \frac{\cos(\psi_k - \cos^{-1}(z_k(x)))}{\sin(\cos^{-1}(z_k(x)))}.
\]

