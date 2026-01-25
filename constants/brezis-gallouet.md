# Brezis–Gallouet–Wainger remainder constant on the 2D torus

## Description of constant

Let $\mathbb T^2=(\mathbb R/2\pi\mathbb Z)^2$. For $u\in H^2(\mathbb T^2)$ with zero mean, define
$$
\delta(u):=\frac{\lVert\Delta u\rVert_{L^2(\mathbb T^2)}^2}{\lVert\nabla u\rVert_{L^2(\mathbb T^2)}^2}\ge 1.
$$

An improved sharp Brezis–Gallouet type inequality on $\mathbb T^2$ takes the form
$$
\lVert u\rVert_{L^\infty(\mathbb T^2)}^2 \le \frac{1}{4\pi}\,\lVert\nabla u\rVert_{L^2(\mathbb T^2)}^2
\Bigl[\log\delta(u) + \log\bigl(1+\log\delta(u)\bigr) + L\Bigr],
$$
where the leading coefficient $1/(4\pi)$ is sharp.

The constant $L$ is the optimal additive remainder. Equivalently,
$$
L=\max_{\delta\ge 1}\Bigl(4\pi\Theta(\delta)-\log\delta-\log(1+\log\delta)\Bigr),
$$
where
$$
\Theta(\delta):=\sup\Bigl\lbrace|u(0)|^2:\ u\in H^2(\mathbb T^2),\ \int_{\mathbb T^2}u=0,\
\lVert\nabla u\rVert_2^2=1,\ \lVert\Delta u\rVert_2^2=\delta\Bigr\rbrace.
$$

## Known lower bounds

| Bound | Reference | Comments |
|---|---|---|
| $L > \frac{\beta+\pi}{\pi}\approx 1.82283$ | [BDZ2013] | Rigorous; from asymptotic expansion as $\delta\to\infty$ |

Here
$$
\beta=\pi\bigl(2\gamma+2\log 2+3\log\pi-4\log\Gamma(\tfrac14)\bigr),
$$
where $\gamma$ is the Euler–Mascheroni constant.

## Numerical estimate

| Estimate | Reference | Comments |
|---|---|---|
| $L\approx 2.15627$ | [BDZ2013] | Numerical; maximizer near $\delta^{\ast}\approx 3.92888$ |

## Additional comments

- The log–log term is necessary: a bound of the form $\lVert u\rVert_\infty^2 \le \frac{1}{4\pi}\lVert\nabla u\rVert_2^2(\log\delta + K)$ cannot hold uniformly with finite $K$, due to the $\log\log\delta$ term in the asymptotics of $\Theta(\delta)$.
- $L$ can be written in terms of lattice sums over $\mathbb Z^2$; no closed form is known.
- Applications include best known upper bounds for attractor dimension of 2D Navier–Stokes on the torus.

## References

- [BG1980] Brezis, H.; Gallouet, T. *Nonlinear Schrödinger evolution equations.* Nonlinear Anal. 4 (1980), 677–681.
- [BDZ2013] Bartuccelli, M. V.; Deane, J. H. B.; Zelik, S. *Asymptotic expansions and extremals for the critical Sobolev and Gagliardo–Nirenberg inequalities on a torus.* Proc. Roy. Soc. Edinburgh Sect. A 143 (2013), 445–482. [arXiv:1012.2061](https://arxiv.org/abs/1012.2061)
- [MSW2010] Morii, K.; Sato, T.; Wadade, H. *Brézis–Gallouët–Wainger type inequality with a double logarithmic term in the Hölder space: Its sharp constants and extremal functions.* Nonlinear Anal. 73 (2010), 1747–1766.

## Contribution notes

This entry was prepared with LLM assistance (Claude) for literature synthesis and formatting.
