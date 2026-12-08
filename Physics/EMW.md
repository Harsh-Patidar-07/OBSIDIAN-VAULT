Angular frequency is $\omega = 2\pi f$, and angular wave number is $k = \frac{2\pi}{\lambda}$.


---

# Displacement current saga

The fundamental definition of **displacement current ($I_d$)** comes directly from Gauss's Law and the rate of change of electric flux:

$$I_d = \varepsilon_0 \frac{d\Phi_E}{dt}$$

where:

- $\varepsilon_0 = 8.85 \times 10^{-12}\text{ C}^2/\text{N}\cdot\text{m}^2$ is the permittivity of free space.
    
- $\Phi_E = \vec{E} \cdot \vec{A}$ is the **electric flux** passing through the region.
    

### Where This Comes From (First Principles)

From Gauss's Law in electrostatics, the electric flux emerging from a charge $q$ is:

$$\Phi_E = \frac{q}{\varepsilon_0} \implies q = \varepsilon_0 \Phi_E$$

If you differentiate both sides with respect to time $t$:

$$\frac{dq}{dt} = \varepsilon_0 \frac{d\Phi_E}{dt}$$

Even when no physical electrons cross an empty gap (such as the space between two capacitor plates), a **changing electric flux** behaves identically to a real current—it creates a magnetic field around the gap just like a wire carrying current $\frac{dq}{dt}$ would.

### Deriving the Practical Circuit Forms

In exam problems, you rarely use $\frac{d\Phi_E}{dt}$ raw. Instead, you convert it using standard parallel-plate capacitor equations (plate area $A$, separation $d$, capacitance $C = \frac{\varepsilon_0 A}{d}$):

1. **In terms of Electric Field ($E$):**
    
    For a uniform electric field perpendicular to the plate area $A$, $\Phi_E = EA$:
    
    $$I_d = \varepsilon_0 A \frac{dE}{dt}$$
    
2. **In terms of Potential Difference ($V$):**
    
    Inside a parallel-plate capacitor, $E = \frac{V}{d}$. Substituting this in:
    
    $$I_d = \varepsilon_0 A \frac{d}{dt}\left(\frac{V}{d}\right) = \left(\frac{\varepsilon_0 A}{d}\right) \frac{dV}{dt}$$
    
    Since $\frac{\varepsilon_0 A}{d} = C$, this simplifies to the standard capacitor current relation:
    
    $$I_d = C \frac{dV}{dt}$$
    
3. **Connection to Wire Current ($I_c$):**
    
    Since charge on a capacitor is $q = CV$, differentiating gives $\frac{dq}{dt} = C \frac{dV}{dt}$. Therefore:
    
    $$I_c = I_d$$
    
    **Core intuition:** In a charging or discharging capacitor circuit, the conduction current $I_c$ flowing in the wires is **always equal** to the displacement current $I_d$ crossing the gap between the plates.
    

### Role in the Ampere–Maxwell Law

Maxwell added $I_d$ to Ampere's circuital law so it holds everywhere, even across capacitor gaps and in empty space:

$$\oint \vec{B} \cdot d\vec{l} = \mu_0 (I_c + I_d) = \mu_0 \left(I_c + \varepsilon_0 \frac{d\Phi_E}{dt}\right)$$

- **Inside a metal wire:** No significant changing electric flux, so $I_d = 0$ and the magnetic field comes purely from $I_c$.
    
- **Between capacitor plates (vacuum/air):** No charges physically jump across, so $I_c = 0$ and the magnetic field comes purely from $I_d$.
    
- **If a dielectric of constant $K$ fills the gap:** Replace $\varepsilon_0$ with $\varepsilon_0 K$, so $I_d = \varepsilon_0 K \frac{d\Phi_E}{dt} = C_{\text{medium}}\frac{dV}{dt}$.
    

### How to Pick the Right Formula in Problems

- Given **flux changing with time** ($\Phi_E(t)$) $\rightarrow$ use $I_d = \varepsilon_0 \frac{d\Phi_E}{dt}$.
    
- Given **electric field changing with time** ($E(t)$) over area $A$ $\rightarrow$ use $I_d = \varepsilon_0 A \frac{dE}{dt}$.
    
- Given **capacitance $C$ and rate of change of voltage** ($\frac{dV}{dt}$) $\rightarrow$ use $I_d = C \frac{dV}{dt}$.
    
- Given **current $I_c$ in the connecting wire** $\rightarrow$ $I_d = I_c$ directly, with zero calculation needed.


---

# Standard equations bruh ( Important, it has some important stuff in there )

**$E_x = E_0 \sin(\omega t + kx)$** (along with its cosine and minus-sign variations) is the **standard equation for a plane electromagnetic wave**.

And yes, there is a matching standard equation for the magnetic field right next to it, because an electromagnetic wave is just a synchronized pair of electric and magnetic waves carrying each other forward:

$$E_x = E_0 \sin(\omega t + kx)$$

$$B_y = B_0 \sin(\omega t + kx)$$

Both equations are directly in NCERT Class 12 Chapter 8 (usually written with $kx - \omega t$, which means the exact same thing physically—just traveling in the opposite direction).

### The 4 Rules Linking the $E$ and $B$ Equations

Whenever you see or write the pair of standard equations for an EM wave, four strict physical rules always connect them:

1. **Identical Wave Part (Same $\sin/\cos$, same $\omega$, same $k$):**
    
    Inside the brackets, $\vec{E}$ and $\vec{B}$ always have the **exact same phase**. If $E$ uses $\sin(\omega t + kx)$, then $B$ also uses $\sin(\omega t + kx)$. They reach their peaks and zeros at the exact same points in space and time.
    
2. **Amplitudes Are Locked Together:**
    
    The peak values $E_0$ and $B_0$ are never independent; they are fixed by the wave speed:
    
    - In vacuum: $E_0 = c B_0$
        
    - In a medium: $E_0 = v B_0$ (where $v = \frac{\omega}{k}$)
        
3. **Three Mutually Perpendicular Axes ($\vec{E} \perp \vec{B} \perp \text{Direction of travel}$):**
    
    Look at the letters used in the equation to read the 3D geometry immediately:
    
    - The **variable inside the bracket** ($x$, $y$, or $z$) tells you the **axis of wave travel**.
        
    - The **subscript on $E$** ($E_x$, $E_y$, or $E_z$) tells you the **axis of electric oscillation**.
        
    - The **subscript on $B$** ($B_x$, $B_y$, or $B_z$) must take the **remaining third axis**, following the right-hand cross-product rule:
        
        $$\hat{E} \times \hat{B} = \hat{v}\text{ (direction of wave propagation)}$$
        
4. **Sign Between $\omega t$ and $kx$ Gives $+ \text{ or } -$ Direction:**
    
    - **Opposite signs**—e.g., $\sin(\omega t - kx)$ or $\sin(kx - \omega t)$ $\rightarrow$ wave moves in the **$+x$ direction**.
        
    - **Same signs**—e.g., $\sin(\omega t + kx)$ $\rightarrow$ wave moves in the **$-x$ direction**.****


---

# Ball knowledge on Energy !important

- From electrostatics, energy per unit volume stored in an electric field is $u_E = \frac{1}{2}\varepsilon_0 E^2$.
    
- From magnetostatics, energy per unit volume stored in a magnetic field is $u_B = \frac{B^2}{2\mu_0}$.

In an EM wave, $B = \frac{E}{c}$ and $c^2 = \frac{1}{\mu_0 \varepsilon_0}$. Substituting these into $u_B$:

$$u_B = \frac{(E/c)^2}{2\mu_0} = \frac{E^2}{2\mu_0 \left(\frac{1}{\mu_0 \varepsilon_0}\right)} = \frac{1}{2}\varepsilon_0 E^2 = u_E$$

**Key insight:** An EM wave always splits its energy **50–50** between its electric and magnetic fields.

- Therefore, the **total** instantaneous energy density is:
    
    $$u_{\text{total}} = u_E + u_B = \frac{1}{2}\varepsilon_0 E^2 + \frac{1}{2}\varepsilon_0 E^2 = \varepsilon_0 E^2$$
    
- Taking the time average simply replaces $E^2$ with $E_{\text{rms}}^2$ (watch out for the trap of multiplying by an extra $\frac{1}{2}$—you only use $\frac{1}{2}\varepsilon_0 E_0^2$ when peak $E_0$ is given, because $E_{\text{rms}} = E_0/\sqrt{2}$):

---

# Another one ( permittivity and permeability )

| **Property**         | **Relative Permittivity (εr​, also called K)**                                                                            | **Relative Permeability (μr​)**                                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Which field?**     | **Electric field** ($\varepsilon$ literally looks like a curved **E**)                                                    | **Magnetic field** ($\mu$ is **M**u — **M** for magnetic)                                                                            |
| **Physical meaning** | How much a dielectric medium _weakens_ an electric field compared to vacuum (polarizing its molecules against the field). | How much a magnetic medium _supports or concentrates_ magnetic field lines compared to vacuum (like an iron core inside a solenoid). |
| **Base formula**     | $\varepsilon = \varepsilon_0 \varepsilon_r$                                                                               | $\mu = \mu_0 \mu_r$                                                                                                                  |

### How Both Control Wave Speed (First Principles)

In vacuum, the speed of an EM wave is set by free space's electric and magnetic constants:

$$c = \frac{1}{\sqrt{\mu_0 \varepsilon_0}}$$

When the wave enters any material medium, replace $\mu_0 \rightarrow \mu_0 \mu_r$ and $\varepsilon_0 \rightarrow \varepsilon_0 \varepsilon_r$:

$$v = \frac{1}{\sqrt{(\mu_0 \mu_r)(\varepsilon_0 \varepsilon_r)}} = \frac{1}{\sqrt{\mu_r \varepsilon_r}} \cdot \frac{1}{\sqrt{\mu_0 \varepsilon_0}} = \frac{c}{\sqrt{\mu_r \varepsilon_r}}$$

_(Note: Refractive index of any medium is just $n = \frac{c}{v} = \sqrt{\mu_r \varepsilon_r}$.)

---

# Important stuff ( vector relating between E, B, K )

### Check the Direction (Right-Hand Rule)

In any electromagnetic wave, the three mutually perpendicular unit vectors follow the cyclic cross-product order:

$$\hat{E} \times \hat{B} = \hat{K}$$

Imagine a standard coordinate set where $\hat{E} = \hat{i}$, $\hat{B} = \hat{j}$, and $\hat{K} = \hat{k}$ (since $\hat{i} \times \hat{j} = \hat{k}$). Taking the cross product $\hat{K} \times \hat{E}$ gives:

$$\hat{k} \times \hat{i} = \hat{j} = \hat{B}$$

So $\vec{K} \times \vec{E}$ points in the exact direction of $\vec{B}$ (and because $\vec{K} \perp \vec{E}$, its magnitude is $\vert{}\vec{K} \times \vec{E}\vert{} = K E \sin 90^\circ = K E$).

### Step 2: Fix the Magnitude

From the two standard EM wave relations you used earlier:

1. $B = \frac{E}{c}$
    
2. $c = \frac{\omega}{K} \implies \frac{1}{c} = \frac{K}{\omega}$
    

Substitute $\frac{1}{c} = \frac{K}{\omega}$ into $B = \frac{E}{c}$:

$$B = E \left(\frac{K}{\omega}\right) = \frac{1}{\omega}(KE)$$

Combine the magnitude $\frac{1}{\omega}(KE)$ with the direction $\hat{K} \times \hat{E}$:

$$\vec{B} = \frac{1}{\omega}(\vec{K} \times \vec{E})$$

---

