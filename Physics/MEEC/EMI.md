![[Pasted image 20261204220852.png]]


---

![[Pasted image 20261204221256.png]]![[Pasted image 20261204221303.png]]![[Pasted image 20261204221309.png]]

---

![[Pasted image 20261204221319.png]]


---

![[Pasted image 20261204221328.png]]


---

## EMF produced by a rotating solid disc in constant magnetic field

$$\mathcal{E} = \frac{1}{2} B \omega R^2$$

#### Quick Intuition Trap to Watch For

- **Between the center and ANY point on the rim:** $\mathcal{E} = \frac{1}{2} B \omega R^2 = 1.5\text{ V}$.
    
- **Between TWO opposite points on the rim (across a full diameter):** Since the entire outer rim is at the exact same electrical potential, the potential difference between any two points on the rim is **$0\text{ V}$**!

---

### Why This Is Gold for BITSAT & JEE (EMI + AC + SHM)

- **$\langle \sin(\omega t) \rangle_{\text{full cycle}} = 0$** and **$\langle \cos(\omega t) \rangle_{\text{full cycle}} = 0$** (positive half cancels negative half).
    
- **$\langle \sin^2(\omega t) \rangle_{\text{full cycle}} = \frac{1}{2}$** and **$\langle \cos^2(\omega t) \rangle_{\text{full cycle}} = \frac{1}{2}$** (squaring flips the negative half up, so it oscillates evenly between $0$ and $1$, centering right at $\frac{1}{2}$).
    
- That is also the exact reason **RMS voltage/current** has $\sqrt{2}$ in the denominator:
    
    $$I_{\text{rms}} = \sqrt{\langle I_0^2 \sin^2(\omega t) \rangle} = \sqrt{I_0^2 \cdot \frac{1}{2}} = \frac{I_0}{\sqrt{2}}$$

---

## Inductor 

$$V_L = V_{L,0} \, e^{-t/\tau}$$

- **$V_{L,0}$** = initial voltage across the inductor at $t = 0$ 
    
- **$\tau$** = time constant ($\frac{L}{R_{\text{eq}}}$)
    
- **$V_L$** = voltage across the inductor at time $t$ 


---

# Mutual Inductance saga

Even if Coil 1 is a giant loop the size of a room and Coil 2 is a tiny coin-sized loop at its center, the mutual inductance of Coil 1 on Coil 2 is strictly identical to the mutual inductance of Coil 2 on Coil 1. That is why your module writes a single symbol **$M$** without subscripts.

### 1. The ONE Master Recipe That Replaces All Those Formulas

Forget memorizing those 6 separate boxed formulas on your module's second page. Every single one of them comes from **one 3-step recipe**:

$$M = \frac{N_{\text{small}} \cdot B_{\text{big}} \cdot A_{\text{small}}}{I_{\text{big}}}$$

**Why you ALWAYS put current in the BIG coil and measure flux in the SMALL coil:**

- A **big coil** produces an almost uniform magnetic field $B_{\text{big}}$ across its center, making it effortless to multiply $B_{\text{big}} \times A_{\text{small}}$.
    
- If you tried to put current in the tiny coil instead, its magnetic field would curve wildly across the big coil, forcing you to do impossible 3D calculus. Because $M_{12} = M_{21}$, you are **always allowed to pick the easier direction**!
    

### 2. Watch This Single Recipe Generate Every Formula on Your Page

Look at how that single line produces every geometry shown in your module:

|**Geometry in Your Module**|**Step 1: BbigB_{\text{big}}Bbig​ (from outer/primary coil)**|**Step 2: AsmallA_{\text{small}}Asmall​ (area of inner coil)**|**Step 3: Plug into M=NsmallBbigAsmallIbigM = \frac{N_{\text{small}} B_{\text{big}} A_{\text{small}}}{I_{\text{big}}}M=Ibig​Nsmall​Bbig​Asmall​​**|
|---|---|---|---|
|**Two Co-axial Solenoids** (length $l$, inner area $A_1$)|$B_{\text{big}} = \frac{\mu_0 N_1 I_1}{l}$|$A_{\text{small}} = A_1$|$M = \frac{N_2 \left(\frac{\mu_0 N_1 I_1}{l}\right) A_1}{I_1} = \frac{\mu_0 N_1 N_2 A_1}{l}$|
|**Two Concentric Circular Coils** ($r_1 \gg r_2$)|$B_{\text{big}} = \frac{\mu_0 N_1 I_1}{2 r_1}$|$A_{\text{small}} = \pi r_2^2$|$M = \frac{N_2 \left(\frac{\mu_0 N_1 I_1}{2 r_1}\right) (\pi r_2^2)}{I_1} = \frac{\mu_0 N_1 N_2 \pi r_2^2}{2 r_1}$|
|**Two Concentric Square Loops** ($a \gg b$, 1 turn each)|$B_{\text{big}} = 4 \cdot \frac{\mu_0 I_1}{4\pi (a/2)} \sin 45^\circ \propto \frac{\mu_0 I_1}{a}$|$A_{\text{small}} = b^2$|$M \propto \frac{b^2}{a}$|
|**Circular Loop ($r$) Inside Square Loop ($a$)** ($a \gg r$)|$B_{\text{big}} \propto \frac{\mu_0 I_1}{a}$|$A_{\text{small}} = \pi r^2$|$M \propto \frac{r^2}{a}$|

_(Notice: You never have to memorize $M \propto \frac{b^2}{a}$ or $M \propto \frac{r^2}{a}$—it is literally just $B_{\text{big}} \propto \frac{1}{\text{big size}}$ multiplied by $A_{\text{small}} \propto (\text{small size})^2$!)_

### 3. When to Use Which Formula in Problems (Only 3 Situations Exist)

Whenever you see a Mutual Inductance question, check what information is given and pick the matching equation:

1. **Given Geometry (radii, turns, length) $\rightarrow$ Use the 3-step recipe:**
    
    $$M = \frac{N_{\text{small}} B_{\text{big}} A_{\text{small}}}{I_{\text{big}}}$$
    
2. **Given Changing Current ($\frac{dI_1}{dt}$) and Asked for Induced EMF ($\mathcal{E}_2$) $\rightarrow$ Use Faraday's Law:**
    
    $$\mathcal{E}_2 = -M \frac{dI_1}{dt}$$
    
    _(This works both ways: changing $I_1$ induces $\mathcal{E}_2 = -M\frac{dI_1}{dt}$ in coil 2, and changing $I_2$ induces $\mathcal{E}_1 = -M\frac{dI_2}{dt}$ in coil 1.)_
    
3. **Given Individual Self-Inductances ($L_1$ and $L_2$) $\rightarrow$ Use Coupling Factor $K$:**
    
    $$M = K \sqrt{L_1 L_2} \qquad (0 \le K \le 1)$$
    
    - **$K = 1$ (Ideal coupling):** All flux from Coil 1 passes through Coil 2 (e.g., tightly wound co-axial coils on the same iron core) $\implies M_{\max} = \sqrt{L_1 L_2}$.
        
    - **$K = 0$ (Zero coupling):** Coils are placed **perpendicular ($90^\circ$)** to each other so magnetic field lines from Coil 1 skim parallel to Coil 2 without piercing its area $\implies M = 0$.
        

### 4. Bonus: Why $M_{\max} = \sqrt{L_1 L_2}$ Comes From First Principles

Look at the co-axial solenoid formulas you already derived:

- $L_1 = \frac{\mu_0 N_1^2 A}{l}$
    
- $L_2 = \frac{\mu_0 N_2^2 A}{l}$
    

Multiply $L_1$ and $L_2$ together and take the square root:

$$\sqrt{L_1 L_2} = \sqrt{\left(\frac{\mu_0 N_1^2 A}{l}\right)\left(\frac{\mu_0 N_2^2 A}{l}\right)} = \frac{\mu_0 N_1 N_2 A}{l} = M$$

That's why $M = K\sqrt{L_1 L_2}$ isn't a random formula—it's just the geometric mean of $L_1$ and $L_2$ scaled by the fraction $K$ of flux that actually reaches the second coil.



---

