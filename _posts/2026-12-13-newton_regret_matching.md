---
layout: post
title: "Regret Matching meets Newton (and feels no regret)"
---

{% raw %}

I started looking at Regret Matching some months ago mainly to try out the new models and their capabilities. While everyone else was busy talking talking about Navier-Stokes, Unique Games Conjecture, Matrix Multiplication etc., I had a more modest goal of understanding why this elegant algorithm works so well in practice. 

Since I'm quite lazy, I didn't bother to write it down everywhere and most notes remained in my chats with ChatGPT. However, after the publication of the [conic-lifting paper](https://nicolaus93.github.io/conic-blackwell-omd-ftrl/), I got really excited! That framework gives a principled way to design parameter-free algorithms and could be reused for my smaller project as well! 

My idea was to take Regret Matching or the Conic Blackwell algorithm and extend them by using second order information, much like Online Newton Step does. I also did some practical experiments and without much tuning, this algorithm seems to be quite good. I'll leave that for a future post though. First let's see how to construct this algorithm.

Suppose we have two experts. On the first round they suffer losses $$(0,1)$$ and on the second $$(1,0)$$. We started with the uniform distribution. How much weight does regret matching+ give to the first expert on round three?

The first expert was ahead by half a point after the first round, so we followed her on the second and lost a full point relative to the other expert. The positive regrets are now $$(1/2,1)$$. Normalizing gives $$1/3$$ to the first expert and $$2/3$$ to the second.

Now let's change the distance we use in the mirror descent step. We'll end up giving the first expert slightly more than half the weight, namely $$27/52$$. Where on earth does this number come from? And why would we want to do this in the first place?

In [Regret Matching through OMD and FTRL](/regret-matching-omd-ftrl/) we saw that we could multiply the step size of RM+ by any positive constant without changing a single prediction. I'd like to see how far we can push this observation. In particular, can we use the matrix from the [Online Newton Step of Hazan, Agarwal and Kale](https://doi.org/10.1007/s10994-007-5016-8) and still get rid of the learning rate?

## 1. Changing the distance in RM+

Let $$\boldsymbol{w}_1=\boldsymbol{0}$$. We play $$\boldsymbol{x}_t=\boldsymbol{w}_t/\|\boldsymbol{w}_t\|_1$$ on the simplex, falling back to the uniform distribution whenever the weights are all zero. Given a loss vector $$\boldsymbol{g}_t$$, define

$$
\boldsymbol{r}_t
=\langle\boldsymbol{g}_t,\boldsymbol{x}_t\rangle\mathbf{1}-\boldsymbol{g}_t.
$$

Each coordinate tells us how much we would have saved by following that expert. The [mirror descent formulation of RM+](https://arxiv.org/abs/2007.14358) is

$$
\begin{aligned}
\boldsymbol{w}_{t+1}
&=\operatorname*{arg\,min}_{\boldsymbol{w}\ge 0}
\left\{ -\langle\boldsymbol{r}_t,\boldsymbol{w}\rangle
+\tfrac12\|\boldsymbol{w}-\boldsymbol{w}_t\|_2^2\right\}\\
&=[\boldsymbol{w}_t+\boldsymbol{r}_t]_+.
\end{aligned}
$$

Replace the Euclidean norm by $$\|\boldsymbol{h}\|_{A_t}^2=\boldsymbol{h}^\top A_t\boldsymbol{h}$$, where we start with a fixed $$A_0\succ 0$$ and add one outer product per round. Completing the square gives **Newton Regret Matching +** (I don't have a better name yet..),

$$
\boxed{
\begin{aligned}
A_t&=A_{t-1}+\boldsymbol{r}_t\boldsymbol{r}_t^\top,\\
\boldsymbol{w}_{t+1}
&=\Pi_{\mathbb R_+^d}^{A_t}
\left(\boldsymbol{w}_t+A_t^{-1}\boldsymbol{r}_t\right).
\end{aligned}}
\tag{1}
$$

Here $$\Pi_C^A$$ returns the closest point in $$C$$ in the norm induced by $$A$$.

A common choice is $$A_0=\lambda I$$ with $$\lambda>0$$. We'll call the term $$\lambda I$$ the **ridge** and $$\lambda$$ the **ridge coefficient**. The sum of outer products can be singular, especially in the first few rounds. Adding the ridge shifts every eigenvalue up by $$\lambda$$, so we can always invert $$A_t$$. In the next section we'll take $$\lambda=1$$.

To see what the matrix does, let's write the mirror descent objective in terms of the step $$\boldsymbol{h}=\boldsymbol{w}-\boldsymbol{w}_t$$. Dropping the term $$-\langle\boldsymbol{r}_t,\boldsymbol{w}_t\rangle$$, which is constant with respect to $$\boldsymbol{h}$$, we minimize

$$
-\langle\boldsymbol{r}_t,\boldsymbol{h}\rangle
+\tfrac12\|\boldsymbol{h}\|_{A_t}^2
\qquad \text{subject to } \boldsymbol{w}_t+\boldsymbol{h}\ge 0.
$$

The first term rewards steps in the direction of the current regret vector. The second penalizes moving away from the current iterate. How much does a step cost? Expanding the quadratic term gives

$$
\tfrac12\|\boldsymbol{h}\|_{A_t}^2
=\tfrac12\|\boldsymbol{h}\|_{A_0}^2
+\tfrac12\sum_{s=1}^t\langle\boldsymbol{r}_s,\boldsymbol{h}\rangle^2.
$$

A move becomes expensive if it has a large inner product with many of the past regret vectors. In particular, two coordinates can become coupled. This has a slightly annoying consequence. We can't just set the negative coordinates to zero anymore.

## 2. Where did the 27/52 come from?

Take $$A_0=I$$. In our example $$\boldsymbol{r}_1=(1/2,-1/2)$$, so

$$
A_1=\frac14\begin{pmatrix}5&-1\\-1&5\end{pmatrix},
\qquad A_1^{-1}=\frac16\begin{pmatrix}5&1\\1&5\end{pmatrix}.
$$

Multiplying by the regret vector gives

$$
A_1^{-1}\boldsymbol{r}_1=(1/3,-1/3).
$$

Clipping would give $$(1/3,0)$$. Let's check whether this minimizes the mirror descent objective. We start with the RM+ objective from Section 1 and replace the squared Euclidean distance by the squared distance in the $$A_1$$ metric. Since $$\boldsymbol{w}_1=\boldsymbol{0}$$, we get

$$
\begin{aligned}
F_1(\boldsymbol{w})
&=-\langle\boldsymbol{r}_1,\boldsymbol{w}\rangle
+\tfrac12\|\boldsymbol{w}-\boldsymbol{w}_1\|_{A_1}^2\\
&=-\langle\boldsymbol{r}_1,\boldsymbol{w}\rangle
+\tfrac12\boldsymbol{w}^\top A_1\boldsymbol{w}.
\end{aligned}
$$

On the boundary $$\boldsymbol{w}=(a,0)$$ with $$a\ge 0$$, only the top-left entry of $$A_1$$ contributes to the quadratic term, so

$$
F_1(a,0)=-\frac a2+\frac12\cdot\frac54 a^2
=-\frac a2+\frac58a^2.
$$

Its minimum is at $$a=2/5$$, and increasing the second coordinate there only increases the objective. Hence $$\boldsymbol{w}_2=(2/5,0)$$. You might object that we play $$(1,0)$$ either way. True! The difference shows up one round later.

We now lose one point and the second expert loses zero, giving $$\boldsymbol{r}_2=(0,1)$$. Updating the matrix gives

$$
A_2=\frac14\begin{pmatrix}5&-1\\-1&9\end{pmatrix},
\qquad A_2^{-1}=\frac1{11}\begin{pmatrix}9&1\\1&5\end{pmatrix}.
$$

The step is just the second column of the inverse, and this time it keeps both weights nonnegative,

$$
A_2^{-1}\boldsymbol{r}_2=(1/11,5/11).
$$

Even though the instantaneous regret to the first expert is zero, **her weight goes up**. Adding the step to $$(2/5,0)$$ gives $$(27/55,25/55)$$ and therefore

$$
\boldsymbol{x}_3=(27/52,25/52).
$$


**What about the same derivation using FTRL?** We can actually use the same matrix in FTRL. Instead of measuring the distance from the last iterate, we regularize the cumulative loss on the cone around the origin. With step size one, the objective after round $$t$$ is

$$
F_t^{\rm FTRL}(\boldsymbol{w})
=\tfrac12\|\boldsymbol{w}\|_{A_t}^2
-\langle\sum_{s=1}^t\boldsymbol{r}_s,\boldsymbol{w}\rangle.
$$

On the first round we get exactly the same objective as before. On the second, the cumulative regret vector is $$(1/2,1/2)$$. Multiplying by $$A_2^{-1}$$ gives $$(5/11,3/11)$$, so FTRL puts $$5/8$$ on the first expert. That's three different answers to our opening question!


## 3. The term that doesn't telescope

Fix a comparator $$\boldsymbol{u}$$ on the simplex. Write $$z_t=\langle\boldsymbol{g}_t,\boldsymbol{x}_t-\boldsymbol{u}\rangle$$ for the regret on round $$t$$. We'll need just two identities,

$$
\langle\boldsymbol{r}_t,\boldsymbol{w}_t\rangle=0,
\qquad
\langle\boldsymbol{r}_t,\boldsymbol{u}\rangle=z_t.
\tag{2}
$$

The first follows because the weights are proportional to our distribution and our regret to ourselves is zero. The second follows because the comparator's coordinates sum to one.

We can use [the same argument as in Section 2 of *Conic lifting for the win*](/conic-blackwell-omd-ftrl/#2-ftrl-and-omd-on-a-cone) for both OMD and FTRL. With a constant learning rate $$\eta>0$$ and regularizer $$\|\boldsymbol{w}\|_{A_t}^2/2$$, completing the square on a cone $$C$$ gives

$$
\begin{aligned}
\text{OMD:}\quad \boldsymbol{w}_{t+1}
&=\Pi_C^{A_t}(\boldsymbol{w}_t+\eta A_t^{-1}\boldsymbol{r}_t),\\
\text{FTRL:}\quad \boldsymbol{w}_{t+1}
&=\Pi_C^{A_t}\left(\eta A_t^{-1}\sum_{s=1}^t\boldsymbol{r}_s\right).
\end{aligned}
$$

The earlier proof used Euclidean projection. Here $$\Pi_C^{A_t}$$ is still positively homogeneous, and identical predictions give identical feedback and hence identical matrices when we start with the same $$A_0$$. So for either update, changing $$\eta$$ from one to any positive constant simply multiplies the states by $$\eta$$. Each algorithm keeps its own predictions.

Let's continue with OMD on the nonnegative orthant. Since $$\boldsymbol{u}$$ is feasible, projecting can only decrease the squared distance to it in the current metric. Expanding the square and using (2) gives

$$
\begin{aligned}
\|\boldsymbol{u}-\boldsymbol{w}_{t+1}\|_{A_t}^2
&\le \|\boldsymbol{u}-\boldsymbol{w}_t-\eta A_t^{-1}\boldsymbol{r}_t\|_{A_t}^2\\
&=\|\boldsymbol{u}-\boldsymbol{w}_t\|_{A_t}^2
-2\eta z_t+\eta^2\boldsymbol{r}_t^\top A_t^{-1}\boldsymbol{r}_t.
\end{aligned}
$$

If we sum over $$t$$, the distance to $$\boldsymbol{w}_t$$ appears twice, once with $$A_t$$ and once with $$A_{t-1}$$. Write $$\boldsymbol{d}_t=\boldsymbol{u}-\boldsymbol{w}_t$$. By the definition of the weighted norm and the update $$A_t=A_{t-1}+\boldsymbol{r}_t\boldsymbol{r}_t^\top$$, we get

$$
\begin{aligned}
\|\boldsymbol{d}_t\|_{A_t}^2-\|\boldsymbol{d}_t\|_{A_{t-1}}^2
&=\boldsymbol{d}_t^\top(A_t-A_{t-1})\boldsymbol{d}_t\\
&=\boldsymbol{d}_t^\top\boldsymbol{r}_t\boldsymbol{r}_t^\top\boldsymbol{d}_t\\
&=\langle\boldsymbol{r}_t,\boldsymbol{d}_t\rangle^2\\
&=\bigl(\langle\boldsymbol{r}_t,\boldsymbol{u}\rangle
-\langle\boldsymbol{r}_t,\boldsymbol{w}_t\rangle\bigr)^2\\
&=(z_t-0)^2=z_t^2.
\end{aligned}
$$

The last step uses both identities in (2). The change in the metric contributes exactly the squared regret on round $$t$$.

We can now telescope, discard the final squared distance and use $$\boldsymbol{w}_1=\boldsymbol{0}$$. Writing $$V_T(\boldsymbol{u})=\sum_{t=1}^T z_t^2$$ and $$S_T=\sum_{t=1}^T\boldsymbol{r}_t^\top A_t^{-1}\boldsymbol{r}_t$$, we get

$$
\sum_{t=1}^T z_t
\le\frac{\|\boldsymbol{u}\|_{A_0}^2+V_T(\boldsymbol{u})}{2\eta}
+\frac{\eta}{2}S_T.
\tag{3}
$$

All the quantities in (3) apart from $$\eta$$ are the same for every learning rate. So we can run (1) once and take the infimum over $$\eta>0$$ separately for each comparator,

$$
\boxed{\sum_{t=1}^T z_t
\le\sqrt{\left(\|\boldsymbol{u}\|_{A_0}^2+V_T(\boldsymbol{u})\right)S_T}.}
$$

How big is $$S_T$$? Put $$q_t=\boldsymbol{r}_t^\top A_{t-1}^{-1}\boldsymbol{r}_t$$. This uses the inverse *before* the update, while the summand in $$S_T$$ uses the inverse *after* it. Applying Sherman-Morrison to $$A_t=A_{t-1}+\boldsymbol{r}_t\boldsymbol{r}_t^\top$$ gives

$$
A_t^{-1}
=A_{t-1}^{-1}
-\frac{A_{t-1}^{-1}\boldsymbol{r}_t\boldsymbol{r}_t^\top A_{t-1}^{-1}}
{1+q_t}.
$$

Multiply on the left by $$\boldsymbol{r}_t^\top$$ and on the right by $$\boldsymbol{r}_t$$. The numerator of the fraction becomes the product of two copies of $$q_t$$, so

$$
\boldsymbol{r}_t^\top A_t^{-1}\boldsymbol{r}_t
=q_t-\frac{q_t^2}{1+q_t}
=\frac{q_t}{1+q_t}.
$$

Now apply the [matrix determinant lemma](https://en.wikipedia.org/wiki/Matrix_determinant_lemma) to the same update. The denominator tells us exactly how much the determinant grows,

$$
\det A_t
=\det A_{t-1}\bigl(1+\boldsymbol{r}_t^\top A_{t-1}^{-1}\boldsymbol{r}_t\bigr)
=\det A_{t-1}(1+q_t).
$$

Since $$q_t\ge 0$$, we can bound the summand by the increase in the log determinant,

$$
\frac{q_t}{1+q_t}
\le \int_0^{q_t}\frac{ds}{1+s}
=\log(1+q_t)
=\log\det A_t-\log\det A_{t-1}.
$$

These terms telescope too. For $$A_0=\lambda I$$ with $$\lambda>0$$ and losses in $$[0,1]^d$$, each regret coordinate lies in $$[-1,1]$$. Applying the arithmetic-geometric mean inequality to the eigenvalues gives

$$
S_T\le\log\frac{\det A_T}{\det A_0}
\le d\log\left(1+\frac{\sum_{t=1}^T\|\boldsymbol{r}_t\|_2^2}{d\lambda}\right)
\le d\log(1+T/\lambda).
$$

If we immediately use $$V_T(\boldsymbol{u})\le T$$, we actually lose a logarithmic factor under the square root compared to ordinary RM+. The interesting case is when we can keep the sum of squared regrets around. In fact, sometimes we can cancel it altogether.

## 4. A second use for the learning rate

Suppose we predict a number $$x_t\in[0,1]$$ and observe an outcome $$b_t\in[0,1]$$. For the square loss $$f_t(x)=(x-b_t)^2$$, put $$g_t=2(x_t-b_t)$$ and $$z_t=g_t(x_t-u)$$. Expanding the square in the other direction gives

$$
\begin{aligned}
f_t(x_t)-f_t(u)
&=z_t-(x_t-u)^2\\
&\le z_t-\tfrac14 z_t^2,
\end{aligned}
$$

since $$\lvert g_t\rvert\le 2$$. We can play this game on the two-dimensional simplex by giving weight $$x_t$$ to the prediction one and the remaining weight to zero. Feed the algorithm the linear loss vector $$(g_t,0)$$ and compare to $$\boldsymbol{u}=(u,1-u)$$. The linearized regret in (3) is exactly the $$z_t$$ above.

Now look at (3) again. What happens if we pick $$\eta=2$$? The sum of squared regrets disappears!

$$
\sum_{t=1}^T(f_t(x_t)-f_t(u))
\le \frac14\|\boldsymbol{u}\|_{A_0}^2+S_T.
$$

With $$A_0=I$$ the two regret coordinates have magnitude at most two, so the same determinant argument bounds the right hand side by $$1/4+2\log(1+4T)$$.

More generally, for convex losses take $$\boldsymbol{g}_t\in\partial f_t(\boldsymbol{x}_t)$$. Whenever some $$\beta>0$$ satisfies

$$
f_t(\boldsymbol{x}_t)-f_t(\boldsymbol{u})
\le z_t-\frac\beta2 z_t^2
$$

on every round, choosing $$\eta=1/\beta$$ in (3) yields

$$
\boxed{
\operatorname{Reg}_T^f(\boldsymbol{u})
\le \frac\beta2\|\boldsymbol{u}\|_{A_0}^2+\frac{S_T}{2\beta}.}
$$

This gives logarithmic regret for bounded feedback in fixed dimension. We never had to tell the algorithm how much curvature there was. We didn't even have to tell it whether there was any.

### Does Online Newton Step need to know the curvature?

Let's compare with [the original Online Newton Step (ONS) algorithm of Hazan, Agarwal and Kale](https://gwern.net/doc/statistics/decision/2007-hazan.pdf#page=8). ONS works directly on the decision set $$K$$. Writing $$B_0=\epsilon I$$ for its initial matrix, the update is

$$
\begin{aligned}
B_t&=B_{t-1}+\boldsymbol{g}_t\boldsymbol{g}_t^\top,\\
\boldsymbol{x}_{t+1}
&=\Pi_K^{B_t}\left(\boldsymbol{x}_t-
\frac{1}{\beta}B_t^{-1}\boldsymbol{g}_t\right).
\end{aligned}
$$

There's our $$1/\beta$$ again! In ONS it appears in the update itself. For the standard logarithmic regret guarantee we need a valid positive lower bound on the curvature. We don't need the largest possible one. For example, if $$\exp(-\alpha f_t)$$ is concave, the gradients have norm at most $$G$$ and the domain has diameter $$D$$, the authors take

$$
\beta=\tfrac12\min\left\{\alpha,\frac{1}{4GD}\right\}.
$$

In Newton regret matching we chose $$1/\beta$$ only when reading off the bound. Scaling a point on the cone leaves the prediction unchanged. Scaling a step in the original decision set can change the very next prediction. We still have to choose $$A_0$$, and we pay for working on the cone with a different projection.

## 5. Beyond the simplex

There's very little of the simplex left in the proof. We used a homogeneous projection, a normalization and the two identities in (2). We already have all three from [conic lifting](/conic-blackwell-omd-ftrl/).

For a nonempty compact convex set $$K\subset\mathbb R^d$$, take

$$
C_K=\{a(1,\boldsymbol{x}):a\ge0,\ \boldsymbol{x}\in K\}.
$$

Decode $$\boldsymbol{w}_t=(a_t,\boldsymbol{b}_t)$$ as $$\boldsymbol{x}_t=\boldsymbol{b}_t/a_t$$, using a fixed point of $$K$$ at the origin. Set

$$
\boldsymbol{r}_t=(\langle\boldsymbol{g}_t,\boldsymbol{x}_t\rangle,-\boldsymbol{g}_t),
\qquad \boldsymbol{v}=(1,\boldsymbol{u}).
$$

Then $$\langle\boldsymbol{r}_t,\boldsymbol{w}_t\rangle=0$$ and $$\langle\boldsymbol{r}_t,\boldsymbol{v}\rangle=z_t$$. Run (1) on $$C_K$$ in dimension $$d+1$$ and replace $$\|\boldsymbol{u}\|_{A_0}^2$$ in the bounds by $$\|\boldsymbol{v}\|_{A_0}^2$$. That's it.

Of course, computing the projection is another story. Even with two experts we had to think twice before clipping a negative weight. The bounds above assume exact projections on a fixed cone and a fixed initial matrix. If we also change the ridge over time, the difference between consecutive matrices picks up an extra term, and the neat little calculation in Section 3 no longer gives just $$z_t^2$$.

## 6. We can still track a moving comparator

In [the post on RM and RM+](/regret-matching-omd-ftrl/#sec-dynamicregret) we measured how far the comparator moved on the simplex. Let's do the same for any fixed compact convex set $$K$$ from Section 5. Take any sequence $$\boldsymbol{u}_1,\ldots,\boldsymbol{u}_T\in K$$ and lift each comparator to $$\boldsymbol{v}_t=(1,\boldsymbol{u}_t)$$. By convexity,

$$
\begin{aligned}
R_T^{\rm dyn}
&=\sum_{t=1}^T\left(f_t(\boldsymbol{x}_t)-f_t(\boldsymbol{u}_t)\right)\\
&\le\sum_{t=1}^T\langle\boldsymbol{r}_t,\boldsymbol{v}_t\rangle.
\end{aligned}
$$

Let's run Newton OMD with $$\eta=1$$. The trick is to keep track of $$\boldsymbol{p}_t=A_{t-1}\boldsymbol{w}_t$$. By (2),

$$
A_t\boldsymbol{w}_t
=A_{t-1}\boldsymbol{w}_t
+\boldsymbol{r}_t\langle\boldsymbol{r}_t,\boldsymbol{w}_t\rangle
=\boldsymbol{p}_t.
$$

On the orthant we could increase any coordinate of the minimizer. What can we do on a general convex cone? **Add any other point of the cone.** In particular, $$\boldsymbol{w}_{t+1}+s\boldsymbol{v}_t$$ is feasible for every $$s\ge 0$$. Since the mirror descent objective is minimized at $$s=0$$ along this ray, its right derivative there is nonnegative,

$$
\begin{aligned}
0&\le\langle A_t(\boldsymbol{w}_{t+1}-\boldsymbol{w}_t)
-\boldsymbol{r}_t,\boldsymbol{v}_t\rangle\\
&=\langle\boldsymbol{p}_{t+1}-\boldsymbol{p}_t-\boldsymbol{r}_t,\boldsymbol{v}_t\rangle.
\end{aligned}
$$

Summing and using $$\boldsymbol{p}_1=\boldsymbol{0}$$ gives

$$
\begin{aligned}
R_T^{\rm dyn}
&\le\sum_{t=1}^T\langle\boldsymbol{p}_{t+1}-\boldsymbol{p}_t,\boldsymbol{v}_t\rangle\\
&=\langle\boldsymbol{p}_{T+1},\boldsymbol{v}_T\rangle
+\sum_{t=1}^{T-1}\langle\boldsymbol{p}_{t+1},\boldsymbol{v}_t-\boldsymbol{v}_{t+1}\rangle.
\end{aligned}
$$

How big can $$\boldsymbol{p}_{t+1}$$ get? Apply the projection inequality from Section 3 with the origin as the comparison point. Both the cross term and the change in the squared norm of $$\boldsymbol{w}_t$$ vanish by (2), so

$$
\|\boldsymbol{w}_{t+1}\|_{A_t}^2
\le \|\boldsymbol{w}_t\|_{A_{t-1}}^2
+\boldsymbol{r}_t^\top A_t^{-1}\boldsymbol{r}_t.
$$

Thus $$\|\boldsymbol{p}_{t+1}\|_{A_t^{-1}}=\|\boldsymbol{w}_{t+1}\|_{A_t}\le\sqrt{S_t}$$. Cauchy-Schwarz in each round's metric gives

$$
\boxed{
R_T^{\rm dyn}\le
\sqrt{S_T}\|\boldsymbol{v}_T\|_{A_T}
+\sum_{t=1}^{T-1}\sqrt{S_t}\,
\|\boldsymbol{v}_{t+1}-\boldsymbol{v}_t\|_{A_t}.}
$$

As a sanity check, take a fixed comparator. The sum disappears and $$\|\boldsymbol{v}\|_{A_T}^2=\|\boldsymbol{v}\|_{A_0}^2+V_T(\boldsymbol{u})$$. We recover exactly the second-order bound from Section 3!

How does this relate to the distance traveled in the original decision set? Both lifted comparators have height one. So if $$\boldsymbol{h}_t=\boldsymbol{u}_{t+1}-\boldsymbol{u}_t$$ and $$A_0=\lambda I$$, we get

$$
\begin{aligned}
\|\boldsymbol{v}_{t+1}-\boldsymbol{v}_t\|_{A_t}^2
&=\|(0,\boldsymbol{h}_t)\|_{A_t}^2\\
&=\lambda\|\boldsymbol{h}_t\|_2^2
+\sum_{s=1}^t\langle\boldsymbol{g}_s,\boldsymbol{h}_t\rangle^2\\
&\le(\lambda+tG^2)\|\boldsymbol{h}_t\|_2^2,
\end{aligned}
$$

where $$\|\boldsymbol{g}_t\|_2\le G$$. Write $$P_T=\sum_{t<T}\|\boldsymbol{h}_t\|_2$$, let $$D$$ be the diameter of $$K$$ and put $$L=\sup_{\boldsymbol{x}\in K}\|\boldsymbol{x}\|_2$$. Comparing to the final point on every round gives $$\|\boldsymbol{v}_T\|_{A_T}^2\le\lambda(1+L^2)+TG^2D^2$$. Putting everything together,

$$
R_T^{\rm dyn}\le\sqrt{S_T}\left(
\sqrt{\lambda(1+L^2)+TG^2D^2}
+\sqrt{\lambda+TG^2}\,P_T\right).
$$

Since $$\|\boldsymbol{r}_t\|_2^2\le(1+L^2)G^2$$, the determinant argument in Section 3 gives $$S_T\le(d+1)\log(1+T(1+L^2)G^2/((d+1)\lambda))$$. For fixed dimension, domain, gradient bound and ridge, this gives $$O((1+P_T)\sqrt{T\log(1+T)})$$ dynamic regret.

In particular, if the comparator switches $$k$$ times, then $$P_T\le kD$$. Newton OMD therefore has sublinear regret for any fixed number of switches. Does that also hold for the FTRL derived derivation? Based on the original FTRL algo, I would say no. Let's repeat [the one-switch example for ordinary RM](/regret-matching-omd-ftrl/#sec-dynamicregret). Start uniformly with $$A_0=I$$ and give the experts losses $$(0,1)$$ for $$m$$ rounds, followed by $$(1,0)$$ for $$m$$ rounds. After the first round we play the first expert exclusively. As long as we keep doing so, only the second regret coordinate changes. After $$j$$ rounds of the second half the cumulative regret vector is

$$
(1/2,-m+1/2+j).
$$

Why do we keep playing the first expert? The first column of the matrix stays $$(5/4,-1/4)^\top$$. At $$(2/5,0)$$ the gradient of the FTRL objective is therefore $$(0,m-j-3/5)$$, which satisfies the optimality conditions for every $$0\le j<m$$. The same check holds throughout the first half by replacing $$m$$ with the number of rounds played and taking $$j=0$$. So we lose all $$m$$ rounds after the switch. The comparator that switches once loses nothing.


## 7. Is Newton regret matching scale-free?

Let's go back to our two experts one last time. Suppose I tell you that the losses were actually $$(0,2)$$ and $$(2,0)$$. Would you change your prediction for round three?

Ordinary RM+ wouldn't. Multiplying all losses by the same constant $$c>0$$ multiplies all the weights by $$c$$, which cancels when we normalize. In Section 3 we saw that Newton regret matching ignores a constant learning rate. Isn't doubling the loss the same as doubling the learning rate?

Well, the loss also enters the matrix! As long as the predictions agree, the rescaled regrets are $$\boldsymbol{r}'_t=c\boldsymbol{r}_t$$. Keeping the same initial matrix gives

$$
A'_t=A_0+c^2\sum_{s=1}^t\boldsymbol{r}_s\boldsymbol{r}_s^\top
=c^2 A_t+(1-c^2)A_0.
$$

Let's see what that extra term does. With $$A_0=I$$ and the doubled losses, the first-round objective on the boundary from Section 2 is now $$-a+a^2$$. So Newton OMD gives $$\boldsymbol{w}'_2=(1/2,0)$$. We still follow the first expert exclusively, which gives $$\boldsymbol{r}'_2=(0,2)$$. On the next update we get

$$
A'_2=\begin{pmatrix}2&-1\\-1&6\end{pmatrix},
\qquad (A'_2)^{-1}\boldsymbol{r}'_2=(2/11,4/11).
$$

Adding the step gives $$(15/22,8/22)$$. Just by doubling the losses we've increased the first expert's share from $$27/52$$ to $$15/23$$!

**We want our _freedom_ back!** We need the initial matrix to scale with the outer products. One way is to keep playing the fallback until the first nonzero regret vector arrives, say on round $$\tau$$. Before taking that first step, set

$$
A_0=\lambda\|\boldsymbol{r}_\tau\|_2^2 I,\qquad \lambda>0,
$$

and keep this ridge fixed from then on. Now $$A'_0=c^2A_0$$. Assuming the predictions have agreed so far, we have

$$
A'_t=c^2 A_t,\qquad
(A'_t)^{-1}\boldsymbol{r}'_t
=\frac1c A_t^{-1}\boldsymbol{r}_t.
$$

Multiplying the projection objective by $$c^2$$ leaves its minimizer unchanged. So if $$\boldsymbol{w}'_t=\boldsymbol{w}_t/c$$, homogeneity gives

$$
\boldsymbol{w}'_{t+1}
=\Pi_C^{c^2 A_t}\left(
\frac{\boldsymbol{w}_t+A_t^{-1}\boldsymbol{r}_t}{c}\right)
=\frac{\boldsymbol{w}_{t+1}}{c}.
$$

Both runs start at zero, so the predictions agree by induction. Curiously, doubling the losses now **halves** the weights. Ordinary RM+ doubles them. Normalization takes care of both.

The proof in Section 3 still works because the ridge stays fixed and all earlier regret vectors were zero. There's a practical catch though. What if the first nonzero regret vector is tiny compared to the ones that follow? We could end up solving a very ill-conditioned linear system.

{% endraw %}
