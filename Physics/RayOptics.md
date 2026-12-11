# R.I and its saga 

### The Base Formula (Absolute RI)

Since $n$ tells you _how many times slower_ light gets compared to vacuum:

$$n = \frac{c}{v} \quad \Longleftrightarrow \quad v = \frac{c}{n}$$

- **Intuition check:** Nothing beats $c$, so $v$ is always smaller than $c$. Therefore, absolute $n$ is **always greater than or equal to 1** ($n \ge 1$).

### The "Of vs. With Respect To" Rule (Relative RI)

Different books write relative refractive index in annoying notations ($n_{21}$, $_1n_2$, $\mu_{21}$). **Ignore the subscripts and read the English words.**

Whenever a question asks for **"Refractive index of $A$ with respect to $B$"**:

- **"Of $A$"** goes on **TOP**.
    
- **"With respect to $B$"** goes on the **BOTTOM**.
    

$$n_{\text{of } A \text{ wrt } B} = \frac{n_A}{n_B}$$

Now substitute $n_A = \frac{c}{v_A}$ and $n_B = \frac{c}{v_B}$ from first principles:

$$\frac{n_A}{n_B} = \frac{c / v_A}{c / v_B} = \frac{v_B}{v_A}$$

Because $n$ and $v$ are inversely proportional, the fraction flips when you switch from $n$ to $v$:

$$\frac{n_A}{n_B} = \frac{v_B}{v_A}$$

_(Bonus link for wave optics/dispersion: When light enters a new medium, its **frequency ($f$)** never changes because the source dictates the oscillation rate. Since $v = f\lambda$, wavelength scales the exact same way as speed: $\frac{n_A}{n_B} = \frac{v_B}{v_A} = \frac{\lambda_B}{\lambda_A}$.)_



---

# Image elongation on mirror axis

### Case 1: A Long Object (e.g., a rod of length $10\text{ cm}$)

**Rule:** Do **not** use any magnification shortcut. Treat the rod as two independent points—its **near end** and its **far end**—and solve the mirror formula twice.

1. Take the near end at position $u_1$ and use $\frac{1}{v_1} + \frac{1}{u_1} = \frac{1}{f}$ to find its image position $v_1$.
    
2. Take the far end at position $u_2$ and use $\frac{1}{v_2} + \frac{1}{u_2} = \frac{1}{f}$ to find its image position $v_2$.
    
3. Subtract to get the image length:
$$L_{\text{image}} = \vert{}v_2 - v_1\vert{}$$

### Case 2: A Very Small Object ($du \ll u$)

$$\text{Horizontal Magnification} = \frac{dv}{du} = -m^2$$


where ( m ) is vertical magnification, lol.

---

>"Optical density" simply refers to the **refractive index ($n$)** (mass density has nothing to do 
>with how light bends; it only explains why turpentine floats on water).


---


