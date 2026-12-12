---
layout: post
title: "Conic Blackwell through OMD and FTRL"
---

{% raw %}

<a id="sec-reduction"></a>

We looked previously at regret matching algorithms and how they arise from FTRL/OMD. Even if theoretically their bound is not optimal, in practice they have many advantages with the main one having no parameters to tune. Can the idea behind regret matching be extended to other domains? The answer is yes, and this has been done in various attempts in the past using the concept of Blackwell approachability. However, a general framework to do this was still missing until the recent papers of [1](#ref-lifting) and (Joon). The main idea from this new framework is to lift the problem into a cone and use an auxiliary learner in that new domain. A regret bound in this new domain then automatically transfers to the original one, with the advantage of having no hyperparameters to tune! Let's see how this works.

## 1. The conic-lifting regret identity

Let $$K\subseteq\mathbb{R}^d$$ be a nonempty closed bounded convex decision set. Conic lifting represents a decision $$\boldsymbol{x}$$ by a scaled vector $$h\boldsymbol{x}$$ together with its height $$h$$. The resulting cone is

$$
C_1=\{h(1,\boldsymbol{x}):h\ge0,\ \boldsymbol{x}\in K\}.
$$

On round $$t$$, the auxiliary learner chooses $$(h_t,\boldsymbol{b}_t)\in C_1$$. Play $$\boldsymbol{x}_t=\boldsymbol{b}_t/h_t$$ if $$h_t>0$$, or a fixed fallback in $$K$$ at the origin. In either case $$\boldsymbol{b}_t=h_t\boldsymbol{x}_t$$.

**The reduction (Lemma 3.1 of [1](#ref-lifting)).**

After observing the loss vector $$\boldsymbol{g}_t$$, give the auxiliary learner the linear loss

$$
\ell_t(h,\boldsymbol{b})
 =\langle \boldsymbol{g}_t,\boldsymbol{b}\rangle-h\langle \boldsymbol{g}_t,\boldsymbol{x}_t\rangle.
$$

For any comparator $$\boldsymbol{u}\in K$$, the lemma identifies the original linearized regret with the auxiliary regret against $$(1,\boldsymbol{u})$$:

$$
R_T^{\mathrm{lin}}(\boldsymbol{u})
:=\sum_{t=1}^T\langle \boldsymbol{g}_t,\boldsymbol{x}_t-\boldsymbol{u}\rangle
 =\sum_{t=1}^T\bigl(\ell_t(h_t,\boldsymbol{b}_t)-\ell_t(1,\boldsymbol{u})\bigr).
$$

**Proof.** Fix $$\boldsymbol{u}\in K$$. On round $$t$$, the decoded decision satisfies $$\boldsymbol{b}_t=h_t\boldsymbol{x}_t$$. This also holds at height zero, since $$\boldsymbol{b}_t=\boldsymbol{0}$$ there for any fallback decision. Substituting into the lifted loss gives

$$
\ell_t(h_t,\boldsymbol{b}_t)
 =\langle \boldsymbol{g}_t,h_t\boldsymbol{x}_t\rangle-h_t\langle \boldsymbol{g}_t,\boldsymbol{x}_t\rangle=0.
$$

The comparator $$(1,\boldsymbol{u})$$ has height one, so subtracting its loss gives

$$
\ell_t(h_t,\boldsymbol{b}_t)-\ell_t(1,\boldsymbol{u})
 =0-\bigl(\langle \boldsymbol{g}_t,\boldsymbol{u}\rangle-\langle \boldsymbol{g}_t,\boldsymbol{x}_t\rangle\bigr)
 =\langle \boldsymbol{g}_t,\boldsymbol{x}_t-\boldsymbol{u}\rangle
 =r_t(\boldsymbol{u}).
$$

Summing over $$t=1,\ldots,T$$ yields the claimed identity.

If $$\boldsymbol{g}_t$$ is a subgradient of a convex loss $$f_t$$ at $$\boldsymbol{x}_t$$, then $$r_t(\boldsymbol{u})$$ bounds $$f_t(\boldsymbol{x}_t)-f_t(\boldsymbol{u})$$ from above.

The same reduction appears in Section 3 of Gordon (2006) [2](#ref-gordon), between equations (2) and (3), Lemma 2.1 of Farina et al. (2023) [3](#ref-farina), and Proposition 3.1 of Chakrabarti et al. (2024) [4](#ref-chakrabarti).

Scaling the comparator by $$\alpha>0$$ scales its loss by $$\alpha$$. Writing $$\boldsymbol{y}_t=(h_t,\boldsymbol{b}_t)$$ gives the form used below:

<a id="eq-transfer"></a>

$$
\sum_{t=1}^T\bigl(\ell_t(\boldsymbol{y}_t)-\ell_t(\alpha(1,\boldsymbol{u}))\bigr)
 =\alpha R_T^{\mathrm{lin}}(\boldsymbol{u}).
\tag{1}
$$

**Example (regret matching).**

On round $$t$$, play a probability vector $$\boldsymbol{x}_t\in\Delta_n=\{\boldsymbol{x}\in\mathbb{R}_{\ge0}^n:\boldsymbol{1}^{\top}\boldsymbol{x}=1\}$$, observe the loss vector $$\boldsymbol{\ell}_t$$, and incur the loss $$a_t=\langle \boldsymbol{x}_t,\boldsymbol{\ell}_t\rangle$$. The instantaneous regret against $$\boldsymbol{q}\in\Delta_n$$ is $$r_t(\boldsymbol{q})=a_t-\langle \boldsymbol{q},\boldsymbol{\ell}_t\rangle$$. Define the regret vector and its cumulative sum by

$$
\boldsymbol{r}_t=a_t\boldsymbol{1}-\boldsymbol{\ell}_t,\qquad
\boldsymbol{R}_t=\sum_{s=1}^t\boldsymbol{r}_s.
$$

Entry $$i$$ of $$\boldsymbol{r}_t$$ is the regret against pure action $$i$$, and $$\operatorname{Reg}_T(\boldsymbol{q})=\langle \boldsymbol{q},\boldsymbol{R}_T\rangle$$ is the cumulative regret against $$\boldsymbol{q}$$.

Let $$[\cdot]_+$$ clip each coordinate at zero and let $$\mathcal{N}(\boldsymbol{w})=\boldsymbol{w}/\|\boldsymbol{w}\|_1$$ for nonzero nonnegative $$\boldsymbol{w}$$, with a fixed fallback $$\boldsymbol{x}^{\mathrm{fallback}}\in\Delta_n$$ at zero. Regret matching (RM) and RM<sup>+</sup> start with $$\boldsymbol{R}_0=\boldsymbol{Q}_0=\boldsymbol{0}$$ and use the following updates [5, Section 2](#ref-rmnote).

<a id="eq-rm-updates"></a>

$$
\begin{aligned}
\text{RM:}\quad&\boldsymbol{x}_t=\mathcal{N}([\boldsymbol{R}_{t-1}]_+),
&\boldsymbol{R}_t&=\boldsymbol{R}_{t-1}+\boldsymbol{r}_t,\\
\text{RM}^{+}\text{:}\quad&\boldsymbol{x}_t=\mathcal{N}(\boldsymbol{Q}_{t-1}),
&\boldsymbol{Q}_t&=[\boldsymbol{Q}_{t-1}+\boldsymbol{r}_t]_+.
\end{aligned}
\tag{2}
$$

Each method computes $$\boldsymbol{r}_t$$ from its own played $$\boldsymbol{x}_t$$. Clipping is Euclidean projection onto the weight cone $$C_\Delta=\{h\boldsymbol{q}:h\ge0,\ \boldsymbol{q}\in\Delta_n\}=\mathbb{R}_{\ge0}^n$$. RM clips the cumulative regret when choosing its next weights. RM<sup>+</sup> clips after each update and stores the result [5, Section 3](#ref-rmnote).

To see the lifting identity in these updates, take any weight vector $$\boldsymbol{w}=h\boldsymbol{q}$$ with $$\boldsymbol{q}\in\Delta_n$$. Its coordinates sum to $$h$$ because those of $$\boldsymbol{q}$$ sum to one. Substituting $$h=\boldsymbol{1}^{\top}\boldsymbol{w}$$ and $$\boldsymbol{g}_t=\boldsymbol{\ell}_t$$ into the lifted loss gives

$$
L_t(\boldsymbol{w})=\ell_t(\boldsymbol{1}^{\top}\boldsymbol{w},\boldsymbol{w})
 =\langle \boldsymbol{\ell}_t-a_t\boldsymbol{1},\boldsymbol{w}\rangle
 =-\langle \boldsymbol{r}_t,\boldsymbol{w}\rangle.
$$

The weights in [(2)](#eq-rm-updates) incur zero loss because they normalize to $$\boldsymbol{x}_t$$ or are zero themselves. At $$\boldsymbol{q}\in\Delta_n$$ the loss is $$-r_t(\boldsymbol{q})$$. Thus the regret of the weight learner against $$\boldsymbol{q}$$ is exactly the regret of the played distributions against $$\boldsymbol{q}$$.

**Example (Conic Blackwell on the unit ball).**

For the unit ball $$K$$, the lifted cone is $$C=C_1=\{(h,\boldsymbol{b}):\lVert \boldsymbol{b}\rVert_2\le h\}$$. Writing the lifted loss as $$-\langle \widehat{\boldsymbol{r}}_t,(h,\boldsymbol{b})\rangle$$ gives $$\widehat{\boldsymbol{r}}_t=(\langle \boldsymbol{g}_t,\boldsymbol{x}_t\rangle,-\boldsymbol{g}_t)$$. The state stores both $$h$$ and $$\boldsymbol{b}$$, and the decision is $$\boldsymbol{b}/h$$ when $$h>0$$. Write $$\Pi_{C_1}$$ for Euclidean projection onto $$C_1$$. Its input on round $$t$$ is a scalar-vector pair $$(s,\boldsymbol{z})$$. With unit step size, this pair is the cumulative feedback $$\boldsymbol{S}_t=\sum_{j=1}^t\widehat{\boldsymbol{r}}_j$$ for CBA (FTRL) and the current state plus feedback $$\boldsymbol{y}_t+\widehat{\boldsymbol{r}}_t$$ for CBA<sup>+</sup> (OMD) [6, Section 3](#ref-cba). The projection returns the next lifted state $$(h,\boldsymbol{b})$$, with height $$h$$. It finds the closest pair satisfying $$h\ge\lVert \boldsymbol{b}\rVert_2$$. The objective adds the squared difference of the scalar coordinates to the squared distance between the vector parts.

<a id="eq-subproblem"></a>

$$
\Pi_{C_1}(s,\boldsymbol{z})
 =\operatorname*{arg\,min}_{(h,\boldsymbol{b}):\,h\ge\lVert \boldsymbol{b}\rVert_2}
 \bigl\{(h-s)^2+\lVert \boldsymbol{b}-\boldsymbol{z}\rVert_2^2\bigr\}.
\tag{3}
$$

Algorithm [1](#alg-blackwell) uses this projection in both updates.

<a id="alg-blackwell"></a>

**Algorithm 1. Conic Blackwell Algorithm and its projected-state variant**

**Inputs.** Unit Euclidean ball $$K$$, fallback $$\boldsymbol{x}^\circ\in K$$, and mode CBA or CBA<sup>+</sup>.

1. Initialize the accumulator $$(s,\boldsymbol{z})\gets(0,\boldsymbol{0})$$ and the lifted state $$(h,\boldsymbol{b})\gets(0,\boldsymbol{0})$$.
2. On each round $$t=1,2,\ldots$$:
   1. Set $$\boldsymbol{x}_t\gets\boldsymbol{b}/h$$ if $$h>0$$, and $$\boldsymbol{x}_t\gets\boldsymbol{x}^\circ$$ otherwise.
   2. Play $$\boldsymbol{x}_t$$ and observe $$\boldsymbol{g}_t$$.
   3. Set $$\widehat{\boldsymbol{r}}_t\gets(\langle \boldsymbol{g}_t,\boldsymbol{x}_t\rangle,-\boldsymbol{g}_t)$$.
   4. Set $$(s,\boldsymbol{z})\gets(s,\boldsymbol{z})+\widehat{\boldsymbol{r}}_t$$.
   5. Set $$(h,\boldsymbol{b})\gets\Pi_{C_1}(s,\boldsymbol{z})$$.
   6. If using CBA<sup>+</sup>, set $$(s,\boldsymbol{z})\gets(h,\boldsymbol{b})$$.

The feedback sum encodes regret as $$R_t^{\mathrm{lin}}(\boldsymbol{u})=\langle \boldsymbol{S}_t,(1,\boldsymbol{u})\rangle$$. Blackwell's target consists of sums with nonpositive regret against every comparator. This is the polar cone $$C^\circ=\{\boldsymbol{z}:\langle \boldsymbol{z},\boldsymbol{y}\rangle\le0\text{ for all }\boldsymbol{y}\in C\}$$. Blackwell's algorithm uses the residual from projecting onto the target as a normal vector. Moreau's identity gives that residual as $$\boldsymbol{S}_t-\Pi_{C^\circ}(\boldsymbol{S}_t)=\Pi_C(\boldsymbol{S}_t)$$, the very point CBA decodes to choose its next decision [6, Sections 2–3](#ref-cba).

Projecting a cumulative average instead of a sum leaves the decoded decisions unchanged. For a weighted update, replace $$\widehat{\boldsymbol{r}}_t$$ by $$\omega_t\widehat{\boldsymbol{r}}_t$$ for nonnegative payoff weights $$\omega_t$$. In the averaged-state form, multiplying through by the cumulative weight gives the same sum-form update wherever the cumulative weight is positive.

## 2. FTRL and OMD on a cone

Let $$C$$ be the closed convex cone on which the auxiliary learner operates. Write $$\Pi_C$$ for Euclidean projection onto $$C$$, and write its loss on round $$t$$ as $$-\langle \widehat{\boldsymbol{r}}_t,\boldsymbol{y}\rangle$$. Set $$\boldsymbol{y}_1=\boldsymbol{0}$$ and $$\boldsymbol{S}_t=\sum_{s=1}^t\widehat{\boldsymbol{r}}_s$$, with $$\boldsymbol{S}_0=\boldsymbol{0}$$. Follow-the-regularized-leader (FTRL) and online mirror descent (OMD) allow a choice of geometry. Choose a differentiable regularizer $$\psi$$ minimized at zero and strongly convex with respect to the chosen norm. Write $$D_\psi(\boldsymbol{y},\boldsymbol{z})=\psi(\boldsymbol{y})-\psi(\boldsymbol{z}) -\langle \nabla\psi(\boldsymbol{z}),\boldsymbol{y}-\boldsymbol{z}\rangle$$ for its Bregman divergence. With constant step size $$\eta>0$$, the updates are

$$
\begin{aligned}
\text{FTRL:}\qquad \boldsymbol{y}_{t+1}
 &=\operatorname*{arg\,min}_{\boldsymbol{y}\in C}\left\{\psi(\boldsymbol{y})/\eta-\langle \boldsymbol{S}_t,\boldsymbol{y}\rangle\right\},\\
\text{OMD:}\qquad \boldsymbol{y}_{t+1}
 &=\operatorname*{arg\,min}_{\boldsymbol{y}\in C}\left\{D_\psi(\boldsymbol{y},\boldsymbol{y}_t)/\eta
-\langle \widehat{\boldsymbol{r}}_t,\boldsymbol{y}\rangle\right\}.
\end{aligned}
$$

The standard bounds measure feedback in the dual norm. A squared norm can serve as $$\psi$$ when it has the required curvature. For example, $$\|\boldsymbol{y}\|_1^2/2$$ is constant along the simplex, so it fails strong convexity there.

For the RM and Conic Blackwell updates above, take $$\psi(\boldsymbol{y})=\lVert \boldsymbol{y}\rVert_2^2/2$$. Completing the square gives the Euclidean projections

$$
\text{FTRL:}\quad \boldsymbol{y}_{t+1}=\Pi_C(\eta\boldsymbol{S}_t),
\qquad
\text{OMD:}\quad \boldsymbol{y}_{t+1}=\Pi_C(\boldsymbol{y}_t+\eta\widehat{\boldsymbol{r}}_t).
$$

**Proposition 1. Invariance to a constant step size**

Fix one of the two updates above. Compare a run with constant step size $$\eta>0$$ to a run with step size $$1$$. Both start at zero and use the same decoder, which is constant on each positive ray and has a fixed fallback at zero. Assume that identical decision histories give identical lifted feedback. Let $$\boldsymbol{y}_t^{(a)}$$ be the state before play on round $$t$$ and $$\boldsymbol{x}_t^{(a)}$$ the decision in the run with step size $$a$$. Then, for every $$t\ge1$$,

$$
\boldsymbol{y}_t^{(\eta)}=\eta\boldsymbol{y}_t^{(1)},\qquad
\boldsymbol{x}_t^{(\eta)}=\boldsymbol{x}_t^{(1)}.
$$

**Proof.** For any $$\eta>0$$, $$\Pi_C(\eta\boldsymbol{z})=\eta\Pi_C(\boldsymbol{z})$$ because scaling every feasible point and the projection input by $$\eta$$ preserves feasibility and multiplies every distance by $$\eta$$.

*Base case.* At $$t=1$$ both states are zero and both runs play the fallback decision.

*Induction hypothesis.* Suppose the state relation holds for all rounds through $$t$$. Decoding gives identical decisions through $$t$$, so both runs receive the same lifted feedback through $$t$$.

*FTRL step.* Both runs therefore use the same cumulative feedback $$\boldsymbol{S}_t$$. By homogeneity of the projection,

$$
\boldsymbol{y}_{t+1}^{(\eta)}=\Pi_C(\eta\boldsymbol{S}_t)
 =\eta\Pi_C(\boldsymbol{S}_t)=\eta\boldsymbol{y}_{t+1}^{(1)}.
$$

*OMD step.* Both runs use the same current feedback $$\widehat{\boldsymbol{r}}_t$$. Substitute the induction hypothesis for the current state and use homogeneity again.

$$
\begin{aligned}
\boldsymbol{y}_{t+1}^{(\eta)}
 &=\Pi_C(\boldsymbol{y}_t^{(\eta)}+\eta\widehat{\boldsymbol{r}}_t)\\
 &=\Pi_C\bigl(\eta(\boldsymbol{y}_t^{(1)}+\widehat{\boldsymbol{r}}_t)\bigr)
 =\eta\Pi_C(\boldsymbol{y}_t^{(1)}+\widehat{\boldsymbol{r}}_t)
 =\eta\boldsymbol{y}_{t+1}^{(1)}.
\end{aligned}
$$

In either case, decoding on round $$t+1$$ gives the same decision.

Each method can therefore use $$\eta=1$$. FTRL and OMD can produce different decision sequences.

For the orthant loss $$L_t$$ from Section [1](#sec-reduction), projection clips at zero. At $$\eta=1$$, FTRL gives $$\boldsymbol{w}_{t+1}=[\boldsymbol{R}_t]_+$$, while OMD gives $$\boldsymbol{w}_{t+1}=[\boldsymbol{w}_t+\boldsymbol{r}_t]_+$$, so $$\boldsymbol{w}_{t+1}=\boldsymbol{Q}_t$$ for OMD. Normalization gives the decisions in [(2)](#eq-rm-updates).

### 2.1 General decision sets and radii

For general compact convex $$K$$, the lifted pair must satisfy $$\boldsymbol{b}\in hK$$. This constraint ensures $$\boldsymbol{b}/h\in K$$ when $$h>0$$. The original CBA sets $$\kappa=\max_{\boldsymbol{x}\in K}\lVert \boldsymbol{x}\rVert_2$$ and plays $$\boldsymbol{0}$$ if the radius is zero [6, Section 3](#ref-cba). The later formulation allows any known positive upper bound [1, Section 5](#ref-lifting).

Store the height as $$a=\kappa h$$. The embedding of a decision and its cone are then

$$
\boldsymbol{v}_\kappa(\boldsymbol{x})=(\kappa,\boldsymbol{x}),\qquad
C_\kappa=\{h\boldsymbol{v}_\kappa(\boldsymbol{x}):h\ge0,\ \boldsymbol{x}\in K\}.
$$

For $$a>0$$, decode to $$\kappa\boldsymbol{b}/a$$. The lifted regret $$h\,r_t(\boldsymbol{b}/h)$$ gives $$\widehat{\boldsymbol{r}}_t=(\langle \boldsymbol{g}_t,\boldsymbol{x}_t\rangle/\kappa,-\boldsymbol{g}_t)$$ in these coordinates. The played loss is zero and the comparator loss at $$\alpha\boldsymbol{v}_\kappa(\boldsymbol{u})$$ is $$-\alpha r_t(\boldsymbol{u})$$, giving [(1)](#eq-transfer) with this comparator.

For general $$\kappa$$, Algorithm [1](#alg-blackwell) stores the projected pair as $$(a,\boldsymbol{b})$$, uses this decoder and feedback, and projects onto $$C_\kappa$$ by minimizing $$(a-s)^2+\lVert \boldsymbol{b}-\boldsymbol{z}\rVert_2^2$$ subject to $$a\ge0$$ and $$\boldsymbol{b}\in(a/\kappa)K$$. Grand-Clément, Kwon, and Orabona store $$h$$ directly and put the radius in the regularizer [1, Sections 3.1 and 5](#ref-lifting).

## 3. Regret without tuning the step size

Apply the standard constant-step FTRL or OMD regret bound with the Euclidean quadratic regularizer, starting at zero [7, Corollary 7.6 and Theorem 6.11, respectively](#ref-orabona). Take the comparator $$\alpha\boldsymbol{v}_\kappa(\boldsymbol{u})$$ and divide by $$\alpha$$ using [(1)](#eq-transfer). For every $$\alpha>0$$ this gives

$$
R_T^{\mathrm{lin}}(\boldsymbol{u})
 \le \frac{\alpha}{2\eta}\lVert \boldsymbol{v}_\kappa(\boldsymbol{u})\rVert_2^2
 + \frac{\eta}{2\alpha}\sum_{t=1}^T\lVert \widehat{\boldsymbol{r}}_t\rVert_2^2.
$$

The comparator scale $$\alpha$$ is free to choose after the run. Taking the infimum balances the two terms and eliminates $$\eta$$:

$$
R_T^{\mathrm{lin}}(\boldsymbol{u})
 \le \lVert \boldsymbol{v}_\kappa(\boldsymbol{u})\rVert_2\sqrt{\sum_{t=1}^T\lVert \widehat{\boldsymbol{r}}_t\rVert_2^2}
 \le 2\kappa\sqrt{\sum_{t=1}^T\lVert \boldsymbol{g}_t\rVert_2^2}.
$$

The last step uses $$\lVert \boldsymbol{v}_\kappa(\boldsymbol{u})\rVert_2\le\sqrt{2}\kappa$$ and $$\lvert\langle \boldsymbol{g}_t,\boldsymbol{x}_t\rangle\rvert/\kappa\le\lVert \boldsymbol{g}_t\rVert_2$$. See also [8, Corollaries 4.7 and 5.6](#ref-kwon) and [1, Theorem 5.1 and Proposition 6.2](#ref-lifting).

## References

<a id="ref-lifting"></a>

**\[1\]** J. Grand-Clément, J. Kwon, and F. Orabona. [*Conic-Lifting for Learning-Rate-Free Convex Optimization*](https://arxiv.org/abs/2610.39531v1). arXiv:2610.39531v1, 2026.

<a id="ref-gordon"></a>

**\[2\]** G. J. Gordon. *No-Regret Algorithms for Online Convex Programs*. NeurIPS, 2006.

<a id="ref-farina"></a>

**\[3\]** G. Farina, J. Grand-Clément, C. Kroer, C.-W. Lee, and H. Luo. *Regret Matching+: (In)Stability and Fast Convergence in Games*. NeurIPS, 2023.

<a id="ref-chakrabarti"></a>

**\[4\]** D. Chakrabarti, J. Grand-Clément, and C. Kroer. *Extensive-Form Game Solving via Blackwell Approachability on Treeplexes*. NeurIPS, 2024.

<a id="ref-rmnote"></a>

**\[5\]** N. Campolongo. [*Regret Matching through OMD and FTRL*](/regret-matching-omd-ftrl/).

<a id="ref-cba"></a>

**\[6\]** J. Grand-Clément and C. Kroer. [*Conic Blackwell Algorithm: Parameter-Free Convex-Concave Saddle-Point Solving*](https://arxiv.org/abs/2105.13203). NeurIPS, 2021.

<a id="ref-orabona"></a>

**\[7\]** F. Orabona. [*Online Learning: A Modern Introduction Using Convex Optimization*](https://arxiv.org/abs/1912.13213v10). 2026.

<a id="ref-kwon"></a>

**\[8\]** J. Kwon. [*A General Class of Adaptive Algorithms for Approachability, Regret and Optimization*](https://joon-kwon.github.io/adaptive-parameter-free-approachability.pdf).

{% endraw %}
