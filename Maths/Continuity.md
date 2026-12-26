Subtracting two continuous functions ($g(x) - h(x)$) **always** produces a continuous function
Adding two continuous functions ($g(x) + h(x)$) **always** produces a continuous function (at every point where both are continuous)


---

|**Operation**|**Result at $x = a$**|**Watch out for**|
|---|---|---|
|**Addition** $g(x) + h(x)$|Always continuous|Nothing|
|**Subtraction** $g(x) - h(x)$|Always continuous|Nothing|
|**Multiplication** $g(x) \cdot h(x)$|Always continuous|Nothing|
|**Division** $\dfrac{g(x)}{h(x)}$|Continuous|**Only breaks if** **$h(a) = 0$**|
|**Composition** $g(h(x))$|Always continuous|(As long as $h$ is continuous at $a$ and $g$ is continuous at $h(a)$)|

---

# Differentiability : How to find

### Example 1: Smooth handoff (Differentiable)

$$f(x) = \begin{cases} x^2, & x \le 1 \\ 2x - 1, & x > 1 \end{cases}$$

**Step 1: Check continuity first (do they even touch at** **$x = 1$****?)**

- Left side ($x \le 1$): plug in $1 \implies (1)^2 = \mathbf{1}$
    
- Right side ($x > 1$): plug in $1 \implies 2(1) - 1 = \mathbf{1}$

They both hit $1$, so there is **no gap or jump**. We are allowed to move to Step 2.

**Step 2: Differentiate both pieces normally and plug in** **$x = 1$**

- Left piece: $f(x) = x^2 \implies f'(x) = 2x$. Plug in $1$:
    
    $$\text{LHD} = 2(1) = \mathbf{2}$$
- Right piece: $f(x) = 2x - 1 \implies f'(x) = 2$. Plug in $1$:
    
    $$\text{RHD} = \mathbf{2}$$

Since $\text{LHD} = \text{RHD} = 2$, the parabola $x^2$ hands off smoothly into the straight line $2x - 1$ at the exact same angle. No sharp corner $\implies$ **$f(x)$** **is differentiable at** **$x = 1$**.

_(Notice we completely skipped the ugly_ _$\frac{f(x) - f(a)}{x - a}$_ _limit formula—and got the exact same answer in 10 seconds.)_

### Example 2: Sharp corner (NOT Differentiable)

$$f(x) = \begin{cases} x^2, & x \le 1 \\ 5x - 4, & x > 1 \end{cases}$$

**Step 1: Check continuity at** **$x = 1$**

- Left side: $(1)^2 = \mathbf{1}$
    
- Right side: $5(1) - 4 = \mathbf{1}$

Still connected! So it **is continuous** at $x = 1$.

**Step 2: Differentiate both pieces normally and plug in** **$x = 1$**

- Left piece: $f'(x) = 2x \implies \text{LHD} = 2(1) = \mathbf{2}$
    
- Right piece: $f'(x) = 5 \implies \text{RHD} = \mathbf{5}$

Here $\text{LHD} \neq \text{RHD}$ ($2 \neq 5$). The curve arrives from the left with a slope of $2$, then suddenly snaps to a steeper slope of $5$. That creates a sharp corner $\implies$ **$f(x)$** **is NOT differentiable at** **$x = 1$**.

### The One Trap to Never Forget

Always do **Step 1 (continuity)** before differentiating. For example, if you had $x^2$ (for $x \le 1$) and $2x + 10$ (for $x > 1$):

- Their derivatives both equal $2$!
    
- **But** at $x = 1$, the left side is at height $1$ and the right side is at height $12$. There's a huge vertical jump, so it is **not differentiable**—matching slopes only counts if the two pieces actually touch first.

### The Exact Procedure to Check Differentiability at $x = a$

1. **Check continuity first.** If $\lim_{x \to a^-} f(x)$, $\lim_{x \to a^+} f(x)$, and $f(a)$ don't all equal the same finite number, stop immediately. A broken graph can't have a slope there, so it is **not differentiable**.
    
2. **Calculate the slope from the left (LHD) and the right (RHD).** Use the standard rise-over-run formula $\frac{y_2 - y_1}{x_2 - x_1}$ between the point $(a, f(a))$ and a nearby point $(x, f(x))$:
    
    $$\text{LHD} = \lim_{x \to a^-} \frac{f(x) - f(a)}{x - a}, \qquad \text{RHD} = \lim_{x \to a^+} \frac{f(x) - f(a)}{x - a}$$
3. **Check all 3 pass conditions.** For $f(x)$ to be **differentiable at** **$x = a$**, the LHD and RHD must be:
    
    - **Defined** (each settles on one single value—no endless oscillation)
        
    - **Finite** (no $+\infty$ or $-\infty$)
        
    - **Equal** ($\text{LHD} = \text{RHD}$)
    
    If _any_ of those three fail, the function is **not differentiable** at $x = a$



---

**Nothing breaks when the numerator is** **$0$** — as long as the denominator isn't $0$ at the same time.

Think of the basic rule of division:

- **$\dfrac{0}{5} = 0$** $\rightarrow$ completely legal. The function just has a height of $0$ there (it crosses the $x$-axis). No hole, no jump, completely continuous.
    
- **$\dfrac{5}{0}$** $\rightarrow$ illegal (division by zero).
    
- **$\dfrac{0}{0}$** $\rightarrow$ _still_ illegal (division by zero).


---

> if a function isn't continuous at a point, it can never be differentiable (derivable) there.


---

# Keep in mind 

### Method 1: Your Way (The Derivative Shortcut)

1. **Check continuity first (mandatory trap check):** Plug the split point into both pieces. Here $e^0 = 1$ and $1 - 0 = 1$, so they connect. _(If they don't connect, stop immediately—it's automatically_ **_not differentiable_**_. Never skip this step, because two disconnected pieces can still have the same slope.)_
    
2. **Differentiate each piece separately:**
    
    - $\frac{d}{dx}(e^x) = e^x \xrightarrow{x = 0} \mathbf{1}$
        
    - $\frac{d}{dx}(1 - x) = \mathbf{-1}$
    
3. **Compare:** Since $1 \neq -1$, there is a sharp corner at $x = 0 \implies$ **not differentiable**.

### Method 2: The Other Way (First Principles / LHD & RHD)

This is the official slope definition. You compare the slope coming from the left (**LHD**) and the slope coming from the right (**RHD**) at $x = a$:

$$\text{LHD} = \lim_{x \to a^-} \frac{f(x) - f(a)}{x - a}, \qquad \text{RHD} = \lim_{x \to a^+} \frac{f(x) - f(a)}{x - a}$$

Using $a = 0$ and $f(0) = 1$:

- **$e^x$** **side:**
    
    $$\lim_{x \to 0} \frac{e^x - 1}{x - 0} = \lim_{x \to 0} \frac{e^x - 1}{x} = \mathbf{1} \quad \text{(standard limit or L'Hôpital's)}$$
- **$1 - x$** **side:**
    
    $$\lim_{x \to 0} \frac{(1 - x) - 1}{x - 0} = \lim_{x \to 0} \frac{-x}{x} = \mathbf{-1}$$

Since $\text{LHD} \neq \text{RHD}$ ($1 \neq -1$), $f$ is **not differentiable** at $x = 0$.

### When to use which

- **Use Method 1 (your shortcut)** on normal piecewise polynomials, trig, or $e^x$—just always verify continuity first.
    
- **Use Method 2 (LHD/RHD)** when a function has weird behavior at the point itself (like $x^p \sin(1/x)$, modulus bars, or greatest integer $[x]$) where blindly differentiating a formula can mislead you. _(Also, if you want me to check the exact screenshot with_ _$e^x$_ _and_ _$1 - x$__, feel free to drop it in—it didn't attach to this message.)_



---

