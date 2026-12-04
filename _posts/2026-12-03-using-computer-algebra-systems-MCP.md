---
title: "Using Computer Algebra Systems as an MCP server for Gen AI"
date: 2026-12-29
permalink: /posts/2026/12/using-computer-algebra-systems-MCP/
tags:
  - "generative AI"
  - "MCP"
  - "operations research"
  - "Computer Algebra Systems"
  - "Julia language"
  - mathematics
---
In my explorations with Julia (I am doing the Advent of Code 2026 using Julia) I discovered that there was a standard way of making an MCP server that used Julia libraries. [ModelContextProtocol.jl](https://github.com/JuliaServices/ModelContextProtocol.jl) 
What this means I can connect a Gen AI model to a CAS, and it will use the CAS to do real math, not just guess at the mathematics.

In addition, going back to my earlier explorations, there are standard instructions on creating an MCP server with [Giac.jl](https://discourse.julialang.org/t/ann-giac-jl-julia-interface-to-the-giac-computer-algebra-system/136681/9)
And with a little bit of AI help, I set up an MCP server that had a description of 

"Evaluate a symbolic or numeric math expression using Giac (e.g. 'factor(x^2 - 1)', 'integrate(sin(x), x)', 'solve(x^2 - 2 = 0, x)')"

## Trial 1:  Use giac to find the solution

Firing up the MCP server inside VS Code, I gave it the following prompt:

`using giac find the critical point of the function $g⁡(𝑥,𝑦)=𝑥2+2⁢𝑥⁢𝑦−4⁢𝑦2+4⁢𝑥−6⁢𝑦+4$`

And it responded

```
Used MCP tool: giac/giac_eval

Using Giac on $g(x, y) = x^2 + 2xy - 4y^2 + 4x - 6y + 4$:

### 1. Gradient
$$g_x(x, y) = 2x + 2y + 4, \qquad g_y(x, y) = 2x - 8y - 6$$

### 2. Solve $\nabla g(x, y) = (0, 0)$
`solve([2*x + 2*y + 4 = 0, 2*x - 8*y - 6 = 0], [x, y])` → **`(-1, -1)`**

Value at the critical point:
$$g(-1, -1) = 5$$

### 3. Classification (Second Derivative Test)
`hessian(g, [x, y])` →
$$H_g(-1, -1) = \begin{pmatrix} 2 & 2 \\ 2 & -8 \end{pmatrix}, \qquad \det H_g = -20 < 0$$

Therefore, **$(-1, -1)$ is a saddle point** (with $g(-1, -1) = 5$).
```

Important note: the LLM is using the CAS to solve the problem, not trying to do this based on its training. Which means that if I gave it a math problem, it would use the CAS to derive the result and it is actually creditable.

## Trial 2: Use giac to derive a solution

Let's try again, but I want it to derive the answer. Note that I don't tell it to use Giac, but the MCP server with Giac is running.

`Find the critical point of the function 𝑓⁡(𝑥,𝑦)=√(4⁢𝑦2−9⁢𝑥2+24⁢𝑦+36⁢𝑥+36)`

Response:

```
Used MCP tool: giac/giac_eval

Let $g(x, y) = 4y^2 - 9x^2 + 24y + 36x + 36$, so $f(x, y) = \sqrt{g(x, y)}$.

### 1. Compute the Partial Derivatives
$$f_x(x, y) = \frac{-18x + 36}{2\sqrt{g(x, y)}} = \frac{-9(x - 2)}{\sqrt{g(x, y)}}, \qquad f_y(x, y) = \frac{8y + 24}{2\sqrt{g(x, y)}} = \frac{4(y + 3)}{\sqrt{g(x, y)}}$$

### 2. Solve $\nabla f(x, y) = (0, 0)$
Setting the numerators equal to zero (verified with Giac):
- $-9(x - 2) = 0 \implies x = 2$
- $4(y + 3) = 0 \implies y = -3$

Check that $(2, -3)$ lies in the interior of the domain:
$$g(2, -3) = 36 > 0 \implies f(2, -3) = \sqrt{36} = 6$$

### 3. Classification (Second Derivative Test)
The Hessian at $(2, -3)$ (from Giac) is:
$$H_f(2, -3) = \begin{pmatrix} -3/2 & 0 \\ 0 & 2/3 \end{pmatrix}$$
Since $\det H_f(2, -3) = (-3/2)(2/3) - 0^2 = -1 < 0$, the interior critical point **$(2, -3)$ is a saddle point** (with $f(2, -3) = 6$).

*(Note: On the domain boundary $4(y+3)^2 - 9(x-2)^2 + 36 = 0$, $f(x, y) = 0$ is the global minimum and $\nabla f$ does not exist.)*
```

So the LLM took the derivatives then verified it with Giac (presumably if it was wrong, it would have corrected the partial derivatives).  Then presented the answers showing its work.  It also provided commentary along the way.

## Trial 3.  Derive the equations for performance measures of a queueing system

Let's try something more complicated. How about a set of queueing models (because I am actually going to have to do this in the near future).


`using giac derive steady state performance measures for m/m/1 queues. Include a probability of exceeding a threshold time`

Output in the appendix after the reflection.

## Reflection

1. My fellow data scientists and I have always stated axiomatically "Gen AI does not do math" based on our observing errors in reading tables, creating charts, and even mathematical operations. But this is Gen AI using a Computer Algebra System, and CAS can do math, accurately.
2. This must be what all the math people are seeing when as Gen AI models are writing these proofs. Yes, Gen AI can hallucinate, but if it driving a CAS to check its results, then it may actually be right.  And the proof verification systems can guide the structure of the proof to make sure it is complete.
3. When I was teaching supply chain to graduate students, I had an exam question that had the students take a standard supply chain model (newsvendor, EOQ) and I would add a complication and they would have to derive the new version of the equation. That was supposed to be job security, because the textbook models don't work with the complications of the real world. This makes that type of exercise incredibly easy. All you need is to know what needs to be done, and the Gen AI with CAS can do it.

-----

# Appendix: Teaching Note: Steady-State Analysis of the $M/M/1$ Queue


## Learning Objectives

By the end of this note, you should be able to:

1.  Formulate the $M/M/1$ queue as a continuous-time birth–death Markov
    chain and state its stability condition.
2.  Derive the expected interarrival time $E[T_a]$ and expected service
    time $E[S]$ from their exponential densities.
3.  Derive closed-form expressions for the expected number of customers
    in the system ($L$) and in the queue ($L_q$).
4.  Apply Little’s Law (and verify via PASTA and the sojourn-time
    distribution) to obtain the expected time in the system ($W$) and
    expected wait in the queue ($W_q$).
5.  Derive the probabilities of exceeding a waiting-time threshold $t$
    in the queue ($P(W_q^{\text{rv}} > t)$) and in the system
    ($P(W^{\text{rv}} > t)$).
6.  Verify each symbolic step using the computer algebra system
    `Giac.jl`.

------------------------------------------------------------------------

## Model Setup and Assumptions

In Kendall’s notation, an **$M/M/1$** queueing system has:

- **$M$ (Markovian arrivals)**: Customers arrive according to a Poisson
  process with rate $\lambda > 0$. Equivalently, interarrival times
  $T_a$ are i.i.d. $\text{Exponential}(\lambda)$ with density
  $$f_{T_a}(t) = \lambda e^{-\lambda t}, \qquad t \ge 0.$$
- **$M$ (Markovian service)**: Service times $S$ are i.i.d.
  $\text{Exponential}(\mu)$ with service rate $\mu > 0$ and density
  $$f_S(t) = \mu e^{-\mu t}, \qquad t \ge 0,$$ independent of the
  arrival process.
- **$1$ (Single server)**: One server operates under a First-Come,
  First-Served (FCFS) discipline with infinite waiting-room capacity.

Define the **traffic intensity (server utilization)** as

$$\rho = \frac{\lambda}{\mu}.$$

For a steady-state (stationary) distribution to exist, arrivals must be
slower than service on average:

$$\rho < 1 \iff \lambda < \mu.$$

------------------------------------------------------------------------

## Expected Interarrival Time and Expected Service Time

For any exponential random variable $X \sim \text{Exponential}(r)$ with
rate $r > 0$, integration by parts gives:

$$E[X] = \int_0^{\infty} t \, r e^{-r t} \, dt = \left[-t e^{-r t}\right]_0^{\infty} + \int_0^{\infty} e^{-r t} \, dt = 0 + \frac{1}{r} = \frac{1}{r}.$$

Applying this to the arrival and service processes yields:

- **Expected interarrival time**:
  $$E[T_a] = \int_0^{\infty} t \, \lambda e^{-\lambda t} \, dt = \frac{1}{\lambda}$$
- **Expected service time**:
  $$E[S] = \int_0^{\infty} t \, \mu e^{-\mu t} \, dt = \frac{1}{\mu}$$

Let us load our helper script and verify these integrals symbolically
with `Giac.jl`:

``` julia
include("mm1_queue.jl")

d = derive_mm1()
println("E[T_a] = ", d.E_interarrival)
println("E[S]   = ", d.E_service)
```

    [ Info: GIAC wrapper library loaded from /home/louis/.julia/artifacts/4664bed85fed1ec1680b49e6eba35714839fdf4e/lib/libgiac_wrapper.so
    Trying integration by part
    No checks were made for singular points of antiderivative lambda*(-t*exp(-lambda*t)/lambda-1/lambda^2*exp(-lambda*t)) for definite integration in [0,+infinity]
    Trying integration by part
    No checks were made for singular points of antiderivative mu*(-t*exp(-mu*t)/mu-1/mu^2*exp(-mu*t)) for definite integration in [0,+infinity]
    Trying integration by part
    No checks were made for singular points of antiderivative (mu-lambda)*(t*exp((-mu+lambda)*t)/(-mu+lambda)-1/(lambda^2-2*lambda*mu+mu^2)*exp(lambda*t-mu*t)) for definite integration in [0,+infinity]
    No checks were made for singular points of antiderivative (mu-lambda)*exp((-mu+lambda)*x)/(-mu+lambda) for definite integration in [t,+infinity]
    No checks were made for singular points of antiderivative (mu-lambda)*exp((-mu+lambda)*x)/(-mu+lambda) for definite integration in [t,+infinity]
    No checks were made for singular points of antiderivative lambda/mu*exp((-mu+lambda)*t)/(-mu+lambda) for definite integration in [0,+infinity]
    No checks were made for singular points of antiderivative exp((-mu+lambda)*t)/(-mu+lambda) for definite integration in [0,+infinity]
    E[T_a] = 1/lambda
    E[S]   = 1/mu

------------------------------------------------------------------------

## Steady-State Distribution $P_n$

Let $N(t) \in \{0, 1, 2, \dots\}$ be the number of customers in the
system (in queue plus in service) at time $t$. Because both interarrival
and service times are memoryless, $\{N(t)\}$ is a birth–death chain with
constant birth rate $\lambda$ and constant death rate $\mu$:

<div style="display: flex; justify-content: center; margin: 1.25rem 0;">
<svg width="520" height="115" viewBox="0 0 520 115" xmlns="http://www.w3.org/2000/svg" font-family="serif" font-size="15">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#1f2937"/>
    </marker>
  </defs>
  <!-- States -->
  <circle cx="55"  cy="58" r="22" fill="#eff6ff" stroke="#1d4ed8" stroke-width="2"/>
  <circle cx="170" cy="58" r="22" fill="#eff6ff" stroke="#1d4ed8" stroke-width="2"/>
  <circle cx="285" cy="58" r="22" fill="#eff6ff" stroke="#1d4ed8" stroke-width="2"/>
  <circle cx="400" cy="58" r="22" fill="#eff6ff" stroke="#1d4ed8" stroke-width="2"/>
  <text x="55"  y="63" text-anchor="middle" font-weight="bold">0</text>
  <text x="170" y="63" text-anchor="middle" font-weight="bold">1</text>
  <text x="285" y="63" text-anchor="middle" font-weight="bold">2</text>
  <text x="400" y="63" text-anchor="middle" font-weight="bold">n</text>
  <text x="468" y="63" text-anchor="middle" font-size="20">…</text>
&#10;  <!-- Birth arrows (top) -->
  <path d="M 75 44 Q 112 18 150 44" fill="none" stroke="#1f2937" stroke-width="1.6" marker-end="url(#arrow)"/>
  <path d="M 190 44 Q 227 18 265 44" fill="none" stroke="#1f2937" stroke-width="1.6" marker-end="url(#arrow)"/>
  <path d="M 305 44 Q 342 18 380 44" fill="none" stroke="#1f2937" stroke-width="1.6" marker-end="url(#arrow)"/>
  <text x="112" y="23" text-anchor="middle" fill="#b91c1c">λ</text>
  <text x="227" y="23" text-anchor="middle" fill="#b91c1c">λ</text>
  <text x="342" y="23" text-anchor="middle" fill="#b91c1c">λ</text>
&#10;  <!-- Death arrows (bottom) -->
  <path d="M 150 72 Q 112 98 75 72" fill="none" stroke="#1f2937" stroke-width="1.6" marker-end="url(#arrow)"/>
  <path d="M 265 72 Q 227 98 190 72" fill="none" stroke="#1f2937" stroke-width="1.6" marker-end="url(#arrow)"/>
  <path d="M 380 72 Q 342 98 305 72" fill="none" stroke="#1f2937" stroke-width="1.6" marker-end="url(#arrow)"/>
  <text x="112" y="102" text-anchor="middle" fill="#047857">μ</text>
  <text x="227" y="102" text-anchor="middle" fill="#047857">μ</text>
  <text x="342" y="102" text-anchor="middle" fill="#047857">μ</text>
</svg>
</div>

Let $P_n = \lim_{t \to \infty} \mathbb{P}(N(t) = n)$. Across the cut
between states $n$ and $n+1$, the flow out of $\{0,\dots,n\}$ must equal
the flow into $\{0,\dots,n\}$ (detailed balance):

$$\lambda P_n = \mu P_{n+1} \implies P_{n+1} = \frac{\lambda}{\mu} P_n = \rho P_n, \qquad n = 0, 1, 2, \dots$$

By induction,

$$P_n = \rho^n P_0.$$

Using the normalization condition $\sum_{n=0}^{\infty} P_n = 1$ with
$0 < \rho < 1$:

$$P_0 \sum_{n=0}^{\infty} \rho^n = P_0 \cdot \frac{1}{1 - \rho} = 1 \implies P_0 = 1 - \rho.$$

Hence the steady-state number of customers in the system follows a
geometric distribution on $\{0, 1, 2, \dots\}$:

$$P_n = (1 - \rho)\rho^n, \qquad n = 0, 1, 2, \dots$$

``` julia
println("sum(rho^n, n=0..∞) = ", d.geom_sum)
println("P_0                = ", d.P0)
```

    sum(rho^n, n=0..∞) = -1/(rho-1)
    P_0                = -rho+1

*(Note: Giac prints $-\frac{1}{\rho - 1}$, which is algebraically
identical to $\frac{1}{1 - \rho}$.)*

------------------------------------------------------------------------

## Expected Number in the System ($L$)

By definition, the expected number of customers in the system is

$$L = E[N] = \sum_{n=0}^{\infty} n P_n = (1 - \rho) \sum_{n=0}^{\infty} n \rho^n.$$

To evaluate $\sum_{n=0}^{\infty} n \rho^n$ for $|\rho| < 1$,
differentiate the geometric series
$\sum_{n=0}^{\infty} \rho^n = (1 - \rho)^{-1}$ with respect to $\rho$
and multiply by $\rho$:

$$\sum_{n=1}^{\infty} n \rho^n = \rho \frac{d}{d\rho}\left(\frac{1}{1 - \rho}\right) = \frac{\rho}{(1 - \rho)^2}.$$

Substituting back:

$$L = (1 - \rho) \cdot \frac{\rho}{(1 - \rho)^2} = \frac{\rho}{1 - \rho}.$$

Substituting $\rho = \lambda / \mu$:

$$L = \frac{\lambda / \mu}{1 - \lambda / \mu} = \frac{\lambda}{\mu - \lambda}.$$

``` julia
println("L (in terms of rho)       = ", d.L_rho)
println("L (in terms of lambda,mu) = ", d.L_lm)
```

    L (in terms of rho)       = -rho/(rho-1)
    L (in terms of lambda,mu) = -lambda/(lambda-mu)

------------------------------------------------------------------------

## Expected Number in the Queue ($L_q$)

When there are $n \ge 1$ customers in the system, $1$ customer is in
service and $n - 1$ customers are waiting in the queue (when $n = 0$,
the queue is empty). Thus:

$$L_q = E[N_q] = \sum_{n=1}^{\infty} (n - 1) P_n = (1 - \rho) \sum_{n=1}^{\infty} (n - 1) \rho^n.$$

Split the sum into two terms:

$$\begin{aligned}
L_q &= \sum_{n=1}^{\infty} n P_n - \sum_{n=1}^{\infty} P_n \\
    &= L - (1 - P_0) \\
    &= \frac{\rho}{1 - \rho} - \rho \\
    &= \frac{\rho - \rho(1 - \rho)}{1 - \rho} = \frac{\rho^2}{1 - \rho}.
\end{aligned}$$

Substituting $\rho = \lambda / \mu$:

$$L_q = \frac{(\lambda/\mu)^2}{1 - \lambda/\mu} = \frac{\lambda^2}{\mu(\mu - \lambda)}.$$

Notice also the intuitive conservation identity:

$$L - L_q = \rho,$$

which is the expected number of customers currently in service (the
server is busy with probability $1 - P_0 = \rho$).

``` julia
println("L_q (in terms of rho)       = ", d.Lq_rho)
println("L_q (in terms of lambda,mu) = ", d.Lq_lm)
println("L - L_q                     = ", d.L_minus_Lq)
```

    L_q (in terms of rho)       = -rho^2/(rho-1)
    L_q (in terms of lambda,mu) = -lambda^2/(lambda*mu-mu^2)
    L - L_q                     = rho

------------------------------------------------------------------------

## Expected Wait (Sojourn Time) in the System ($W$)

### Method 1: Little’s Law

For any stable queueing system, **Little’s Law** relates the long-run
average number of customers in the system to the arrival rate and
average time in the system:

$$L = \lambda W \implies W = \frac{L}{\lambda} = \frac{1}{\lambda} \cdot \frac{\lambda}{\mu - \lambda} = \frac{1}{\mu - \lambda}.$$

### Method 2: PASTA and Memorylessness (Intuitive Check)

Because arrivals follow a Poisson process, **PASTA** (*Poisson Arrivals
See Time Averages*) ensures that an arriving customer observes the
steady-state distribution $P_n$, and therefore finds $L$ customers ahead
of them on average. By the memoryless property of the exponential
service time, the customer currently in service has remaining service
time with mean $1/\mu$, and each waiting customer (as well as the
arriving customer themselves) also requires mean service time $1/\mu$.
Hence:

$$W = \frac{L + 1}{\mu} = \frac{\frac{\lambda}{\mu - \lambda} + 1}{\mu} = \frac{1}{\mu - \lambda}.$$

In fact, one can show that the total time in the system $T_{\text{sys}}$
is itself $\text{Exponential}(\mu - \lambda)$ with PDF
$f_W(t) = (\mu - \lambda)e^{-(\mu - \lambda)t}$, whose mean is directly
$\frac{1}{\mu - \lambda}$.

``` julia
println("W (Little's Law) = ", d.W_lm)
println("W (PASTA check)  = ", d.W_pasta)
println("W (sojourn PDF)  = ", d.W_sojourn_pdf)
```

    W (Little's Law) = -1/(lambda-mu)
    W (PASTA check)  = -1/(lambda-mu)
    W (sojourn PDF)  = -1/(lambda-mu)

------------------------------------------------------------------------

## Expected Wait in the Queue ($W_q$)

The total time a customer spends in the system equals their waiting time
in the queue plus their service time:

$$W = W_q + E[S] = W_q + \frac{1}{\mu}.$$

Solving for $W_q$:

$$W_q = W - \frac{1}{\mu} = \frac{1}{\mu - \lambda} - \frac{1}{\mu} = \frac{\mu - (\mu - \lambda)}{\mu(\mu - \lambda)} = \frac{\lambda}{\mu(\mu - \lambda)} = \frac{\rho}{\mu - \lambda}.$$

Equivalently, by **Little’s Law applied to the queue**
($L_q = \lambda W_q$):

$$W_q = \frac{L_q}{\lambda} = \frac{1}{\lambda} \cdot \frac{\lambda^2}{\mu(\mu - \lambda)} = \frac{\lambda}{\mu(\mu - \lambda)}.$$

``` julia
println("W_q (Little's Law) = ", d.Wq_lm)
println("Check W - W_q      = ", d.W_minus_Wq)
```

    W_q (Little's Law) = -lambda/(lambda*mu-mu^2)
    Check W - W_q      = 1/mu

------------------------------------------------------------------------

## Probability of Waiting Over a Threshold Time $t$

Beyond averages, service-level targets often ask for the probability
that a customer’s wait exceeds a threshold $t \ge 0$.

### Queue Waiting Time Exceeding $t$: $P(W_q^{\text{rv}} > t)$

By PASTA, an arriving customer finds $N = 0$ with probability
$P_0 = 1 - \rho$ (no queue wait, $W_q^{\text{rv}} = 0$) and finds
$N = k \ge 1$ with probability $P_k = (1 - \rho)\rho^k$. Conditioned on
waiting ($N \ge 1$, probability $1 - P_0 = \rho$), the customer sees
$k \ge 1$ customers ahead with probability $(1 - \rho)\rho^{k-1}$ and
must wait for $k$ exponential($\mu$) service completions
($\text{Erlang}(k, \mu)$):

$$\begin{aligned}
f_{W_q \mid W_q > 0}(x) &= \sum_{k=1}^{\infty} (1 - \rho)\rho^{k-1} \frac{\mu^k x^{k-1} e^{-\mu x}}{(k - 1)!} \\
&= (1 - \rho)\mu e^{-\mu x} \sum_{j=0}^{\infty} \frac{(\rho \mu x)^j}{j!} \\
&= (1 - \rho)\mu e^{-\mu(1 - \rho)x} = (\mu - \lambda)e^{-(\mu - \lambda)x}, \qquad x > 0.
\end{aligned}$$

Integrating from $t$ to $+\infty$ and multiplying by
$P(W_q^{\text{rv}} > 0) = \rho$:

$$P(W_q^{\text{rv}} > t) = \rho \, e^{-(\mu - \lambda)t} = \rho \, e^{-\mu(1 - \rho)t}, \qquad t \ge 0.$$

### Total System Time Exceeding $t$: $P(W^{\text{rv}} > t)$

Because the total sojourn time $W^{\text{rv}} = W_q^{\text{rv}} + S$ is
$\text{Exponential}(\mu - \lambda)$ with density
$f_W(x) = (\mu - \lambda)e^{-(\mu - \lambda)x}$, its tail probability
is:

$$P(W^{\text{rv}} > t) = \int_t^{\infty} (\mu - \lambda)e^{-(\mu - \lambda)x}\,dx = e^{-(\mu - \lambda)t} = e^{-\mu(1 - \rho)t}, \qquad t \ge 0.$$

``` julia
println("f_{W_q|wait}(x) = ", d.f_Wq_cond)
println("P(W_q > t)      = ", d.P_Wq_gt_t)
println("P(W > t)        = ", d.P_W_gt_t)
println("∫P(W_q > t) dt  = ", d.check_Wq_tail)
println("∫P(W > t) dt    = ", d.check_W_tail)
```

    f_{W_q|wait}(x) = -lambda*exp(-mu*x)*exp(lambda*x)+mu*exp(-mu*x)*exp(lambda*x)
    P(W_q > t)      = lambda/mu*exp(lambda*t-mu*t)
    P(W > t)        = exp(lambda*t-mu*t)
    ∫P(W_q > t) dt  = -lambda/(lambda*mu-mu^2)
    ∫P(W > t) dt    = -1/(lambda-mu)

------------------------------------------------------------------------

## Summary of $M/M/1$ Formulas ($\rho = \lambda / \mu < 1$)

| Quantity | Symbol | In terms of $\rho$ and $\mu$ | In terms of $\lambda$ and $\mu$ |
|:---|:--:|:--:|:--:|
| Server utilization | $\rho$ | $\rho$ | $\dfrac{\lambda}{\mu}$ |
| Probability system is empty | $P_0$ | $1 - \rho$ | $1 - \dfrac{\lambda}{\mu}$ |
| Expected interarrival time | $E[T_a]$ | $\dfrac{1}{\rho \mu}$ | $\dfrac{1}{\lambda}$ |
| Expected service time | $E[S]$ | $\dfrac{1}{\mu}$ | $\dfrac{1}{\mu}$ |
| Expected number in system | $L$ | $\dfrac{\rho}{1 - \rho}$ | $\dfrac{\lambda}{\mu - \lambda}$ |
| Expected number in queue | $L_q$ | $\dfrac{\rho^2}{1 - \rho}$ | $\dfrac{\lambda^2}{\mu(\mu - \lambda)}$ |
| Expected wait in system | $W$ | $\dfrac{1}{\mu(1 - \rho)}$ | $\dfrac{1}{\mu - \lambda}$ |
| Expected wait in queue | $W_q$ | $\dfrac{\rho}{\mu(1 - \rho)}$ | $\dfrac{\lambda}{\mu(\mu - \lambda)}$ |
| Queue wait threshold ($t \ge 0$) | $P(W_q^{\text{rv}} > t)$ | $\rho\,e^{-\mu(1 - \rho)t}$ | $\dfrac{\lambda}{\mu}e^{-(\mu - \lambda)t}$ |
| System time threshold ($t \ge 0$) | $P(W^{\text{rv}} > t)$ | $e^{-\mu(1 - \rho)t}$ | $e^{-(\mu - \lambda)t}$ |

------------------------------------------------------------------------

## Worked Numerical Example

Suppose a single-server help desk receives calls according to a Poisson
process at rate $\lambda = 4$ calls/hour, and call durations are
exponentially distributed with service rate $\mu = 5$ calls/hour.
Suppose also we want the probability a caller waits more than **$t = 30$
minutes ($0.5$ hours)**.

``` julia
m = mm1_metrics(4, 5; t = 0.5)
r(x) = round(x; digits = 4)

println("Utilization (rho):                ", r(m.rho), " (80%)")
println("Idle probability (P_0):           ", r(m.P0), " (20%)")
println("Expected interarrival time E[T]:  ", r(m.E_interarrival), " hr (", r(m.E_interarrival * 60), " min)")
println("Expected service time E[S]:       ", r(m.E_service), " hr (", r(m.E_service * 60), " min)")
println("Expected number in system (L):    ", r(m.L), " customers")
println("Expected number in queue (L_q):   ", r(m.Lq), " customers")
println("Expected time in system (W):      ", r(m.W), " hr (", r(m.W * 60), " min)")
println("Expected wait in queue (W_q):     ", r(m.Wq), " hr (", r(m.Wq * 60), " min)")
println("P(W_q > 30 min):                  ", r(m.prob_wait_gt_t), " (", round(100 * m.prob_wait_gt_t; digits = 1), "%)")
println("P(W   > 30 min):                  ", r(m.prob_sys_gt_t), " (", round(100 * m.prob_sys_gt_t; digits = 1), "%)")
```

    Utilization (rho):                0.8 (80%)
    Idle probability (P_0):           0.2 (20%)
    Expected interarrival time E[T]:  0.25 hr (15.0 min)
    Expected service time E[S]:       0.2 hr (12.0 min)
    Expected number in system (L):    4.0 customers
    Expected number in queue (L_q):   3.2 customers
    Expected time in system (W):      1.0 hr (60.0 min)
    Expected wait in queue (W_q):     0.8 hr (48.0 min)
    P(W_q > 30 min):                  0.4852 (48.5%)
    P(W   > 30 min):                  0.6065 (60.7%)

**Interpretation:** Even though the server is idle $20\%$ of the time
($P_0 = 0.20$), the high utilization ($\rho = 0.80$) combined with
exponential variability causes an average of $L_q = 3.2$ callers waiting
in line and an average queue wait of $W_q = 48$ minutes — four times the
$12$-minute average service time. Moreover, **$48.5\%$ of callers wait
longer than $30$ minutes in the queue**
($P(W_q^{\text{rv}} > 0.5) = 0.8 e^{-0.5} \approx 0.4852$), and
**$60.7\%$ spend more than $30$ minutes total in the system**
($P(W^{\text{rv}} > 0.5) = e^{-0.5} \approx 0.6065$).

-----

