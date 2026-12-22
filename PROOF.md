# The First Levine–Weinberger Threshold μ_d+1 < λ_1 on Every Bounded Open Set in ℝ^d

- **Author:** Linh V. H. Le (`Unaffiliated, USA`, ORCID `0009-0009-4743-5806`)
- **Repository:** <https://github.com/linh-math-proofs/levine-weinberger-first-threshold-all-dimensions>
- **Canonical files:** [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) · [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) · [`CITATION.cff`](CITATION.cff)

---
## Abstract

Levine and Weinberger proved in 1986 that the Neumann eigenvalues $\mu_j$ and Dirichlet eigenvalues $\lambda_k$ of the Laplacian on a bounded convex domain in $\R^d$ satisfy $\mu_{k+d}\le\lambda_k$, and the same inequality is conjectured for all bounded domains. We prove the first case $k=1$ in every dimension, with a uniform gap: for every $d\ge2$ and every nonempty bounded open set $\Omega\subset\R^d$ we have $\mu_{d+1}(\Omega)\le c_d\,\lambda_1(\Omega)$, where $c_2=14/15$, $c_d\le 199/200$ for all $d\ge3$, and $\limsup_{d\to\infty}c_d\le 4/e^2$. No convexity, connectivity, or boundary regularity is assumed. Previously the case $k=1$ was known for planar Lipschitz domains and for $d\ge12$. Affine test functions settle every set that is not thin in some direction; for a thin set, a symmetrization argument forces excess volume over the Faber--Krahn ball, and a Hilbert--Schmidt count of plane waves along the hyperplane orthogonal to the thin direction converts this excess into more than $d$ Neumann levels below $\lambda_1$.

## Introduction

Let $\Omega\subset\R^d$ be a bounded domain, and let $\lambda_1(\Omega)\le\lambda_2(\Omega)\le\cdots$ and $0=\mu_1(\Omega)\le\mu_2(\Omega)\le\cdots$ be the Dirichlet and Neumann eigenvalues of $-\Delta$, counted with multiplicity. P\'olya~\cite{Pol52} proved $\mu_2<\lambda_1$. Friedlander~\cite{Fri91} proved $\mu_{k+1}\le\lambda_k$ for all $k$ on bounded domains with $C^1$ boundary, and Filonov~\cite{Fil04} sharpened this to the strict inequality $\mu_{k+1}<\lambda_k$ on every bounded open set with compact embedding $H^1(\Omega)\hookrightarrow L^2(\Omega)$. Levine and Weinberger~\cite{LW86} proved the much stronger shift $\mu_{k+d}\le\lambda_k$ for every bounded convex domain in $\R^d$, after Payne~\cite{Pay55} had treated smooth convex planar domains, and the same shift is conjectured for all bounded domains~\cite{LW86}; see~\cite[Conjecture~1.1]{TZ26} for a current statement. The shift $d$ cannot be enlarged: on the unit ball of $\R^3$ one has $\mu_5\approx11.17>\pi^2=\lambda_1$.

For general domains the conjecture remained open until recently even for $k=1$. In the plane, Rohleder~\cite{Roh25,Roh26} proved $\mu_{k+2}<\lambda_k$ on simply connected Lipschitz domains, Tang and Zhang~\cite[Theorem~1.2]{TZ26} removed simple connectivity at the first threshold, proving $\mu_3<\lambda_1$ for every bounded planar Lipschitz domain, and Li, Tang, Wang and Zhang~\cite{LTWZ26} established the sharp planar shift $\mu_{k+2}<\lambda_k$ for all $k$ on bounded planar Lipschitz open sets. In higher dimensions, Filonov~\cite[Theorem~1.1]{Fil26b} proved $\mu_3<\lambda_1$ for all $d\ge3$. Filonov~\cite[Theorem~1.1]{Fil26a} also proved, through Kr\"oger's counting bound~\cite{Kro92} combined with the Faber--Krahn inequality, that $\#\{j:\mu_j\le\lambda_1\}\ge\PhiKr(d)$ (defined in~(eq:main-large)) on bounded domains with compact embedding $H^1\hookrightarrow L^2$; since $\PhiKr(d)>d$ for $d\ge12$, this gives $\mu_{d+1}\le\lambda_1$ in those dimensions. The first threshold $\mu_{d+1}\le\lambda_1$ was therefore open exactly for $3\le d\le11$. We close this range and obtain a uniform gap in all dimensions.

**Theorem.** 
Let $d\ge2$ and let $\Omega\subset\R^d$ be a nonempty bounded open set. Then
\begin{equation}
\mu_{d+1}(\Omega)\le c_d\,\lambda_1(\Omega),\qquad c_2=\frac{14}{15},\qquad c_d=\frac{199}{200}\ \ (3\le d\le 11),
\end{equation}
and for every $d\ge12$,
\begin{equation}
\frac{\mu_{d+1}(\Omega)}{\lambda_1(\Omega)}<c_d:=\Big(\frac{d}{\PhiKr(d)}\Big)^{2/d}<\frac{199}{200},\qquad \PhiKr(d):=\frac{j_{d/2-1,1}^{\,d}}{(d+2)\,2^{d-1}\,\Gamma(d/2+1)^2}.
\end{equation}
Moreover $\limsup_{d\to\infty}c_d\le 4/e^2<0.5414$.

Here no convexity, connectivity, or regularity of $\partial\Omega$ is assumed. When $H^1(\Omega)\hookrightarrow L^2(\Omega)$ fails to be compact, $\mu_k(\Omega)$ denotes the $k$-th min--max level of the Neumann form (Section~(sec:setup)); it coincides with the $k$-th Neumann eigenvalue whenever the embedding is compact, in particular on every bounded Lipschitz domain. The case $d=2$ was known for bounded planar Lipschitz domains~\cite{TZ26}, and the case $d\ge12$ for bounded domains with compact embedding $H^1(\Omega)\hookrightarrow L^2(\Omega)$~\cite{Fil26a}; we include self-contained proofs because they remove even the compactness assumption and yield explicit uniform constants $c_d<1$. The planar argument of Section~(sec:d2) follows the conductivity-spectrum route of Tang and Zhang~\cite{TZ26}.

### Architecture

Three mechanisms combine. First, the $(d+1)$-dimensional space of affine functions gives $\mu_{d+1}\le 1/\min_e\Var_\Omega(x\cdot e)$ (Lemma~(lem:affine)), which settles every $\Omega$ whose normalized minimal directional variance $\theta_{\min}=\lambda_1\min_e\Var_\Omega(x\cdot e)$ exceeds $200/199$. Second, when $\theta_{\min}$ is small, an anisotropic symmetrization of the first Dirichlet eigenfunction together with a closed-form Bessel resolvent identity on the ball (Proposition~(prop:resolvent)) shows that $\Omega$ must exceed the Faber--Krahn ball in volume by an explicit factor: the ball itself has $\theta_{\min}>1$, and a set whose volume is close to that of its Faber--Krahn ball cannot be thin. 
Third, an explicit trial space of plane waves along the hyperplane $e_1^\perp$ orthogonal to the thin direction $e_1$, counted by a Hilbert--Schmidt trace bound (Theorem~(thm:count)(it:eq)), converts this volume excess into more than $d$ Neumann levels below $\frac{199}{200}\lambda_1$. 
For $6\le d\le11$ the equatorial count succeeds even at $\VFK=1$, so no volume excess is needed. For $d\ge12$ Kr\"oger's bound (Theorem~(thm:count)(it:kr)) already suffices at Faber--Krahn volume ratio $1$. 

In $d=3$ the counting constant is too weak, and the large-volume regime is instead handled by a two-fold spherical folding bound on $\mu_4$ extending Bucur--Henrot~\cite{BH19} (Theorem~(thm:fold)). In $d=2$ the proof splits three ways in terms of $\VFK$ and a conductivity ratio $\rho$ (Lemma~(lem:helmholtz)): one-fold folding handles $\VFK>\frac{51}{40}$, folding combined with a conductivity isoperimetric inequality handles $\rho\ge\frac{16}{25}$, and in the remaining near-disk regime a Helmholtz-projection trial space closes the bound. Figure~(fig:arch) shows the branches.

\begin{figure}[ht]
\centering
\begin{tikzpicture}[x=1mm,y=1mm,box/.style={draw=blue!45!black,rounded corners=2pt,fill=blue!4,align=flush center,font=\footnotesize,inner sep=3pt,minimum height=14mm,text width=31mm},lab/.style={font=\scriptsize,fill=white,inner sep=1pt},>={Stealth[length=1.8mm]}]
\node[box] (aff) at (0,0) {Affine bound\\ $\mu_{d+1}/\lambda_1\le1/\theta_{\min}$};
\node[box] (vol) at (47,0) {Volume excess:\\ $\theta_{\min}<\tfrac{200}{199}$ forces\\ large $\VFK$};
\node[box] (eq) at (94,0) {Equatorial count\\ $\NN\big(\tfrac{199}{200}\lambda_1\big)>d$};
\node[box] (fold) at (47,-23) {Two-fold folding\\ bound on $\mu_4$};
\node[box] (kr) at (94,-23) {Kr\"oger count\\ at $\VFK\ge1$};
\node[box] (pl) at (0,-23) {$d=2$: folding,\\ conductivity bound,\\ Helmholtz projection};
\draw[->] (aff) -- node[lab,above=1pt]{$3\le d\le5$} (vol);
\draw[->] (vol) -- node[lab,above=1pt]{$d=4,5$} (eq);
\draw[->] (aff.north) .. controls +(0,9) and +(0,9) .. node[lab,above]{$6\le d\le11$} (eq.north);
\draw[->] (vol) -- node[lab,right=1pt]{$d=3$, $\VFK>\tfrac{59}{50}$} (fold);
\draw[<-] (kr.east) -- ++(6,0) node[lab,right]{$d\ge12$};
\end{tikzpicture}
\caption{Proof branches. For $3\le d\le11$ the affine bound closes the case $\theta_{\min}\ge\frac{200}{199}$; otherwise the arrow labelled by $d$ is followed. For $d=3$ and $\VFK\le\frac{59}{50}$ the volume-excess step contradicts $\theta_{\min}<\frac{200}{199}$. The case $d=2$ is proved in Section~(sec:d2), $d=3$ in Section~(sec:d3), and $d\ge4$ in Section~(sec:count).}
\end{figure}

All numerical constants below are certified by elementary means: alternating Taylor series, rational polynomial bounds, and lower bounds on Bessel zeros from Barta's inequality~\cite{Bar37} (Lemma~(lem:hs)(it:barta)). For $\pi$ we use Dalzell's identity $\int_0^1t^4(1-t)^4(1+t^2)^{-1}\,dt=\frac{22}7-\pi\in(\frac1{1260},\frac1{630})$, which gives
\begin{equation}
3.1412<\pi<3.1421.
\end{equation}

## Setup and notation

Throughout, $\nu:=\frac d2-1$, $0<j_{\nu,1}<j_{\nu,2}<\cdots$ are the positive zeros of $J_\nu$, and $j:=j_{\nu,1}$. We write $p'_{d,1}$ for the first positive zero of $(r^{1-d/2}J_{d/2}(r))'$, so that $\mu_2(B_1)=(p'_{d,1})^2$, and $\omega_m:=\pi^{m/2}/\Gamma(\frac m2+1)$ for the volume of the unit ball $D^m_1\subset\R^m$; we put $B_1:=D^d_1$.

### Spectral setup

Let $\Omega\subset B(0,R_0)$ be nonempty, bounded and open. Extension by zero embeds $H^1_0(\Omega)$ into $H^1_0(B(0,R_0))$, so the Dirichlet Laplacian has discrete spectrum $0<\lambda_1(\Omega)\le\lambda_2(\Omega)\le\cdots$. The closed form $\mathfrak q(u,v):=\int_\Omega\nabla u\cdot\overline{\nabla v}\,dx$ on $H^1(\Omega;\C)$ defines the Neumann Laplacian $-\Delta_{\mathcal N}\ge0$ with spectral measure $P$, and we set
\[
\mu_k(\Omega):=\inf\big\{\tau\ge0:\dim_\C\Ran P([0,\tau])\ge k\big\},
\]
which equals the min--max over $k$-dimensional subspaces of $H^1(\Omega;\C)$ and, since $-\Delta_{\mathcal N}$ commutes with complex conjugation, also over real subspaces. For $s>0$ put $a_s(u,v):=\int_\Omega(\nabla u\cdot\overline{\nabla v}-s\,u\bar v)\,dx$ and
\[
\NN(\Omega,s):=\dim_\C\Ran P([0,s))\in\N\cup\{\infty\}.
\]
Since $[0,s)=\bigcup_n[0,s-\frac1n]$, the condition $\NN(\Omega,s)>d$ implies $\mu_{d+1}(\Omega)<s$.

### Scale-invariant quantities

We use the Faber--Krahn volume ratio and the normalized minimal variance,
\begin{equation}
\VFK(\Omega):=\frac{|\Omega|\,\lambda_1(\Omega)^{d/2}}{\omega_d\,j^d}\ge1,\qquad \theta_{\min}(\Omega):=\lambda_1(\Omega)\min_{e\in S^{d-1}}\Var_\Omega(x\cdot e),
\end{equation}
where $\Var_\Omega(x\cdot e):=|\Omega|^{-1}\int_\Omega((x-\bar x_\Omega)\cdot e)^2\,dx$ and $\bar x_\Omega$ is the barycenter. The Faber--Krahn inequality $\VFK\ge1$ holds for every bounded open set by Schwarz symmetrization on $C^\infty_c(\Omega)$ and density. By Legendre's duplication formula, the two counting constants that appear below simplify to
\begin{equation}
\begin{aligned}
\Ceq(d)&:=\frac{\omega_{d-1}\omega_d\,j^d}{(2\pi)^{d-1}\sqrt{12}}=\frac{j^d}{\sqrt3\,d!},\\
\PhiKr(d)&:=\frac{2\,\omega_d^2\,j^d}{(d+2)(2\pi)^d}=\frac{j^d}{(d+2)\,2^{d-1}\,\Gamma(\frac d2+1)^2}.
\end{aligned}
\end{equation}
Numerically, $\PhiKr(11)\approx9.98$ and $\PhiKr(12)\approx13.96$.

### Lens functionals

The equatorial count of Theorem~(thm:count)(it:eq) tests the Neumann form on superpositions of plane waves $e^{i\sqrt s\,u\cdot x'}$ with frequencies $u$ in the unit ball of $e_1^\perp\cong\R^{d-1}$, weighted by a radial profile $h$. The trace of the resulting Gram operator is governed by $T_m(h)$ below, since $1-|u|^2$ is the per-frequency gain of $\int|v|^2-s^{-1}\int|\nabla v|^2$. Its Hilbert--Schmidt norm involves overlaps of pairs of frequencies at distance $t$, which produce $\Phi_{m,h}(t)$, and the factor $\sqrt{12}$ in~(eq:constants) comes from the variance $\frac1{12}\ell^2$ of an interval of length $\ell$. Thus $\cHS$ below is the efficiency of a weight $h$.

For $m\ge1$ and a bounded radial weight $0\le h\in L^\infty(D^m_1)$ with $T_m(h)>0$, define
\begin{align}
T_m(h)&:=\frac1{\omega_m}\int_{D^m_1}h(|u|)(1-|u|^2)\,du,\notag\\
\Phi_{m,h}(t)&:=\frac1{\omega_m}\int_{D^m_1\cap(D^m_1-te_1)}h(|u|)\,h(|u+te_1|)\,\big(1-u\cdot(u+te_1)\big)^2\,du,\\
\cHS(m,h)&:=\frac{T_m(h)^2}{\sup_{t\in[0,2]}\Phi_{m,h}(t)}.\notag
\end{align}

## Reductions and the variance bound

**Lemma.** 
Let $\Omega\subset\R^d$ be a nonempty bounded open set. Either $\Omega$ has at least $d+1$ connected components, and then $\mu_{d+1}(\Omega)=0$, or $\Omega$ has components $\Omega_1,\dots,\Omega_M$ with $M\le d$, and a component $\Omega_0$ with $\lambda_1(\Omega_0)=\lambda_1(\Omega)$ satisfies
\[
\NN(\Omega,s)\ge\NN(\Omega_0,s)\quad(s>0),\qquad \frac{\mu_{d+1}(\Omega)}{\lambda_1(\Omega)}\le\frac{\mu_{d+1}(\Omega_0)}{\lambda_1(\Omega_0)}.
\]

**Proof.** 
Indicators of $d+1$ distinct components are $L^2$-orthogonal elements of $H^1(\Omega)$ with zero gradient, which gives $\mu_{d+1}(\Omega)=0$. Otherwise extension by zero gives $H^1(\Omega)=\bigoplus_iH^1(\Omega_i)$. Every $\phi\in C^\infty_c(\Omega)$ has $\operatorname{supp}\phi\cap\Omega_i=\operatorname{supp}\phi\setminus\bigcup_{k\ne i}\Omega_k$ compact in $\Omega_i$, so also $H^1_0(\Omega)=\bigoplus_iH^1_0(\Omega_i)$. Both Laplacians therefore split as direct sums, so $\lambda_1(\Omega)=\min_i\lambda_1(\Omega_i)$ and $\NN(\Omega,s)=\sum_i\NN(\Omega_i,s)$.

The affine functions give the first and most robust bound: for the ball $B_1$ one has $\theta_{\min}=j^2/(d+2)>1$, so it already yields $\mu_{d+1}<\lambda_1$ with room to spare, and it fails only for sets that are thin in some direction.

**Lemma.** 
For every nonempty bounded open set $\Omega\subset\R^d$,
\[
\mu_{d+1}(\Omega)\le\frac{1}{\min_{e\in S^{d-1}}\Var_\Omega(x\cdot e)},\qquad\text{equivalently}\qquad \frac{\mu_{d+1}(\Omega)}{\lambda_1(\Omega)}\le\frac1{\theta_{\min}(\Omega)}.
\]

**Proof.** 
Since $\Omega$ contains a ball, every directional variance is positive and the functions $v_{c,b}(x):=c+b\cdot(x-\bar x_\Omega)$, $(c,b)\in\R\times\R^d$, span a $(d+1)$-dimensional subspace of $H^1(\Omega)$. Because $\int_\Omega(x-\bar x_\Omega)\,dx=0$, we have $\int_\Omega|\nabla v_{c,b}|^2=|b|^2|\Omega|$ and $\int_\Omega v_{c,b}^2=|\Omega|(c^2+|b|^2\Var_\Omega(x\cdot\hat b))$ with $\hat b=b/|b|$. The Rayleigh quotient is therefore at most $\max_e\Var_\Omega(x\cdot e)^{-1}$, and the min--max principle gives the claim.

From now on $\Omega$ is connected, by Lemma~(lem:components). Then $\lambda_1$ is simple with a positive $L^2$-normalized eigenfunction $\varphi_1$. For $e\in S^{d-1}$ the *directional energy fraction*
\[
w_e(\Omega):=\frac1{\lambda_1(\Omega)}\int_\Omega|\partial_e\varphi_1|^2\,dx
\]
lies in $(0,1)$, since a compactly supported nonzero $H^1(\R^d)$ function cannot have a vanishing directional derivative. The fractions satisfy $\sum_i w_{e_i}=1$ over any orthonormal basis.

The next two lemmas relate the variance to the $L^1$ mass of $\varphi_1$. Lemma~(lem:varL1) shows that a thin direction $e$ forces $\|\varphi_1\|_{L^1}^2/|\Omega|$ to be small compared with $w_e$. Lemma~(lem:PS) transfers $\varphi_1$ to a radial function on the unit ball with the same normalized $L^1$ mass and with energy bounded in terms of $\VFK$ and $w_e$; Proposition~(prop:resolvent) then bounds that mass from *below*. Together they force $\VFK$ to be large when $\Omega$ is thin.

The anisotropic dilation in Lemma~(lem:PS) is essential. Plain Schwarz symmetrization would only give the energy bound $\VFK^{2/d}j^2$, which does not depend on $w_e$ and so cannot compensate the factor $1/w_e$ in Lemma~(lem:varL1). Stretching by $\operatorname{diag}(\alpha,\beta,\dots,\beta)$ first replaces it by $d\,w_e^{1/d}(\frac{1-w_e}{d-1})^{(d-1)/d}\VFK^{2/d}j^2$. This is smaller whenever $w_e\ne\frac1d$, and it is exactly what cancels $w_e$ in Corollary~(cor:variance).

**Lemma.** 
Let $\Omega\subset\R^d$ be a nonempty bounded connected open set. For every $e\in S^{d-1}$,
\[
\lambda_1(\Omega)\Var_\Omega(x\cdot e)\ge\frac{\|\varphi_1\|_{L^1(\Omega)}^2}{w_e(\Omega)\,|\Omega|}.
\]

**Proof.** 
Put $c:=\bar x_\Omega\cdot e$. Integration by parts on $C^\infty_c(\Omega)$ approximants gives
\[
\int_\Omega\varphi_1\,dx=-\int_\Omega(x\cdot e-c)\,\partial_e\varphi_1\,dx,
\]
and Cauchy--Schwarz bounds the square of the right side by $|\Omega|\Var_\Omega(x\cdot e)\cdot w_e\lambda_1$.

**Lemma.** 
Let $\Omega\subset\R^d$ be a nonempty bounded connected open set, fix $e\in S^{d-1}$, and write $w:=w_e(\Omega)$. There is a radial nonincreasing $u\ge0$ in $H^1_0(B_1)$ with
\[
\|u\|_{L^2(B_1)}=1,\qquad \frac{(\int_{B_1}u)^2}{\omega_d}=\frac{\|\varphi_1\|_{L^1(\Omega)}^2}{|\Omega|},\qquad \int_{B_1}|\nabla u|^2\le(1+\delta)j^2,
\]
where
\begin{equation}
1+\delta:=d\,\VFK(\Omega)^{2/d}\,w^{1/d}\Big(\frac{1-w}{d-1}\Big)^{(d-1)/d}\ge1.
\end{equation}
In particular $w\,(\frac{1-w}{d-1})^{d-1}\ge d^{-d}\VFK(\Omega)^{-2}$; for $d=2$ this reads $w(1-w)\ge(4\VFK^2)^{-1}$.

**Proof.** 
Choose coordinates with first axis $e$ and let $D:=\operatorname{diag}(\alpha,\beta,\dots,\beta)$ with $\alpha\beta^{d-1}=1$. The function $\psi:=\varphi_1\circ D$ lives on $D^{-1}\Omega$, which has the same volume, has the same $L^1$ and $L^2$ norms as $\varphi_1$, and has Dirichlet energy $\lambda_1(\alpha^2w+\beta^2(1-w))$. Weighted AM--GM minimizes this over $\alpha\beta^{d-1}=1$ to $\lambda_1\,d\,w^{1/d}(\frac{1-w}{d-1})^{(d-1)/d}$. Let $\psi^*$ be the Schwarz rearrangement of $\psi$ on the ball $B_{r}$ with $\omega_dr^d=|\Omega|$, and set $u(y):=r^{d/2}\psi^*(ry)$. Rearrangement preserves the $L^1$ and $L^2$ norms and does not increase the energy, and $r^2\lambda_1=j^2\VFK^{2/d}$, which gives the three relations. Finally $\int_{B_1}|\nabla u|^2\ge j^2$ gives $\delta\ge0$.

The lower bound on $\int_{B_1}u$ for a low-energy radial $u$ is governed by the resolvent of the radial Dirichlet Laplacian at the constant function, which is explicit. The reason is that minimizing $\int_{B_1}u$ over $\|u\|_2=1$ with energy at most $(1+\delta)j^2$ is a quadratic program in the eigen-coefficients $c_n$ of $u$, whose Lagrange stationary point has $c_n$ proportional to $a_n/(r_n-\gamma)$, that is, $u$ proportional to $(-\Delta-\kappa^2)^{-1}\mathbf 1_{B_1}$. The two Cauchy--Schwarz steps in the proof below are the matching dual certificate, so the bound reduces to the closed-form Bessel ratio in~(eq:resolvent) without truncating the eigenfunction series.

**Proposition.** 
Let $\{E_n\}_{n\ge1}$ be the $L^2$-orthonormal radial Dirichlet eigenfunctions of $-\Delta$ on $B_1$, with $E_1>0$ and eigenvalues $j_{\nu,n}^2$, and put $r_n:=j_{\nu,n}^2/j^2$ and $a_n:=\omega_d^{-1/2}\int_{B_1}E_n$, so that $\sum_na_n^2=1$. For $\kappa>0$ with $\kappa\notin\{j_{\nu,n}\}$ and $\gamma:=(\kappa/j)^2$,
\begin{equation}
\sum_{n=1}^\infty\frac{a_n^2}{r_n-\gamma}=\frac1\gamma\,\frac{J_{\nu+2}(\kappa)}{J_\nu(\kappa)}.
\end{equation}
Consequently, if $u\ge0$ is radial in $H^1_0(B_1)$ with $\|u\|_2=1$ and $\int_{B_1}|\nabla u|^2\le(1+\delta)j^2$ for some $\delta\ge0$, then for every $\kappa\in(j\sqrt{1+\delta},\,\min(j_{\nu,2},j_{\nu+2,1}))$,
\begin{equation}
\frac{(\int_{B_1}u)^2}{\omega_d}\ge\frac{\gamma-1-\delta}{\gamma}\Big(-\frac{J_{\nu+2}(\kappa)}{J_\nu(\kappa)}\Big)>0.
\end{equation}

**Proof.** 
Radial solutions of $-\Delta\phi=\lambda\phi$ regular at $0$ are multiples of $|x|^{-\nu}J_\nu(\sqrt\lambda|x|)$, so the radial Dirichlet spectrum is $\{j_{\nu,n}^2\}$. The function $v_\kappa(x):=\kappa^{-2}\big(|x|^{-\nu}J_\nu(\kappa|x|)/J_\nu(\kappa)-1\big)$ lies in $H^1_0(B_1)$ and solves $(-\Delta-\kappa^2)v_\kappa=1$. Hence $(j_{\nu,n}^2-\kappa^2)\langle v_\kappa,E_n\rangle=\omega_d^{1/2}a_n$. Pairing $v_\kappa$ with $\omega_d^{-1/2}\mathbf 1_{B_1}$ in polar coordinates, using $\int_0^1r^{\nu+1}J_\nu(\kappa r)\,dr=J_{\nu+1}(\kappa)/\kappa$ and $\frac d\kappa J_{\nu+1}(\kappa)=J_\nu(\kappa)+J_{\nu+2}(\kappa)$, gives~(eq:resolvent).

For the lower bound put $A:=\gamma-1>0$, $B:=\gamma-1-\delta>0$ and $S:=\sum_{n\ge2}a_n^2/(r_n-\gamma)>0$. On the stated range of $\kappa$ we have $J_\nu(\kappa)<0<J_{\nu+2}(\kappa)$, so~(eq:resolvent) gives
\[
Q_0:=a_1^2-AS=\frac A\gamma\Big(-\frac{J_{\nu+2}(\kappa)}{J_\nu(\kappa)}\Big)>0.
\]
Expand $u=\sum_nc_nE_n$ with $c_1>0$, $\sum c_n^2=1$ and $\sum r_nc_n^2\le1+\delta$. Then $\sum_{n\ge2}(r_n-\gamma)c_n^2\le Ac_1^2-B$, so Cauchy--Schwarz gives $|\sum_{n\ge2}c_na_n|\le\sqrt{S(Ac_1^2-B)}$. A second, two-term Cauchy--Schwarz inequality gives
\[
\sqrt{S(Ac_1^2-B)}+\sqrt{(Q_0/A)\,B}\le\sqrt{(S+Q_0/A)\,Ac_1^2}=a_1c_1.
\]
Therefore $\omega_d^{-1/2}\int_{B_1}u=a_1c_1+\sum_{n\ge2}c_na_n\ge\sqrt{Q_0B/A}$, and squaring gives~(eq:L1lower).

Combining Lemmas~(lem:varL1) and~(lem:PS) with Proposition~(prop:resolvent) eliminates the unknown fraction $w_e$, leaving a variance bound that depends on $\Omega$ only through $\VFK$.

**Corollary.** 
Let $\Omega\subset\R^d$ be a nonempty bounded connected open set and $V:=\VFK(\Omega)$. For every $\kappa\in(jV^{1/d},\,\min(j_{\nu,2},j_{\nu+2,1}))$,
\begin{equation}
\theta_{\min}(\Omega)\ge\Big(1-\Big(\frac{j}{\kappa}\Big)^{2d}V^2\Big)\Big(-\frac{J_{\nu+2}(\kappa)}{J_\nu(\kappa)}\Big).
\end{equation}

**Proof.** 
Fix $e$, write $w:=w_e(\Omega)$ and $\gamma:=(\kappa/j)^2>V^{2/d}$. Unweighted AM--GM in~(eq:delta) gives $1+\delta\le V^{2/d}<\gamma$, so Proposition~(prop:resolvent) applies to the function $u$ of Lemma~(lem:PS). Weighted AM--GM, $d\,X^{1/d}Y^{(d-1)/d}\le X+(d-1)Y$ with $X:=V^2\gamma^{1-d}w$ and $Y:=\gamma(1-w)/(d-1)$, gives
\[
1+\delta\le\frac{V^2}{\gamma^{d-1}}\,w+\gamma(1-w)=\gamma-\Big(\gamma-\frac{V^2}{\gamma^{d-1}}\Big)w,
\]
that is, $(\gamma-1-\delta)/(\gamma w)\ge1-V^2\gamma^{-d}$. By Lemma~(lem:varL1), Lemma~(lem:PS) and~(eq:L1lower),
\[
\lambda_1\Var_\Omega(x\cdot e)\ge\frac{1}{w}\cdot\frac{(\int_{B_1}u)^2}{\omega_d}\ge\frac{\gamma-1-\delta}{\gamma w}\Big(-\frac{J_{\nu+2}(\kappa)}{J_\nu(\kappa)}\Big),
\]
and minimizing over $e$ gives~(eq:variance).

## Counting Neumann levels and the dimensions \texorpdfstring{$d\ge4$
{d >= 4}}

Kr\"oger's bound counts plane waves $e^{i\zeta\cdot x}$ with $\zeta$ in a full $d$-dimensional ball, and its constant $\PhiKr(d)$ falls below $d$ for $d\le11$. When $\Omega$ is thin in a direction $e_1$, plane waves that do not oscillate along $e_1$ cost no energy in that direction, and the thinness controls $\int F^2$ for the fiber-length function $F$. This yields the equatorial bound of Theorem~(thm:count)(it:eq), whose constant $\Ceq(d)$ exceeds $\PhiKr(d)$.

**Theorem.** 
Let $d\ge2$, let $\Omega\subset\R^d$ be a nonempty bounded open set, and let $s>0$.

-  *Equatorial bound.* For every $e_1\in S^{d-1}$, with $\theta_s:=s\Var_\Omega(x\cdot e_1)$, and every bounded radial weight $h\ge0$ on $D^{d-1}_1$ with $T_{d-1}(h)>0$,
\[
\NN(\Omega,s)>\cHS(d-1,h)\,\frac{\omega_{d-1}}{(2\pi)^{d-1}\sqrt{12\,\theta_s}}\,|\Omega|\,s^{d/2}.
\]
In particular, if $c\in(0,1]$ and $\lambda_1(\Omega)\Var_\Omega(x\cdot e_1)\le1/c$, then
\begin{equation}
\NN\big(\Omega,c\lambda_1(\Omega)\big)>c^{d/2}\,\cHS(d-1,h)\,\Ceq(d)\,\VFK(\Omega).
\end{equation}

-  *Strict Kr\"oger bound.* For every $c>0$,
\begin{equation}
\NN(\Omega,s)>\frac2{d+2}\,\frac{\omega_d|\Omega|}{(2\pi)^d}\,s^{d/2},\qquad \NN\big(\Omega,c\lambda_1(\Omega)\big)>c^{d/2}\,\PhiKr(d)\,\VFK(\Omega).
\end{equation}

**Proof.** 
*Part~(it:eq*: the fiber estimate.) Write $x=(t,x')\in\R\times\R^{d-1}$ with $e_1$ the first axis and let $F(x')$ be the length of the fiber $\{t:(t,x')\in\Omega\}$, so $\int F=|\Omega|$. With $\bar t:=\bar x_\Omega\cdot e_1$, a centered interval minimizes $\int(t-\bar t)^2dt$ among sets of given length, so each fiber contributes at least $F(x')^3/12$. Integrating gives $\frac1{12}\int F^3\le|\Omega|\Var_\Omega(x\cdot e_1)=\theta_s|\Omega|/s$, and Cauchy--Schwarz with $F^2=F^{1/2}F^{3/2}$ gives
\begin{equation}
\int_{\R^{d-1}}F(x')^2\,dx'\le|\Omega|\sqrt{12\,\theta_s/s}.
\end{equation}

*The trial space.* Put $R:=\sqrt s$ and define $T:L^2(D^{d-1}_1)\to H^1(\Omega;\C)$ by $(Tf)(t,x'):=\int_{D^{d-1}_1}\sqrt{h(|u|)}\,e^{iRu\cdot x'}f(u)\,du$. By Fubini, $-a_s(Tf,Tg)=s\langle\mathcal Kf,g\rangle$, where $\mathcal K$ is the self-adjoint trace-class operator on $L^2(D^{d-1}_1)$ with kernel
\[
\mathcal K(v,u)=\sqrt{h(|v|)h(|u|)}\,(1-u\cdot v)\,\widehat F(R(v-u)),\qquad \widehat F(\zeta'):=\int_{\R^{d-1}}F(x')e^{-i\zeta'\cdot x'}dx'.
\]
Its trace is $\Tr\mathcal K=|\Omega|\,\omega_{d-1}T_{d-1}(h)>0$. Substituting $z=v-u$ gives $\Tr(\mathcal K^2)=\omega_{d-1}\int_{\R^{d-1}}\Phi_{d-1,h}(|z|)\,|\widehat F(Rz)|^2\,dz$. Since $\Phi_{d-1,h}(|z|)=0$ for $|z|\ge2$ while $\widehat F$ is a nonzero entire function, with $M_h:=\sup_{[0,2]}\Phi_{d-1,h}$ we get the strict inequality
\[
\Tr(\mathcal K^2)<\omega_{d-1}M_h\int|\widehat F(Rz)|^2dz=\omega_{d-1}M_h\frac{(2\pi)^{d-1}}{R^{d-1}}\int F^2\le\omega_{d-1}M_h\frac{(2\pi)^{d-1}}{s^{d/2}}|\Omega|\sqrt{12\,\theta_s},
\]
using Plancherel and~(eq:F2).

*Counting.* Let $\gamma_1,\dots,\gamma_k>0$ be the positive eigenvalues of $\mathcal K$ with eigenvectors $f_1,\dots,f_k$. Then $a_s<0$ on $E:=T(\operatorname{span}\{f_i\})\setminus\{0\}$, a $k$-dimensional space. On $\Ran P([s,\infty))\cap H^1$ one has $\int|\nabla u|^2\ge s\|u\|^2$, so $P([0,s))$ is injective on $E$ and $\NN(\Omega,s)\ge k$. Finally $\Tr\mathcal K\le\sum\gamma_i\le\sqrt{k\,\Tr(\mathcal K^2)}$, so $k\ge(\Tr\mathcal K)^2/\Tr(\mathcal K^2)$, which gives the first claim. For~(eq:eqcount) take $s=c\lambda_1$, so $\theta_s\le1$, and use~(eq:constants).

*Part~(it:kr*.) We may assume $k:=\NN(\Omega,s)<\infty$. Then $\Ran P([0,s))$ is a $k$-dimensional invariant subspace in $\Dom(-\Delta_{\mathcal N})$ with an orthonormal eigenbasis $\psi_1,\dots,\psi_k$, eigenvalues $0=\mu_1\le\dots\le\mu_k<s$, and $\psi_1=|\Omega|^{-1/2}\mathbf 1_\Omega$. For $\zeta\in\R^d$ put $e_\zeta(x):=e^{i\zeta\cdot x}$ and let $r_\zeta:=e_\zeta-\sum_\ell\langle e_\zeta,\psi_\ell\rangle\psi_\ell\in\Ran P([s,\infty))$. Writing $\widetilde\psi_\ell$ for the zero extension of $\psi_\ell$, the spectral theorem and $\langle\nabla e_\zeta,\nabla\psi_\ell\rangle=\mu_\ell\langle e_\zeta,\psi_\ell\rangle$ give
\[
s\Big(|\Omega|-\sum_{\ell=1}^k|\widehat{\widetilde\psi_\ell}(\zeta)|^2\Big)=s\|r_\zeta\|^2\le\|\nabla r_\zeta\|^2=|\zeta|^2|\Omega|-\sum_{\ell=1}^k\mu_\ell|\widehat{\widetilde\psi_\ell}(\zeta)|^2\le|\zeta|^2|\Omega|.
\]
Integrate $\sum_\ell|\widehat{\widetilde\psi_\ell}|^2\ge|\Omega|(1-|\zeta|^2/s)$ over $|\zeta|\le\sqrt s$ and apply Plancherel. Since $\widehat{\mathbf 1_\Omega}$ is nonzero entire, $\widehat{\widetilde\psi_1}$ has positive mass outside this ball, which makes the resulting inequality strict: $(2\pi)^dk>|\Omega|\int_{|\zeta|\le\sqrt s}(1-|\zeta|^2/s)\,d\zeta=\frac2{d+2}\omega_d|\Omega|s^{d/2}$.

The constants $\cHS$ and the Bessel zeros entering~(eq:eqcount) and~(eq:krcount) are bounded by elementary means. For $a\in(0,1]$ write $h_a:=\mathbf 1_{[0,a]}$ and $h_1\equiv1$. For $m\ge4$ the full weight $h_1$ suffices. For $m=3$ (that is, $d=4$) it does not: $\cHS(3,h_1)\approx0.556$, and~(eq:eqcount) at $\VFK=\frac{51}{40}$ would then give only $\NN>3.64$. Removing the boundary shell $\frac9{10}<|u|\le1$, where the gain $1-|u|^2$ is small but the overlaps still inflate $\Phi_{3,h}$, raises $\cHS$ above $0.612$ and pushes the count past $4$.

**Lemma.** 
For $m\ge2$ and $a\in(0,1]$ one has $T_m(h_a)=a^m(1-\frac m{m+2}a^2)$, and for $t\in[0,2a]$, $\Phi_{m,h_a}(t)=\frac{2\omega_{m-1}}{\omega_m}\mathcal J_{m,a}(t)$, where
\begin{equation}
\begin{aligned}
\mathcal J_{m,a}(t):=\int_{t/2}^a(a^2-z^2)^{\frac{m-1}2}\Big[&\frac{8(a^2-z^2)^2}{(m+1)(m+3)}\\
&+\frac{4(a^2-z^2)(1-a^2+tz)}{m+1}+(1-a^2+tz)^2\Big]dz.
\end{aligned}
\end{equation}
Consequently:

-  $T_3(h_{9/10})=0.374706$, $\sup_{[0,9/5]}\Phi_{3,h_{9/10}}<0.2294$, and $\cHS(3,h_{9/10})>0.6120$;

-  $T_4(h_1)=\frac13$, $\sup_{[0,2]}\Phi_{4,h_1}<0.2405$, and $\cHS(4,h_1)>0.4619$;

-  $\mathcal J_{m,1}\le\mathcal J_{5,1}<\frac{34}{375}$ on $[0,2]$ for all $m\ge5$, and
\begin{equation}
\cHS(m,h_1)>\frac{375}{34}\sqrt{\frac{\pi}{2(m+1)}}\,\frac{4}{(m+2)^2}\qquad(m\ge5);
\end{equation}

-  the first Bessel zeros satisfy
\begin{equation}
\begin{aligned}
j_{d/2-1,1}^2&>\frac{(d-1)(20d+293)}{80}\qquad(d\ge4),\\
j_{d/2-1,1}^2&\ge\frac{(d-2)(d+18)}4\qquad(d\ge6),
\end{aligned}
\end{equation}
and $j_{5,1}^2>76$.

**Proof.** 
*The lens formula.* Put $u=x-\frac t2e_1$, so $u+te_1=x+\frac t2e_1$. With $z:=|x_1|+\frac t2\in[\frac t2,a]$, $S:=a^2-z^2$ and $B:=1-a^2+tz$, the lens $\{|u|\le a,\,|u+te_1|\le a\}$ is $\{|x_1|\le a-\frac t2,\ |x'|^2\le S\}$, and $1-u\cdot(u+te_1)=(S-|x'|^2)+B$. Integrating $(S-|x'|^2+B)^2$ over the $(m-1)$-ball of radius $\sqrt S$ by Beta integrals gives~(eq:Jma).

*Part~(it:m3*.) Here $\frac{2\omega_2}{\omega_3}=\frac32$ and expanding gives
\[
\Phi_{3,h_{9/10}}(t)=\tfrac{15777747}{70000000}-\tfrac{87723}{4000000}t+\tfrac{59049}{500000}t^2-\tfrac{18917}{160000}t^3-\tfrac{21}{1600}t^5+\tfrac{27}{4480}t^7.
\]
On $[0,\frac75]$ the last two terms equal $-\frac{3t^5}{4480}(\frac{98}5-9t^2)\le0$, leaving a cubic whose positive local maximum is $0.2293899\ldots$. On $[\frac75,\frac95]$ the concave quadratic $q(\tau):=\frac{21}{1000}+\frac{21}{1600}\tau-\frac{27}{4480}\tau^2$ in $\tau=t^2$ is positive at $\tau=0$ and at $\tau=\frac{81}{25}$ (where it equals $\frac{723}{2800000}$), so $-\frac{21}{1000}t^3-\frac{21}{1600}t^5+\frac{27}{4480}t^7\le0$. The remaining cubic decreases on this interval from $0.15936\ldots$. Hence $\cHS(3,h_{9/10})>0.374706^2/0.2294>0.6120$.

*Part~(it:m4*.) Here $\frac{2\omega_3}{\omega_4}=\frac{16}{3\pi}$. The bound $(1-z^2)^{3/2}\le(1-z^2)(1-\frac{z^2}2)$ gives
\[
\mathcal J_{4,1}(t)\le\tfrac{1088}{11025}+\tfrac{t}{420}+\tfrac{11t^2}{105}-\tfrac{t^3}{15}-\tfrac{283t^5}{16800}+\tfrac{55t^7}{9408}-\tfrac{25t^9}{64512}.
\]
For $\tau=t^2\in[0,4]$ the quadratic $r(\tau):=\frac{283}{16800}-\frac{55}{9408}\tau+\frac{25}{64512}\tau^2$ is decreasing, and
\[
\frac1{600}+4r(4)=\frac1{600}-\frac{239}{176400}=\frac{11}{35280}>0.
\]
Hence $\mathcal J_{4,1}(t)\le\frac{1088}{11025}+\frac t{420}+\frac{11t^2}{105}-\frac{13t^3}{200}$, whose maximum on $t\ge0$, multiplied by $\frac{16}{3\pi}$, is $0.240341\ldots$ (attained near $t\approx1.0857$), and at most $0.2404$ using~(eq:pi). Thus $\cHS(4,h_1)>\frac{1/9}{0.2405}>0.4619$.

*Part~(it:m5*.) At $m=5$, $\frac{2\omega_4}{\omega_5}=\frac{15}8$, and direct integration gives
\[
\Phi_{5,h_1}(t)=\frac8{63}+\frac{t^2}7-\frac{5t^3}{48}-\frac{t^5(3-t^2)(168-25t^2)}{16128}.
\]
On $[0,\sqrt3]$ the last term is nonpositive, and the cubic part is at most
\[
\frac8{63}+\frac17\Big(\frac{32}{35}\Big)^2-\frac5{48}\Big(\frac{32}{35}\Big)^3<\frac{17}{100}.
\]

On $[\sqrt3,2]$ we have $t\ge\frac{17}{10}$ and $t^2(t^2-3)(168-25t^2)\le4\cdot1\cdot93=372$, which leaves $\frac8{63}+\frac{t^2}7-\frac{109}{1344}t^3$; this decreases on $[\frac{17}{10},2]$ from $\frac{570089}{4032000}<\frac{17}{100}$. Hence $\mathcal J_{5,1}=\frac8{15}\Phi_{5,h_1}<\frac{34}{375}$. Each of $(1-z^2)^{(m-1)/2}$, $\frac8{(m+1)(m+3)}$ and $\frac4{m+1}$ decreases in $m$, so $\mathcal J_{m,1}\le\mathcal J_{5,1}$ for $m\ge5$. Finally $I_p:=\int_0^1(1-w^2)^pdw$ satisfies $I_{(m-1)/2}=\frac{\omega_m}{2\omega_{m-1}}$, $I_{(m-1)/2}>I_{m/2}$ and $I_{(m-1)/2}I_{m/2}=\frac\pi{2(m+1)}$. Hence $\frac{2\omega_{m-1}}{\omega_m}<\sqrt{2(m+1)/\pi}$, and with $T_m(h_1)=\frac2{m+2}$ this gives~(eq:cHSm).

*Part~(it:barta*.) By Barta's inequality, $j_{d/2-1,1}^2=\lambda_1(B_1)\ge\inf_{B_1}(-\Delta v/v)$ for every positive $v\in C^2(B_1)$, and $j_{d/2-1,1}^2>\Lambda$ whenever $-\Delta v/v>\Lambda$ pointwise on $B_1$. Put $\varsigma:=|x|^2$, $y:=1-\varsigma\in(0,1]$ and $v:=y\,e^{-\beta\varsigma-\gamma\varsigma^2}$. Using $\Delta f(|x|^2)=4\varsigma f''(\varsigma)+2df'(\varsigma)$, for $\gamma=0$ one finds
\[
\frac{-\Delta v}{v}=\frac{2(d-4\beta)}y+4\beta^2y+2\beta(d+4-2\beta).
\]
For $d\ge4$ take $4\beta=d-1$; AM--GM in $y$ and $4\sqrt2>\frac{113}{20}$ give
\[
\frac{-\Delta v}{v}\ge(d-1)\sqrt2+\frac{(d-1)(d+9)}4>\frac{(d-1)(20d+293)}{80}.
\] For $d\ge6$ take $4\beta=d-2$, which gives $-\Delta v/v\ge2(d-2)+\frac{(d-2)(d+10)}4=\frac{(d-2)(d+18)}4$. At $d=12$, $\beta=\frac{11}5$ and $\gamma=\frac3{10}$ give the exact identity
\[
\frac{-\Delta v}{v}-76=\frac4{25y}\Big[(3y^2-2y+1)^2+9(1-y)(3y-1)^2+y\Big]>0\qquad(y\in(0,1]),
\]
so $j_{5,1}^2>76$.

**Proof (Proof of Theorem~(thm:main) for $d\ge4$).** 
Take $\Omega$ connected and put $c_0:=\frac{199}{200}$. For $4\le d\le11$: if $\theta_{\min}(\Omega)\ge1/c_0$, Lemma~(lem:affine) gives $\mu_{d+1}\le c_0\lambda_1$. Otherwise choose $e_1$ attaining $\theta_{\min}$; then $\lambda_1\Var_\Omega(x\cdot e_1)<1/c_0$, so~(eq:eqcount) applies with $c=c_0$.

*Dimension $4$.* Alternating series give $3.831<j_{1,1}<3.832$. By~(eq:barta), $j_{3,1}^2\ge39>(\frac92)^2$, and the classical spacing $j_{\nu,2}-j_{\nu,1}>\pi$ for $\nu>\frac12$ (Sturm comparison) gives $j_{1,2}>j_{1,1}+\pi>\frac92$, so $\kappa:=\frac92$ is admissible in Corollary~(cor:variance) whenever $\VFK\le\frac{51}{40}$. Truncating the alternating series of $J_3(\frac92)>0$ and $J_1(\frac92)<0$ after the term of index $m=7$, (eq:variance) then gives $\theta_{\min}>1.0115>\frac{200}{199}$, a contradiction. Hence $\VFK>\frac{51}{40}$, and~(eq:eqcount) with $h=h_{9/10}$ and Lemma~(lem:hs)(it:m3) give
\[
\NN\big(\Omega,c_0\lambda_1\big)>c_0^2\cdot0.6120\cdot\frac{3.831^4}{24\sqrt3}\cdot\frac{51}{40}>4.002>4.
\]

*Dimension $5$.* Here
\[
\begin{aligned}
J_{3/2}(x)&=\sqrt{\tfrac2{\pi x}}\,\Big(\frac{\sin x}x-\cos x\Big),\\
J_{7/2}(x)&=\sqrt{\tfrac2{\pi x}}\,\Big[\Big(\frac{15}{x^3}-\frac6x\Big)\sin x-\Big(\frac{15}{x^2}-1\Big)\cos x\Big].
\end{aligned}
\]
By~(eq:pi), $\tau:=\frac{3\pi}2-\frac92\in(0.2118,0.2132)$, and
\[
\frac{\sin(9/2)}{9/2}-\cos\frac92=-\frac{\cos\tau}{4.5}+\sin\tau<-\frac{1-\tau^2/2}{4.5}+\tau<0,
\]
while~(eq:barta) gives $j_{3/2,1}^2>\frac{393}{20}$; hence $\sqrt{393/20}<j_{3/2,1}<\frac92$ and the same spacing gives $j_{3/2,2}>j_{3/2,1}+\pi>\frac{5\pi}3$. Also $j_{7/2,1}^2\ge\frac{189}4>(\frac{5\pi}3)^2$. At $\kappa:=\frac{5\pi}3$,
\[
-\frac{J_{7/2}(\kappa)}{J_{3/2}(\kappa)}=\frac{(6\kappa^2-15)\sqrt3+\kappa(\kappa^2-15)}{\kappa^2(\kappa+\sqrt3)},
\]
and Corollary~(cor:variance) with~(eq:pi) gives $\theta_{\min}>1.0144>\frac{200}{199}$ whenever $\VFK\le\frac{27}{20}$. Hence $\VFK>\frac{27}{20}$, and~(eq:eqcount) with $h=h_1$ and Lemma~(lem:hs)(it:m4) give
\[
\NN\big(\Omega,c_0\lambda_1\big)>c_0^{5/2}\cdot0.4619\cdot\frac{(393/20)^{5/2}}{120\sqrt3}\cdot\frac{27}{20}>5.071>5.
\]

*Dimensions $6$ to $11$.* Here no volume excess is needed. With $\VFK\ge1$, (eq:cHSm) at $m=d-1$, and $j^2\ge L_d:=\max\big(\frac{(d-1)(20d+293)}{80},\frac{(d-2)(d+18)}4\big)$, (eq:eqcount) gives
\[
\NN(\Omega,c_0\lambda_1)>c_0^{d/2}\,\frac{375}{34}\sqrt{\frac\pi{2d}}\,\frac{4}{(d+1)^2}\,\frac{L_d^{d/2}}{\sqrt3\,d!},
\]
which, using~(eq:pi), exceeds $6.25$, $7.17$, $8.36$, $9.86$, $12.34$, $15.56$ for $d=6,\dots,11$, each larger than $d$.

*Dimensions $d\ge12$.* Here~(eq:krcount) applies with no variance split; it suffices to show $c_0^{d/2}\PhiKr(d)>d$. At $d=12$, $j_{5,1}^2>76$ gives
\[
\frac{c_0^6\PhiKr(12)}{12}>\frac{(199/200)^6\,76^6}{12\cdot14\cdot2^{11}\cdot(6!)^2}>1.048.
\] For $d\ge13$, (eq:barta) bounds $c_0^{d/2}\PhiKr(d)/d$ below by
\[
\Psi(d):=\frac{c_0^{d/2}\big((d-2)(d+18)/4\big)^{d/2}}{d(d+2)\,2^{d-1}\,\Gamma(\frac d2+1)^2}.
\]
Direct evaluation gives $\Psi(13)>1.226$ (using $\Gamma(\frac{15}2)^2=(13!!/2^7)^2\pi$ and~(eq:pi)) and $\Psi(14)>1.556$. We induct in steps of two, using
\[
\frac{\Psi(d+2)}{\Psi(d)}=c_0\,\frac{d^2(d+20)}{4(d+4)(d+2)^2}\Big(\frac{d}{d-2}\Big)^{d/2}\Big(\frac{d+20}{d+18}\Big)^{d/2}.
\]
The prefactor exceeds $\frac14$, since $d^2(d+20)-(d+4)(d+2)^2=12d^2-20d-16>0$. Next, $-\ln(1-u)>u$ on $(0,1)$ gives $\frac d2\ln\frac d{d-2}>1$. Finally, $\ln(1+u)>u-\frac{u^2}2$ with $u=\frac2{d+18}$ gives $\frac d2\ln\frac{d+20}{d+18}>\frac{d(d+17)}{(d+18)^2}$, which increases in $d$ and is at least $\frac{390}{961}>\frac25$ for $d\ge13$. Hence, for every $d\ge13$,
\[
\frac{\Psi(d+2)}{\Psi(d)}>\frac{199}{800}\,e^{7/5}>1.008.
\]
Thus $\PhiKr(d)>c_0^{-d/2}d$ for every $d\ge12$. Applying~(eq:krcount) at $c_*:=(d/(\PhiKr(d)\VFK))^{2/d}\le c_d$ gives $\NN(\Omega,c_*\lambda_1)>d$, hence $\mu_{d+1}/\lambda_1<c_*\le c_d<c_0$, which is~(eq:main-large).

*Asymptotics.* Stirling's formula $\ln\Gamma(\frac d2+1)=\frac d2\ln\frac d2-\frac d2+O(\ln d)$, combined with~(eq:barta), gives $\ln c_d\le2\ln2-2+O(\frac{\ln d}d)$, that is, $\limsup c_d\le4/e^2$.

## Spherical folding and dimension three

In $d=3$ the equatorial constant is too small to beat $3$ at moderate volume excess, so the large-volume regime needs a bound on $\mu_4$ that improves as $\VFK$ grows. A Szeg\H{o}--Weinberger-type bound~\cite{Wei56} with the volume of *four* balls has exactly this form. Bucur and Henrot~\cite{BH19} proved the corresponding two-ball bound on $\mu_3$ by folding the sphere once; we fold twice. The construction transplants $\Omega$ to a small cap of $S^d$, where folding maps are available, and lets the cap shrink.

**Theorem.** 
For every $d\ge2$ and every nonempty bounded open set $\Omega\subset\R^d$,
\[
\mu_3(\Omega)\Big(\frac{|\Omega|}{\omega_d}\Big)^{2/d}\le2^{2/d}(p'_{d,1})^2,\qquad \mu_4(\Omega)\Big(\frac{|\Omega|}{\omega_d}\Big)^{2/d}\le4^{2/d}(p'_{d,1})^2.
\]

The first inequality is the Bucur--Henrot theorem~\cite{BH19}; the argument below recovers it without compactness or boundary regularity, with one fold instead of two.

**Proof.** 
We prove the bound for $\mu_4$; the bound for $\mu_3$ follows by dropping the second fold.

*Folding maps and their symmetry.* For $a\in S^d\subset\R^{d+1}$ let $a^\pm:=\{v:\pm v\cdot a>0\}$, $a^\perp:=\{v:v\cdot a=0\}$ and $R_a(v):=v-2(v\cdot a)a$. The fold $F_a:S^d\to a^-\cup a^\perp$ equals $R_a$ on $a^+$ and the identity elsewhere; it is $1$-Lipschitz and $F_{-a}=R_a\circ F_a$. For $(a_1,a_2)\in(S^d)^2$ put $\Phi_{a_1,a_2}:=F_{a_2}\circ F_{a_1}$, which is $1$-Lipschitz, an isometry almost everywhere, at most $4$-to-$1$, and takes values in $a_2^-\cup a_2^\perp$. From $(R_{a_1}y)\cdot(R_{a_1}a_2)=y\cdot a_2$ and $R_{R_{a_1}a_2}R_{a_1}=R_{a_1}R_{a_2}$ we get $\Phi_{a_1,-a_2}=R_{a_2}\circ\Phi_{a_1,a_2}$ and $\Phi_{-a_1,R_{a_1}a_2}=R_{a_1}\circ\Phi_{a_1,a_2}$. Hence the involutions
\[
S_1(a_1,a_2,z):=(-a_1,R_{a_1}a_2,R_{a_1}z),\qquad S_2(a_1,a_2,z):=(a_1,-a_2,R_{a_2}z)
\]
of $(S^d)^3$ commute, generate a free $(\mathbb Z_2)^2$-action, and preserve $a_2\cdot z$. This quotient is what makes a parity count possible: the model point-mass problem below has $12$ zeros, an even number, so a mod-$2$ count on $(S^d)^3$ itself detects nothing, whereas the order-$4$ group of sign and reflection symmetries of the two folds acts freely on these zeros and leaves $3$ orbits, an odd number. Let $g:[-1,1]\to(0,\infty)$ be continuous and even, smooth on $(\cos r_0,1]$ for some $r_0\in(0,\pi/4)$, and for $\sigma\in L^1(S^d)$ put
\[
V_\sigma(a_1,a_2,z):=\int_{S^d}\sigma(v)\,g\big(z\cdot\Phi_{a_1,a_2}(v)\big)\,\pi_z\big(\Phi_{a_1,a_2}(v)\big)\,dv\in T_zS^d,\qquad \pi_z(w):=w-(w\cdot z)z,
\]
and write $\Phi:=\Phi_{a_1,a_2}$ when the parameters are fixed.
Then $V_\sigma\circ S_k=R_{a_k}V_\sigma$ for $k=1,2$, so, with $\operatorname{pr}_3:(S^d)^3\to S^d$ the projection to the third factor, the action lifts to the rank-$3d$ bundle $\widetilde E:=\operatorname{pr}_3^*(TS^d)^{\oplus3}$ by $\hat S_k(a_1,a_2,z;w):=(S_k(a_1,a_2,z);R_{a_k}w)$.

*A balanced configuration exists.* We claim that for all $\varrho,\sigma_1,\sigma_2\in L^1(S^d)$ with $\varrho\ge0$ and $\int\varrho>0$ there is $(a_1,a_2,z)$ with $a_2\cdot z<0$ and $V_\varrho=V_{\sigma_1}=V_{\sigma_2}=0$. Fix three points $p_0,p_1,p_2$ in the cap $B_{S^d}(e_{d+1},0.1)$ with distinct pairwise distances, and consider on $K:=\{(a_1,a_2,z):a_2\cdot z\le0\}$ the point-mass system $\Phi_{a_1,a_2}(p_k)\in\{z,-z\}$ for $k=0,1,2$.

If $a_2\cdot z=0$, then $\pm z\in a_2^\perp$, so $q_k:=F_{a_1}(p_k)\in\{z,-z\}$. By pigeonhole $q_i=q_k$ for some $i\ne k$, which forces $a_1=\pm(p_k-p_i)/|p_k-p_i|$; distinct distances then give $q_l=-q_i$ for the third index $l$. This is impossible because $a_1^\perp$ meets the cap, so $d_{S^d}(q_i,q_l)<0.6<\pi$.

If $a_2\cdot z<0$, then $-z\in a_2^+$, so $\Phi_{a_1,a_2}(p_k)=z$ for all $k$. Since $F_{a_2}$ is at most $2$-to-$1$, exactly one pair $q_i=q_k$ coincides, giving three pairs and two signs for $a_1$; distinct distances ensure $q_l\ne q_i$, and $F_{a_2}(q_i)=F_{a_2}(q_l)=z\in a_2^-$ determines $a_2=\pm(q_l-q_i)/|q_l-q_i|$ and $z\in\{q_i,q_l\}\cap a_2^-$. Thus the system has exactly $12$ solutions in $K$, forming $3$ free orbits, all with $a_2\cdot z\le-2\delta_0<0$ for some $\delta_0>0$ and with no $p_k$ on a folding hyperplane.

Let $\chi_{k,\eta}$ be the normalized indicator of $B_{S^d}(p_k,\eta)$ and $W^{(\eta)}:=(V_{\chi_{0,\eta}},V_{\chi_{1,\eta}},V_{\chi_{2,\eta}})$. As $\eta\to0$, all zeros of $W^{(\eta)}$ in $K$ cluster at the $12$ solutions. For small $\eta$ each cap $B_{S^d}(p_k,\eta)$ misses the folding hyperplanes near these solutions, so $\Phi_{a_1,a_2}$ restricts to an orthogonal map $Q_k(a_1,a_2)$ there, and the $O(d)$-symmetry of the cap gives $V_{\chi_{k,\eta}}=h_\eta(z\cdot Q_kp_k)\,\pi_z(Q_kp_k)$ with $h_\eta(1)=g(1)+O(\eta^2)>0$. Hence the $12$ solutions remain exact zeros.

At the representative with $p_0=z$, $R_{a_1}p_1=p_0$ and $R_{a_2}F_{a_1}(p_2)=p_0$, the derivative of $(\pi_z(p_0),\pi_z(R_{a_1}p_1),\pi_z(R_{a_2}F_{a_1}(p_2)))$ in $(\delta z,\delta a_1,\delta a_2)$ is block lower-triangular with diagonal blocks $-I$, $L_1$, $L_2$, where $L_1(v)=-2\pi_{p_0}((v\cdot p_1)a_1+c_1v)$ on $a_1^\perp$ and $c_1:=a_1\cdot p_1>0$.

If $L_1(v)=0$, then $(v\cdot p_1)a_1+c_1v=\lambda p_0$; dotting with $a_1$ (note $p_0\cdot a_1=-c_1$) gives $v\cdot p_1=-\lambda c_1$, hence $v=\lambda(p_0/c_1+a_1)$, and dotting with $p_1=p_0+2c_1a_1$ gives $\lambda(1-c_1^2)/c_1=-\lambda c_1$, so $\lambda=0$ and $v=0$. The same argument applies to $L_2$. By the inverse function theorem and compactness, for fixed small $\eta$ the map $W^{(\eta)}$ has exactly $12$ nondegenerate zeros in $K$.

Now put $\varrho_t:=(1-t)\varrho+t\chi_{0,\eta}$ and deform equivariantly by
\[
W_t:=\big(V_{\varrho_t},\,V_{(1-t)\sigma_1+t\chi_{1,\eta}},\,V_{(1-t)\sigma_2+t\chi_{2,\eta}}\big),\qquad t\in[0,1].
\] When $a_2\cdot z=0$ we have $a_2\in T_zS^d$, while $a_2\cdot\Phi_{a_1,a_2}(v)<0$ almost everywhere and $\varrho_t$ is nonnegative with positive mass; hence $a_2\cdot V_{\varrho_t}<0$. By compactness, $W_t\ne0$ on $\{-\delta_1\le a_2\cdot z\le0\}\times[0,1]$ for some $\delta_1\in(0,\delta_0)$.

On the compact $3d$-manifold with boundary $\overline M:=\{a_2\cdot z\le-\delta_1\}/(\mathbb Z_2)^2$, the deformation descends to a homotopy of sections of $\widetilde E/(\mathbb Z_2)^2$, nonvanishing on $\partial\overline M$, whose endpoint at $t=1$ has exactly $3$ transverse zeros. If $W_0$ had no zero, a transverse perturbation of the homotopy fixed near these $3$ zeros would have as zero set a compact $1$-manifold with $3$ boundary points, which is impossible. Hence $W_0$ vanishes at some point with $a_2\cdot z\le-\delta_1$, proving the claim.

*Transplantation and Weinberger's profile.* Let $\Omega\subset B(0,R_0)$, put
\[
M_4:=4^{2/d}(p'_{d,1})^2(\omega_d/|\Omega|)^{2/d},
\]
and suppose $\mu_4(\Omega)>M_4$; pick $\mu_*\in(M_4,\mu_4(\Omega))$. Then $\Ran P([0,\mu_*])$ has real dimension at most $3$ and contains $\mathbf 1_\Omega$, so it lies in the span of $1,u_1,u_2$ for some real $u_1,u_2\in L^2(\Omega)$, and every real $f\in H^1(\Omega)$ orthogonal to $1,u_1,u_2$ satisfies $\int|\nabla f|^2\ge\mu_*\int f^2$. For $\eps\in(0,\frac1{4R_0})$ let $\psi_\eps(x):=\exp_{e_{d+1}}(\eps x)$, whose Jacobian satisfies $\operatorname{Jac}\psi_\eps=\eps^d(1+O(\eps^2))$, and $\Omega_\eps:=\psi_\eps(\Omega)$. Choose $r_\eps\in(0,\frac\pi4)$ with $4|B_{S^d}(e_{d+1},r_\eps)|=|\Omega_\eps|$ and put $R:=r_\eps/\eps\to(|\Omega|/(4\omega_d))^{1/d}$.

Weinberger's profile is $G_R(r):=r^{1-d/2}J_{d/2}(p'_{d,1}r/R)$ on $[0,R]$, extended by the constant $G_R(R)$. It satisfies $G_R,G_R'>0$ on $(0,R)$, $G_R'(R)=0$ and $G_R''+\frac{d-1}rG_R'-\frac{d-1}{r^2}G_R=-\mu_{\mathrm{Euc}}G_R$ with $\mu_{\mathrm{Euc}}:=(p'_{d,1}/R)^2$.

Put $\mathcal G_\eps(\theta):=G_R(\tilde\theta/\eps)$ with $\tilde\theta:=\min(\theta,\pi-\theta)$, and $g_\eps(t):=\mathcal G_\eps(\arccos t)/\sqrt{1-t^2}$. Since $\theta\mapsto G_R(\theta/\eps)/\sin\theta$ is an even positive power series in $\theta$ on $[0,r_\eps)$, $g_\eps$ is admissible above with $r_0=r_\eps$.

Apply the claim to $\varrho_\eps:=(\operatorname{Jac}\psi_\eps\circ\psi_\eps^{-1})^{-1}\mathbf 1_{\Omega_\eps}$ and $\sigma_{k}:=(u_k\circ\psi_\eps^{-1})\varrho_\eps$, $k=1,2$. For an orthonormal basis $e_1,\dots,e_d$ of $T_zS^d$, the functions $f_i:=\big(g_\eps(z\cdot\Phi_{a_1,a_2})\,(\Phi_{a_1,a_2}\cdot e_i)\big)\circ\psi_\eps\in W^{1,\infty}(\Omega)$ are then orthogonal to $1,u_1,u_2$. Summing $\mu_*\int f_i^2\le\int|\nabla f_i|^2$ over $i$ and using that $D\Phi_{a_1,a_2}$ is orthogonal almost everywhere gives, with $\theta:=d_{S^d}(z,\Phi(v))$,
\[
\mu_*\int_{\Omega_\eps}\mathcal G_\eps(\theta)^2\,\varrho_\eps\,dv\le(1+C\eps^2)\,\eps^2\int_{\Omega_\eps}\Big[\mathcal G_\eps'(\theta)^2+\frac{d-1}{\sin^2\theta}\mathcal G_\eps(\theta)^2\Big]\varrho_\eps\,dv.
\]

*Mass displacement.* Put $b(r):=G_R'(r)^2+\frac{d-1}{r^2}G_R(r)^2$ on $(0,R]$. The profile equation gives $b'(r)=-2\mu_{\mathrm{Euc}}G_RG_R'-\frac{2(d-1)}r(G_R'-\frac{G_R}r)^2<0$. Hence the continuous function equal to $b(\tilde\theta/\eps)$ on $(0,r_\eps]$ and to $\frac{\sin^2r_\eps}{\sin^2\tilde\theta}b(R)$ on $[r_\eps,\frac\pi2]$ is decreasing, and since $\frac{\sin u}u$ decreases, it dominates the bracket above up to the factor $r_\eps^2/\sin^2r_\eps$; meanwhile $\mathcal G_\eps^2$ is nondecreasing in $\tilde\theta$.

For $t\le r_\eps$, antipodal symmetry gives $|(B_{S^d}(z,t)\cup B_{S^d}(-z,t))\cap a_2^-|=|B_{S^d}(z,t)|$, and since $\Phi$ is at most $4$-to-$1$ into $a_2^-\cup a_2^\perp$, $|\{v\in\Omega_\eps:\tilde\theta(\Phi(v))\le t\}|\le4|B_{S^d}(z,t)|$, with equality of total masses at $t=r_\eps$. Since $\eps^{d}\varrho_\eps=1+O(\eps^2)$, the Hardy--Littlewood rearrangement inequality moves the mass into four copies of $B_{S^d}(z,\eps R)$, decreasing the right side and increasing the left. Hence
\[
\mu_*\le(1+C'\eps^2)\frac{\int_{B_{S^d}(z,\eps R)}b(\theta/\eps)\,dy}{\int_{B_{S^d}(z,\eps R)}G_R(\theta/\eps)^2\,dy}\ \xrightarrow[\eps\to0]{}\ \frac{\int_{B(0,R)}b(|x|)\,dx}{\int_{B(0,R)}G_R(|x|)^2\,dx}=\frac{(p'_{d,1})^2}{R^2}=M_4,
\]
contradicting $\mu_*>M_4$.

**Proof (Proof of Theorem~(thm:main) for $d=3$).** 
Take $\Omega$ connected. Here $j_{1/2,1}=\pi$ and $j_{1/2,2}=2\pi$.

*Large volume, $\VFK>\frac{59*{50}$.} On $B_1\subset\R^3$, $r^{-1/2}J_{3/2}(r)$ is a positive multiple of $(\sin r-r\cos r)/r^2$, whose derivative has the sign of $(r^2-2)\sin r+2r\cos r$. At $r=\frac{1041}{500}$, alternating Taylor polynomials of degree $13$ and $12$ bound $\sin r$ and $\cos r$ from above and show that this expression is below $-0.00089$, so $p'_{3,1}<\frac{1041}{500}$. Theorem~(thm:fold) and~(eq:pi) give
\[
\frac{\mu_4(\Omega)}{\lambda_1(\Omega)}\le\Big(\frac{4(p'_{3,1}/\pi)^3}{\VFK(\Omega)}\Big)^{2/3}<\Big(\frac{4\,(1041/(500\pi))^3}{59/50}\Big)^{2/3}<0.9914<\frac{199}{200}.
\]

*Near-ball, $\VFK\le\frac{59*{50}$.} We have
\[
J_{1/2}(x)=\sqrt{\tfrac2{\pi x}}\,\sin x,\qquad J_{5/2}(x)=\sqrt{\tfrac2{\pi x}}\,\Big[\Big(\frac3{x^2}-1\Big)\sin x-\frac3x\cos x\Big],
\]
so $-J_{5/2}(\kappa)/J_{1/2}(\kappa)=1-\frac3{\kappa^2}+\frac3\kappa\cot\kappa$. Take $\kappa:=\frac{6\pi}5$. Then $\kappa>\pi(\frac{59}{50})^{1/3}$, $\kappa<2\pi$, and $\kappa^2<\frac{125}4\le j_{5/2,1}^2$ by~(eq:barta) at $d=7$, so $\kappa$ is admissible. From $\cos\frac\pi5=\frac{1+\sqrt5}4$ we get $\cot\frac{6\pi}5=\sqrt{1+2/\sqrt5}>1.376$. Corollary~(cor:variance) and~(eq:pi) give
\[
\theta_{\min}(\Omega)\ge\Big(1-\Big(\frac56\Big)^6\Big(\frac{59}{50}\Big)^2\Big)\Big(1-\frac{75}{36\pi^2}+\frac{5\cdot1.376}{2\pi}\Big)>1.00529>\frac{200}{199},
\]
and Lemma~(lem:affine) gives $\mu_4<\frac{199}{200}\lambda_1$.

## The plane

In the plane the affine bound itself is not the obstruction: the disk has $\theta_{\min}=j_{0,1}^2/4\approx1.446$. What fails is the variance bound of Corollary~(cor:variance), which drops below $1$ already at $\VFK\approx1.064$, short of the value $2\beta_2\approx1.172$ (defined in the proof of Theorem~(thm:main) below) beyond which one-fold folding gives $\mu_3<\lambda_1$. The counting lower bounds stay below $2$ near the disk, so they never certify the third level that $\mu_3<\lambda_1$ requires. We use instead the three-way split described in the introduction; its near-disk case relies on a trial space built along the conductivity-spectrum approach of Tang and Zhang~\cite{TZ26}.

The trial space comes from the Helmholtz decomposition $\xi\varphi_1=\nabla u_\xi+\mathsf J\nabla v_\xi$ of the vector field $\xi\varphi_1$, $\xi\in\R^2$. The trial functions are not the potentials $v_\xi$ but $g_\xi:=A^{1/2}v_\xi$, where $A$ is the Neumann Laplacian on mean-zero functions. Orthogonality of the decomposition bounds $\|g_\xi\|=\|\nabla v_\xi\|$ from below, while the weak identity $Av_\xi=\partial_{\mathsf J\xi}\varphi_1$ gives $\|\nabla g_\xi\|=\|Av_\xi\|$ explicitly. This needs no boundary regularity and no lower bound on $\|v_\xi\|$.

Throughout this section $\Omega\subset\R^2$ is bounded, open and connected, $D$ is an open disk with $\overline\Omega\subset D$, and we work over $\R$. Put $L^2_\diamond(\Omega):=\{u\in L^2(\Omega):\int_\Omega u=0\}$, $H^1_\diamond:=H^1(\Omega)\cap L^2_\diamond$, $\mathsf J(z_1,z_2):=(-z_2,z_1)$, and
\[
\mathcal V_*(\Omega):=\{u\in H^1_\diamond(\Omega):\nabla u\perp\mathsf J\nabla H^1_\diamond(\Omega)\ \text{in}\ L^2(\Omega;\R^2)\}.
\]
Functions in $\mathcal V_*$ have curl-free zero extensions of their gradients; they are restrictions of global potentials that are constant outside $\Omega$ on each component of the complement. Their Rayleigh quotients define the conductivity level
\[
\sigma_1(\Omega):=\inf_{u\in\mathcal V_*(\Omega)\setminus\{0\}}\frac{\int_\Omega|\nabla u|^2}{\int_\Omega u^2}.
\]
This is the right quantity because $\sigma_1$ is the spectral gap of the curl-free Helmholtz component: it gives $\|\nabla u_\xi\|^2\le\rho|\xi|^2w_{\hat\xi}$ in the proof of Lemma~(lem:helmholtz), with $\rho$ as defined there. When $\rho$ is small, the rotated-gradient part $\nabla v_\xi$, and hence $\|g_\xi\|$, carries almost all of $|\xi|^2$, which makes~(eq:helm) strong. When $\rho$ is large, Theorem~(thm:fold) and Proposition~(prop:cond) give $\mu_3/\lambda_1\le\beta_2/\rho$ directly.

**Lemma.** 
Let $\Omega\subset\R^2$ be a nonempty bounded connected open set and let $D\supset\overline\Omega$ be an open disk.

-  Every $U\in(\mathsf J\nabla H^1_\diamond(\Omega))^\perp$ equals $\nabla u$ for a unique $u\in\mathcal V_*(\Omega)$, and $u=w|_\Omega$ for some $w\in H^1_{\mathrm{loc}}(\R^2)$ with $\nabla w=0$ a.e.\ off $\Omega$ and $w\equiv c$ outside $D$ for some constant $c\in\R$.

-  Suppose $\mu_3(\Omega)>0$. Then $\mu_2(\Omega)>0$ and $L^2(\Omega;\R^2)=\nabla\mathcal V_*(\Omega)\oplus\mathsf J\nabla H^1_\diamond(\Omega)$. If moreover $\sigma_1(\Omega)>0$, put $\rho:=\lambda_1(\Omega)/\sigma_1(\Omega)$; if $\rho<1$, then with $w_{\min}:=\min_ew_e(\Omega)\in(0,\frac12]$,
\begin{equation}
\frac{\mu_3(\Omega)}{\lambda_1(\Omega)}\le\frac{1-w_{\min}}{1-\rho\,w_{\min}}<1.
\end{equation}

**Proof.** 
*Part~(it:pot*.) The zero extension $\widetilde U$ satisfies $\int\widetilde U\cdot\mathsf J\nabla\phi=0$ for all $\phi\in C^\infty_c(\R^2)$, since $\phi|_\Omega$ minus its mean lies in $H^1_\diamond$; so $\operatorname{curl}\widetilde U=0$ in $\mathcal D'(\R^2)$.

Since $\widetilde U\in L^2$ has compact support in $D$, the Poincar\'e lemma gives $\widetilde U=\nabla w$ for some $w\in H^1_{\mathrm{loc}}(\R^2)$. Then $w$ is constant on the connected set $\R^2\setminus\overline D$, where $\nabla w=0$, and we normalize $\int_\Omega w=0$, so $u:=w|_\Omega$ works. Uniqueness follows from connectivity. Note also that $\mathcal V_*\ne\{0\}$, since it contains $\varphi-|\Omega|^{-1}\int\varphi$ for $\varphi\in C^\infty_c(\Omega)$.

*Part~(it:proj*: closedness.) Pick $s_0\in(0,\mu_3)$. Since the real kernel of $-\Delta_{\mathcal N}$ is $\R\mathbf 1_\Omega$, $\dim\Ran P((0,s_0])\le1$, and as $\bigcap_m(0,s_0/m]=\emptyset$ we get $P((0,s_0/m])=0$ for large $m$, so $\mu_2>0$. Thus $A:=-\Delta_{\mathcal N}|_{L^2_\diamond}\ge\mu_2>0$ with $\Dom(A^{1/2})=H^1_\diamond$, so $\mathsf J\nabla H^1_\diamond$ is closed, and Part~(it:pot) gives the orthogonal decomposition.

*The trial functions.* For $\xi\in\R^2$ decompose $\xi\varphi_1=\nabla u_\xi+\mathsf J\nabla v_\xi$ with $u_\xi\in\mathcal V_*$ and $v_\xi\in H^1_\diamond$, so $\|\nabla u_\xi\|^2+\|\nabla v_\xi\|^2=|\xi|^2$. Approximating $\varphi_1$ by $C^\infty_c$ functions gives, for all $\phi\in H^1_\diamond$,
\[
\int_\Omega\xi\varphi_1\cdot\nabla\phi=-\int_\Omega(\partial_\xi\varphi_1)\phi,\qquad\int_\Omega\xi\varphi_1\cdot\mathsf J\nabla\phi=\int_\Omega(\partial_{\mathsf J\xi}\varphi_1)\phi.
\]
Taking $\phi=u_\xi$ in the first identity gives $\|\nabla u_\xi\|^2\le\|\partial_\xi\varphi_1\|\,\|\nabla u_\xi\|/\sqrt{\sigma_1}$, hence $\|\nabla u_\xi\|^2\le\rho|\xi|^2w_{\hat\xi}$. The second identity says $\langle\nabla v_\xi,\nabla\phi\rangle=\langle\partial_{\mathsf J\xi}\varphi_1,\phi\rangle$ on $\Dom(A^{1/2})$, so by Kato's first representation theorem $v_\xi\in\Dom(A)$ with $Av_\xi=\partial_{\mathsf J\xi}\varphi_1$. Put $g_\xi:=A^{1/2}v_\xi\in H^1_\diamond$, which is linear in $\xi$. Using $w_{\hat\xi}+w_{\mathsf J\hat\xi}=1$,
\[
\|g_\xi\|^2=\|\nabla v_\xi\|^2\ge|\xi|^2(1-\rho\,w_{\hat\xi})>0,\qquad\|\nabla g_\xi\|^2=\|Av_\xi\|^2=\lambda_1|\xi|^2(1-w_{\hat\xi}).
\]

*Conclusion.* For $s_*\in(0,\mu_3)$ the space $\Ran P((0,s_*])\cap L^2_\diamond$ has dimension at most $1$, so some $\xi_*\ne0$ has $g_{\xi_*}$ orthogonal to it, and then $s_*\le\|\nabla g_{\xi_*}\|^2/\|g_{\xi_*}\|^2\le\max_e\frac{1-w_e}{1-\rho w_e}\lambda_1$. The maximum is attained at $w_{\min}$ because $w\mapsto\frac{1-w}{1-\rho w}$ decreases for $\rho<1$. Letting $s_*\uparrow\mu_3$ gives~(eq:helm).

The ratio $\rho$ in~(eq:helm) is controlled by an isoperimetric inequality for $\sigma_1$, whose extremal configuration is two equal disks of the same total area, each of area $|\Omega|/2$.

**Proposition.** 
For every nonempty bounded connected open set $\Omega\subset\R^2$,
\[
\sigma_1(\Omega)\,|\Omega|\ge2\pi j_{0,1}^2.
\]

**Proof.** 
Fix $u\in\mathcal V_*\setminus\{0\}$ with $w,c$ as in Lemma~(lem:helmholtz)(it:pot), choose a disk $D_1\supset\overline D$, and put $f:=w-c\in H^1_0(D_1)$ and $f_\pm:=\max(\pm f,0)$.

*Symmetrization restricted to $\Omega$.* Fix $g\in\{f_+,f_-\}$ with $g|_\Omega\not\equiv0$ and let $m_g(t):=|\{x\in\Omega:g>t\}|$ and $\Psi_g(t):=\int_{\{x\in\Omega:g>t\}}|\nabla g|^2$. For a.e.\ level $\ell>0$ the set $\{g>\ell\}\subset D_1$ has perimeter at least $2\sqrt\pi\,m_g(\ell)^{1/2}$ by the isoperimetric inequality. Since $\nabla g=0$ a.e.\ off $\Omega$, the coarea formula and Cauchy--Schwarz give
\[
2\sqrt\pi\int_t^{t+h}m_g(\ell)^{1/2}d\ell\le\int_{\{x\in\Omega:t<g\le t+h\}}|\nabla g|\le\big(m_g(t)-m_g(t+h)\big)^{1/2}\big(\Psi_g(t)-\Psi_g(t+h)\big)^{1/2},
\]
so $4\pi m_g\le(-m_g')(-\Psi_g')$ a.e.

Let $g^\#(v):=\inf\{t\ge0:m_g(t)\le v\}$ be the inverse distribution function. It has no jumps: a jump would produce levels $t_1'<t_2'$ with $|\{t_1'<g\le t_2'\}\cap\Omega|=0$, so the truncation of $g|_\Omega$ to $[t_1',t_2']$ would have zero gradient on the connected set $\Omega$, which is incompatible with $g$ taking values on both sides or with $g\in H^1_0(D_1)$.

A similar argument with Stampacchia's chain rule shows that $g^\#$ maps null sets to null sets on each $[\eps,m_g(0)]$, so $g^\#$ is absolutely continuous there by the Banach--Zarecki theorem. Substituting $t=g^\#(v)$ shows that $g^\star(y):=g^\#(\pi|y|^2)$ on the disk $B_g$ of area $m_g(0)$ lies in $H^1_0(B_g)$, with $\int|\nabla g^\star|^2\le\int_{\{g>0\}\cap\Omega}|\nabla g|^2$, $\|g^\star\|_2=\|g\|_{L^2(\Omega)}$ and $\int g^\star=\int_\Omega g$.

*Two-disk Bessel inequality.* Rescale to $|\Omega|=2\pi$. We obtain radial $g_\pm:=f_\pm^\star$ on disks $B_{R_\pm}$ of areas $\pi V_\pm$ with $V_++V_-\le2$, together with $\int_\Omega|\nabla u|^2\ge\sum_\pm\int|\nabla g_\pm|^2$ and
\[
\int_\Omega u^2=\sum_\pm\int g_\pm^2-\frac1{2\pi}\Big(\int g_+-\int g_-\Big)^2.
\]
It suffices to show $\mathcal Q:=\sum_\pm\int(|\nabla g_\pm|^2-j_{0,1}^2g_\pm^2)+\frac{j_{0,1}^2}{2\pi}(\int g_+-\int g_-)^2\ge0$. Assume $V_+\ge V_-$. If $V_+\le1$, then $\lambda_1(B_{R_\pm})=j_{0,1}^2/V_\pm\ge j_{0,1}^2$ and $\mathcal Q\ge0$. Otherwise $1<V_+\le2$ and $V_-<1$. Expand $g_+=\sum c_nE_{n,+}$ and $g_-=\sum d_nE_{n,-}$ in the rescaled radial Dirichlet bases of Proposition~(prop:resolvent) (with $r_n=j_{0,n}^2/j_{0,1}^2$, so $r_1=1<2<r_2$). Then
\[
\frac{\mathcal Q}{j_{0,1}^2}=-\frac{V_+-1}{V_+}c_1^2+\sum_{n\ge2}\frac{r_n-V_+}{V_+}c_n^2+\sum_{n\ge1}\frac{r_n-V_-}{V_-}d_n^2+\frac12\big(\sqrt{V_+}a_1c_1-\tau\big)^2,
\]
where $\tau:=-\sqrt{V_+}\sum_{n\ge2}a_nc_n+\sqrt{V_-}\sum_{n\ge1}a_nd_n$. Put $S(V):=\sum_n\frac{a_n^2V^2}{r_n-V}$ and $\Sigma:=S(V_+)+\frac{a_1^2V_+^2}{V_+-1}+S(V_-)>0$. Cauchy--Schwarz bounds the two middle sums below by $\tau^2/\Sigma$, and minimizing $\frac{\tau^2}\Sigma+\frac12(\sqrt{V_+}a_1c_1-\tau)^2$ over $\tau$ gives at least $\frac{V_+a_1^2}{2+\Sigma}c_1^2$. Hence $\mathcal Q\ge0$ as soon as $1+\frac12(S(V_+)+S(V_-))\le0$.

*The extremal case.* The function $S$ increases on $[0,1)$, so $S(V_-)\le S(2-V_+)$. Write $V_+=1+u$, $2-V_+=1-u$. The $n=1$ terms of $S(1+u)+S(1-u)$ sum to $-4a_1^2$, while each term $\frac{V^2}{r_n-V}$ with $n\ge2$ is convex on $[0,2]$, so $S(1+u)+S(1-u)\le S(2)$. By~(eq:resolvent) at $\nu=0$, $\gamma=2$, and $J_0(z)+J_2(z)=\frac2zJ_1(z)$ at $z:=\sqrt2\,j_{0,1}$,
\[
1+\frac12S(2)=1+\frac{J_2(\sqrt2\,j_{0,1})}{J_0(\sqrt2\,j_{0,1})}=\frac{\sqrt2\,J_1(\sqrt2\,j_{0,1})}{j_{0,1}J_0(\sqrt2\,j_{0,1})}.
\]
Alternating series give $J_0(\frac{12}5)>0>J_0(\frac52)$, so $\frac{12}5<j_{0,1}<\frac52$, and~(eq:barta) at $d=4$ gives $j_{1,1}^2>\frac{1119}{80}>\frac{25}2>2j_{0,1}^2$. As $J_0'=-J_1<0$ on $(0,j_{1,1})$, we get $j_{0,1}<\sqrt2\,j_{0,1}<j_{1,1}<j_{0,2}$, so $J_1(\sqrt2\,j_{0,1})>0>J_0(\sqrt2\,j_{0,1})$ and $1+\frac12S(2)<0$.

**Proof (Proof of Theorem~(thm:main) for $d=2$).** 
Take $\Omega$ connected; if $\mu_3=0$ there is nothing to prove, so assume $\mu_3>0$. The series of $J_1'$ at $x=\frac{37}{20}$ alternates with decreasing terms, and truncation gives $J_1'(\frac{37}{20})<-0.0035<0$, so $j'_{1,1}=p'_{2,1}<\frac{37}{20}$. With $j_{0,1}>\frac{12}5$,
\[
\beta_2:=\Big(\frac{j'_{1,1}}{j_{0,1}}\Big)^2<\frac{1369}{2304}.
\]
Put $V:=\VFK(\Omega)$; the ratio $\rho$ of Lemma~(lem:helmholtz) is finite and positive by Proposition~(prop:cond). Theorem~(thm:fold) and Proposition~(prop:cond) give the two bounds
\[
\frac{\mu_3}{\lambda_1}\le\frac{2\beta_2}V\qquad\text{and}\qquad\frac{\mu_3}{\lambda_1}=\frac{\mu_3}{\sigma_1}\cdot\frac1\rho\le\frac{\beta_2}\rho.
\]
If $V>\frac{51}{40}$, the first gives $\mu_3/\lambda_1<\frac{6845}{7344}<\frac{14}{15}$. If $\rho\ge\frac{16}{25}$, the second gives $\mu_3/\lambda_1<\frac{34225}{36864}<\frac{14}{15}$. In the remaining case $V\le\frac{51}{40}$ and $\rho<\frac{16}{25}$, Lemma~(lem:PS) gives $w_{\min}(1-w_{\min})\ge\frac1{4V^2}\ge\frac{400}{2601}$, hence $(1-2w_{\min})^2\le\frac{1001}{2601}<(\frac{32}{51})^2$ and $w_{\min}>\frac{19}{102}$. Then~(eq:helm) gives
\[
\frac{\mu_3}{\lambda_1}\le\frac{1-19/102}{1-(16/25)(19/102)}=\frac{2075}{2246}<\frac{14}{15}.
\]
This completes the proof of Theorem~(thm:main).

## Verification and Acknowledgments

The language models Gemini 4 Carbon, Gemini 4 Neon, and Claude Opus 5.5 did the heavy lifting on both the proof and the prose; the author claims no mastery of the subject. The proof is analytic and self-contained, with no computer-checked component; the note is archived at <https://doi.org/10.5281/zenodo.25546256>.

## References

- **[Bar37]** J.~Barta, *Sur la vibration fondamentale d'une membrane*, C.\ R.\ Acad.\ Sci.\ Paris **204** (1937), 472--473.

- **[BH19]** D.~Bucur and A.~Henrot, *Maximization of the second non-trivial Neumann eigenvalue*, Acta Math.\ **222** (2019), no.~2, 337--361.

- **[Fil04]** N.~Filonov, *On an inequality for the eigenvalues of the Dirichlet and Neumann problems for the Laplace operator*, Algebra i Analiz **16** (2004), no.~2, 172--176; English transl.\ St.\ Petersburg Math.\ J.\ **16** (2005), no.~2, 413--416.

- **[Fil26a]** N.~D.~Filonov, *Inequalities between Dirichlet and Neumann eigenvalues in large dimensions*, preprint, 2026; [arXiv:2606.30120](https://arxiv.org/abs/2606.30120).

- **[Fil26b]** N.~D.~Filonov, *On the inequality $\mu_3<\lambda_1$ for the eigenvalues of the Laplace operator*, preprint, 2026; [arXiv:2610.13180](https://arxiv.org/abs/2610.13180).

- **[Fri91]** L.~Friedlander, *Some inequalities between Dirichlet and Neumann eigenvalues*, Arch.\ Rational Mech.\ Anal.\ **116** (1991), no.~2, 153--160.

- **[Kro92]** P.~Kr\"oger, *Upper bounds for the Neumann eigenvalues on a bounded domain in Euclidean space*, J.\ Funct.\ Anal.\ **106** (1992), 353--357.

- **[LW86]** H.~A.~Levine and H.~F.~Weinberger, *Inequalities between Dirichlet and Neumann eigenvalues*, Arch.\ Rational Mech.\ Anal.\ **94** (1986), 193--208.

- **[LTWZ26]** Y.~Li, Q.~Tang, Z.~Wang, and H.~Zhang, *A sharp Dirichlet--Neumann eigenvalue comparison on planar Lipschitz open sets*, Hexagon preprint 2612.01672, 2026.

- **[Pay55]** L.~E.~Payne, *Inequalities for eigenvalues of membranes and plates*, J.\ Rational Mech.\ Anal.\ **4** (1955), 517--529.

- **[Pol52]** G.~P\'olya, *Remarks on the foregoing paper*, J.\ Math.\ Physics **31** (1952), 55--57.

- **[Roh25]** J.~Rohleder, *Inequalities between Neumann and Dirichlet Laplacian eigenvalues on planar domains*, Math.\ Ann.\ **392** (2025), no.~4, 5553--5571.

- **[Roh26]** J.~Rohleder, *A strict Neumann--Dirichlet eigenvalue inequality on planar domains*, preprint, 2026; [arXiv:2611.31134](https://arxiv.org/abs/2611.31134).

- **[TZ26]** Q.~Tang and H.~Zhang, *Neumann--Dirichlet eigenvalue comparison at the first Dirichlet threshold in the plane*, preprint, 2026; [arXiv:2609.05893](https://arxiv.org/abs/2609.05893).

- **[Wei56]** H.~F.~Weinberger, *An isoperimetric inequality for the $N$-dimensional free membrane problem*, J.\ Rational Mech.\ Anal.\ **5** (1956), 633--636.
