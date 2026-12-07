### The Exact Standard Power Formula

Average AC power always uses **RMS** values, not peak values:

$$P_{\text{avg}} = V_{\text{rms}} I_{\text{rms}} \cos\phi$$

### Two Classic BITSAT Traps to Watch Out For

- **Trap 1 ($\sin$ vs. $\cos$):**
    
    Suppose $V = 100\sin(\omega t)$ and $I = 10\cos(\omega t)$.
    
    - **Wrong:** Saying $\phi = 0^\circ$ just because both have $(\omega t)$.
        
    - **Right:** Rewrite $I = 10\sin\left(\omega t + \frac{\pi}{2}\right)$. Now $\phi = \left\vert{}\frac{\pi}{2} - 0\right\vert{} = 90^\circ \implies \cos 90^\circ = 0$ (zero power dissipated!).
        
- **Trap 2 (Minus sign in front):**
    
    Suppose $V = 100\sin(\omega t)$ and $I = -10\sin(\omega t)$.
    
    - **Wrong:** Saying $\phi = 0^\circ$.
        
    - **Right:** Rewrite $I = 10\sin(\omega t + \pi)$. Now $\phi = \vert{}\pi - 0\vert{} = 180^\circ \implies \cos 180^\circ = -1$.

---


# AC : L-R, R-C- L-C circuit master table

Every series AC circuit obeys one rule: **Current ($I$) is the same everywhere**, so measure every voltage relative to $I$:

  

- **$V_R$** is **along** $I$ ($0^\circ$).
    
- **$V_L$** is **$90^\circ$ ahead** of $I$ (upward).
    
- **$V_C$** is **$90^\circ$ behind** $I$ (downward, directly opposite to $V_L$).
    

### Master Table: Series LR, RC, and LC Circuits

|**Circuit**|**Opposition (X)**|**Impedance (Z)**|**Net Voltage (V)**|**Phase Angle (ϕ)**|**Power Factor (cosϕ)**|**Average Power (Pavg​)**|
|---|---|---|---|---|---|---|
|**LR**|$X_L = \omega L$|$\sqrt{R^2 + X_L^2}$|$\sqrt{V_R^2 + V_L^2}$|$\tan\phi = \frac{X_L}{R} = \frac{V_L}{V_R}$ _(V leads I)_|$\frac{R}{Z} = \frac{V_R}{V}$|$I_{\text{rms}}^2 R$|
|**RC**|$X_C = \frac{1}{\omega C}$|$\sqrt{R^2 + X_C^2}$|$\sqrt{V_R^2 + V_C^2}$|$\tan\phi = \frac{X_C}{R} = \frac{V_C}{V_R}$ _(I leads V)_|$\frac{R}{Z} = \frac{V_R}{V}$|$I_{\text{rms}}^2 R$|
|**LC**|$X_L, X_C$|$\vert{}X_L - X_C\vert{}$|$\vert{}V_L - V_C\vert{}$|$90^\circ$ _(whichever is bigger leads)_|$0$ _(no resistor)_|$0$ _(wattless)_|

_(Note: If a question throws all three together in an **LCR** circuit, just put $\vert{}X_L - X_C\vert{}$ in place of $X$ and $\vert{}V_L - V_C\vert{}$ in place of $V_{L/C}$ in the exact same Pythagoras formula.)_

### How to Read What the Question Gives & Asks

1. **Question gives component values ($R, L, C, f$) and source $V$ $\rightarrow$ asks for Current ($I$) or Voltage across one part:**
    
    - First find $X_L = 2\pi f L$ or $X_C = \frac{1}{2\pi f C}$.
        
    - Plug into $Z$ from the table.
        
    - Get current: $I = \frac{V}{Z}$.
        
    - Multiply back to get individual voltages: $V_R = I R$, $V_L = I X_L$, $V_C = I X_C$.
        
2. **Question gives individual voltages ($V_R, V_L, V_C$) $\rightarrow$ asks for Net Source Voltage ($V$):**
    
    - **LR or RC:** Never add them directly. Always use Pythagoras ($\sqrt{V_R^2 + V_L^2}$ or $\sqrt{V_R^2 + V_C^2}$).
        
    - **LC:** Subtract them directly ($\vert{}V_L - V_C\vert{}$), because $V_L$ ($+90^\circ$) and $V_C$ ($-90^\circ$) are $180^\circ$ opposite to each other. _(At resonance $X_L = X_C$, so $V_L = V_C$ and net voltage across the LC pair is $0$.)_
        
3. **Question gives Power ($P$) or asks for Heat:**
    
    - Inductors and capacitors burn **zero** average power. Every watt of real power comes strictly from the resistor: $P = I_{\text{rms}}^2 R = V_{\text{rms}} I_{\text{rms}} \cos\phi$.

![[Pasted image 20261206124236.png]]
![[Pasted image 20261206124249.png]]


---

# Series & Parallel LCR circuit

![[Pasted image 20261206124846.png]]

You do **not** need to memorize words like _Admittance ($Y$)_, _Conductance ($G$)_, or _Susceptance ($S$)_. Every single parallel AC problem can be solved in three lines using **basic Ohm’s Law and Pythagoras**, the exact same way you solve series circuits.

### 1. First Principles: Swap "Current" and "Voltage"

Compare the two columns on your page—they are exact mirror images built on one trivial circuit rule:

- **Series LCR:** Components are in a single line, so **Current ($I$) is the same** everywhere. You measure all voltages relative to $I$ and add them with Pythagoras:
    
    $$V = \sqrt{V_R^2 + (V_L - V_C)^2}$$
    
- **Parallel LCR:** Every branch is connected directly across the same source, so **Voltage ($V$) is the same** across $R$, $L$, and $C$.
    

Because $V$ is the same across every branch, you find the current in each branch separately using plain Ohm's Law:

$$I_R = \frac{V}{R}, \qquad I_L = \frac{V}{X_L}, \qquad I_C = \frac{V}{X_C}$$

Now look at how each branch current lines up relative to the shared voltage $V$:

- **$I_R$** is **in phase** with $V$ ($0^\circ$).
    
- **$I_C$** **leads** $V$ by $90^\circ$ (remember: in a capacitor, current leads voltage).
    
- **$I_L$** **lags** $V$ by $90^\circ$ (in an inductor, voltage leads current, which means current lags voltage).
    

Since $I_C$ ($+90^\circ$) and $I_L$ ($-90^\circ$) are $180^\circ$ opposite to each other, they directly subtract, and the net current drawn from the battery is just Pythagoras:

$$I = \sqrt{I_R^2 + (I_L - I_C)^2}$$

And if a question ever asks for total impedance $Z$ of a parallel circuit, don't touch the $Y, G, S$ formulas—just divide voltage by total current:

$$Z = \frac{V}{I}$$

---

> AC voltmeters and ammeters **always** display **RMS** values, never peak values.


---


# Keep in mind in such questions
![[Pasted image 20261207214150.png]]

Total resistance = 8 + 2, yes, we can club them, Xl and Xc are different.


---

### the **Quality Factor ($Q$)** is the **voltage magnification factor** at resonance:

$$Q = \frac{\text{Voltage across } L \text{ (or } C\text{)}}{\text{Applied Source Voltage}} $$

### All Three Equivalent Standard Forms of $Q$

Depending on what variables a BITSAT question gives you, you can rewrite $\frac{\omega_0 L}{R}$ using $X_L = X_C$ ($\omega_0 L = \frac{1}{\omega_0 C}$) and $\omega_0 = \frac{1}{\sqrt{LC}}$:

1. **In terms of $L$:** $\quad Q = \frac{\omega_0 L}{R}$
    
2. **In terms of $C$:** $\quad Q = \frac{1}{\omega_0 C R}$
    
3. **In terms of $R, L, C$ only:** $\quad Q = \frac{1}{R}\sqrt{\frac{L}{C}}$

---

# I guess this is important as well, it is

### 1. Why Currents Become Perpendicular Vectors (First Principles)

In a parallel circuit, every branch gets the **exact same voltage wave**: $V(t) = V_0 \sin(\omega t)$. Because each component reacts differently to that changing voltage, their currents peak at different times:

- **Resistor current ($I_R$):** Peaks **with** voltage $\rightarrow \sin(\omega t)$ _(Horizontal axis, $0^\circ$)_
    
- **Capacitor current ($I_C$):** Peaks **$90^\circ$ before** voltage $\rightarrow \cos(\omega t)$ _(Upward, $+90^\circ$)_
    
- **Inductor current ($I_L$):** Peaks **$90^\circ$ after** voltage $\rightarrow -\cos(\omega t)$ _(Downward, $-90^\circ$)_
    

### 2. The 2-Step Recipe to Get Net Current ($I_{\text{net}}$)

1. **Collapse the vertical axis first ($I_C$ vs. $I_L$):**
    
    Because $\cos(\omega t)$ and $-\cos(\omega t)$ are $180^\circ$ opposite at every single millisecond, one pushes current in while the other pulls current out. They cancel directly by plain subtraction:
    
    $$I_{\text{vertical}} = \vert{}I_C - I_L\vert{}$$
    
2. **Use Pythagoras with the horizontal axis ($I_R$):**
    
    You are now left with just two waves: $I_R \sin(\omega t)$ and $I_{\text{vertical}} \cos(\omega t)$. Because $\sin$ and $\cos$ are $90^\circ$ apart, their combined peak amplitude is simply the hypotenuse of a right triangle:
    
    $$I_{\text{net}} = \sqrt{I_R^2 + (I_C - I_L)^2}$$
    

_(Note: This works identically whether you plug in **peak** values $I_0$ or **RMS** values $I_{\text{rms}}$—just don't mix the two.)_


---

# Very imporant stuff


In any question, like this : ![[Pasted image 20261207215708.png]]

### Step 1: Write the Total Instantaneous Current

At any instant $t$, the total current in the wire is the algebraic sum of both currents:

$$I(t) = 5 + 10 \sin \omega t$$

_(Because this is a shifted wave rather than a pure sine wave, we apply the first-principles **Square $\rightarrow$ Mean $\rightarrow$ Root** method.)_

### Step 2: Square the Current ($I^2$)

Heat generated in a resistor depends on $I^2$, so expand $(a + b)^2$:

$$I^2(t) = (5 + 10 \sin \omega t)^2 = 25 + 100 \sin \omega t + 100 \sin^2 \omega t$$

### Step 3: Take the Mean (Average) Over One Full Cycle

Evaluate the time-average of each term separately over one complete period $T$:

- **Constant term ($25$):** The average of a constant is just itself $\rightarrow 25$.
    
- **Linear sine term ($100 \sin \omega t$):** Positive and negative half-cycles cancel completely $\rightarrow 0$.
    
- **Squared sine term ($100 \sin^2 \omega t$):** Over a full cycle, $\langle \sin^2 \omega t \rangle = \frac{1}{2}$, so $100 \times \frac{1}{2} = 50$.
    

Add the averaged terms together:

$$\langle I^2 \rangle = 25 + 0 + 50 = 75\text{ A}^2$$

### Step 4: Take the Square Root

Take the root of the mean-square value to return to Amperes:

$$I_{\text{rms}} = \sqrt{75} = \sqrt{25 \times 3} = 5\sqrt{3}\text{ A}$$

### Permanent Mental Note

Whenever independent currents of **different frequencies** (such as DC at $f = 0$ and AC at $f > 0$, or two AC waves of different $\omega$) share a wire, their cross-term ($2 I_1 I_2$) always averages to **zero** over a full cycle. Heating powers simply add up:

$$I_{\text{rms}} = \sqrt{I_{\text{dc}}^2 + I_{\text{ac, rms}}^2} = \sqrt{5^2 + \left(\frac{10}{\sqrt{2}}\right)^2} = \sqrt{25 + 50} = 5\sqrt{3}\text{ A}$$


---

