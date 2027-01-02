### A good question and a good important concept to solve it

>Q. Find the approximate value of $\tan 46^\circ$ (take $\pi = 22/7$).

Use the standard **linear approximation (differentials)** formula:

$$f(x + \Delta x) \approx f(x) + f'(x)\,\Delta x$$


---

![[Pasted image 20270101213950.png]]


---

## Rolle's theorem application

> Q. If $2a + 3b + 6c = 0$, then at least one root of $ax^2 + bx + c = 0$ lies in which interval?

- **Key idea (Rolle's Theorem in reverse):** Whenever you're asked to show a polynomial has a root in an interval, think of it as the **derivative** of another function $F(x)$.
    
- Integrate $ax^2 + bx + c$ to build $F(x)$:
    
    $$F(x) = \frac{a}{3}x^3 + \frac{b}{2}x^2 + cx$$
- Now check the endpoints of $(0, 1)$:
    
    - $F(0) = 0$
        
    - $F(1) = \frac{a}{3} + \frac{b}{2} + c = \frac{2a + 3b + 6c}{6} = \frac{0}{6} = 0$
    
- Because $F(x)$ is a polynomial, it is continuous on $[0, 1]$, differentiable on $(0, 1)$, and $F(0) = F(1) = 0$.
    
- By **Rolle's Theorem**, if a smooth curve starts and ends at the same height, its slope must hit $0$ at least once in between: $F'(x) = 0$, which means $ax^2 + bx + c = 0$ has at least one root in $(0, 1)$.

**Answer:** **(A)** **$(0, 1)$**


---

