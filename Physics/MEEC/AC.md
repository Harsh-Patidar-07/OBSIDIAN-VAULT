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

