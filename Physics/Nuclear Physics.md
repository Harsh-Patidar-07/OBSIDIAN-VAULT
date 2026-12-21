# Radioactivity and more..... Saga

## Part 1: Radioactivity

### 1. What is happening physically?

A nucleus is held together by the **strong nuclear force** (attractive, very short-range) fighting against **electrostatic repulsion** between protons (repulsive, long-range). When a nucleus has too many protons, too many neutrons, or too much excess energy, it becomes unstable and spontaneously spits out particles or radiation to reach a more stable (lower-energy) state.

There are three main types of decay, and **every** nuclear reaction must obey two simple bookkeeping rules:

- **Total charge (****$Z$****, bottom number) is conserved.**
    
- **Total nucleon count (****$A$****, top number) is conserved.**
    

|**Decay**|**What is emitted**|**Change in $A$**|**Change in $Z$**|**Equation**|
|---|---|---|---|---|
|**Alpha (****$\alpha$****)**|Helium nucleus ($^4_2\text{He}$)|$-4$|$-2$|$^A_Z X \to {}^{A-4}_{Z-2} Y + {}^4_2\text{He}$|
|**Beta-minus (****$\beta^-$****)**|Electron ($e^-$) + antineutrino ($\bar{\nu}$)|$0$|$+1$|$n \to p + e^- + \bar{\nu}$|
|**Beta-plus (****$\beta^+$****)**|Positron ($e^+$) + neutrino ($\nu$)|$0$|$-1$|$p \to n + e^+ + \nu$|
|**Gamma (****$\gamma$****)**|High-energy photon|$0$|$0$|$^A_Z X^* \to {}^A_Z X + \gamma$|

- **Intuition:** In $\beta^-$ decay, a neutron turns into a proton (so $A$ stays the same, $Z$ goes up by $1$). Gamma decay happens when a nucleus already has the right $Z$ and $A$, just extra energy—like an excited atom dropping to a lower orbit.
    

### 2. Deriving the Decay Law from First Principles

Radioactive decay is purely random: every unstable nucleus has the **exact same probability** of decaying in the next second, regardless of how old it is.

Let $\lambda$ (**decay constant**, in $\text{s}^{-1}$) be that probability per unit time per nucleus. If you currently have $N$ unstable nuclei, the number of decays per second is proportional to $N$:

$$\frac{dN}{dt} = -\lambda N$$

_(The minus sign is there because_ _$N$_ _is shrinking with time.)_

Separate variables and integrate from $t = 0$ (when you start with $N_0$ nuclei) to time $t$:

$$\int_{N_0}^{N} \frac{dN}{N} = -\lambda \int_0^t dt \implies \ln\left(\frac{N}{N_0}\right) = -\lambda t$$

$$N(t) = N_0 e^{-\lambda t}$$

### 3. The Three Standard Quantities Derived from It

- **Activity (****$R$** **or** **$A$****):** The decay rate (decays per second, measured in Becquerel, $1\text{ Bq} = 1\text{ decay/s}$, or Curie, $1\text{ Ci} = 3.7 \times 10^{10}\text{ Bq}$):
    
    $$A = \left\vert{}\frac{dN}{dt}\right\vert{} = \lambda N = A_0 e^{-\lambda t}$$
    
    Notice that activity drops off **identically** to $N(t)$.
    
- **Half-Life (****$T_{1/2}$****):** The time it takes for half the sample to decay ($N = N_0/2$):
    
    $$\frac{N_0}{2} = N_0 e^{-\lambda T_{1/2}} \implies e^{\lambda T_{1/2}} = 2 \implies T_{1/2} = \frac{\ln 2}{\lambda} \approx \frac{0.693}{\lambda}$$
    
- **Mean Life (****$\tau$****):** The average lifetime of a single nucleus in the sample:
    
    $$\tau = \frac{1}{\lambda} = \frac{T_{1/2}}{\ln 2} \approx 1.44\,T_{1/2}$$
    
    _(Intuition:_ _$\tau$_ _is slightly longer than_ _$T_{1/2}$_ _because a few lucky nuclei survive for a very long time, pulling the average up.)_


---

## Part 2: Fission and Fusion

### 1. Why can BOTH splitting and joining release energy?

It comes down to the **Binding Energy per Nucleon (****$BE/A$****)**—essentially, how tightly each nucleon is locked inside the nucleus:

- Light nuclei (like Hydrogen, Deuterium) are loosely bound ($BE/A$ is low).
    
- Medium nuclei (around Iron, $^{56}\text{Fe}$) are the **most tightly bound** ($BE/A \approx 8.8\text{ MeV}$).
    
- Heavy nuclei (like Uranium, $^{235}\text{U}$) are slightly less tightly bound ($BE/A \approx 7.6\text{ MeV}$) because proton–proton repulsion starts fighting the strong force across the large nucleus.
    

Whenever a reaction moves products **toward** medium-sized nuclei (higher $BE/A$), the products are more tightly bound and **release energy**:

- **Fission:** Splitting a **heavy** nucleus ($^{235}\text{U}$) into two medium nuclei $\rightarrow$ higher $BE/A$ $\rightarrow$ releases energy ($\approx 200\text{ MeV}$ per fission).
    
- **Fusion:** Combining **light** nuclei (e.g., $^2\text{H} + {}^3\text{H} \to {}^4\text{He} + n$) into a heavier, more tightly bound nucleus $\rightarrow$ higher $BE/A$ $\rightarrow$ releases energy ($\approx 17.6\text{ MeV}$ per reaction).
    

### 2. The Universal $Q$-Value Formula

The **$Q$****-value** is the net energy released (if $Q > 0$, exothermic) or absorbed (if $Q < 0$, endothermic) in any nuclear reaction. There are two equivalent standard formulas—use whichever matches the data given in the problem:

1. **If masses are given:**
    
    $$Q = \big(M_{\text{reactants}} - M_{\text{products}}\big) \times 931.5\text{ MeV}$$
    
    _(Positive_ _$Q$_ _means mass disappeared and turned into kinetic energy of the products.)_
    
2. **If Binding Energies (****$BE$****) are given:**
    
    $$Q = BE_{\text{products}} - BE_{\text{reactants}}$$
    
    _(Products are more tightly bound_ _$\rightarrow$_ _bigger_ _$BE$_ _$\rightarrow$_ _energy released. Watch the order: it's_ **_Products minus Reactants_** _for_ _$BE$__, and_ **_Reactants minus Products_** _for mass.)_
    

## Part 3: How to Solve Exam Questions (Step-by-Step)

### Type 1: "How much is left after time $t$?"

Always count the **number of half-lives** first: $n = \dfrac{t}{T_{1/2}}$. Then use:

$$\frac{N}{N_0} = \frac{A}{A_0} = \left(\frac{1}{2}\right)^n$$

- **Watch out for wording:** Read carefully whether the question asks for the fraction **remaining** ($\frac{N}{N_0}$) or the fraction **decayed** ($1 - \frac{N}{N_0}$).
    
- **Example:** A sample has $T_{1/2} = 10\text{ min}$. What fraction decays in $30\text{ min}$?
    
    - $n = 30/10 = 3$ half-lives.
        
    - Remaining: $(1/2)^3 = 1/8$.
        
    - Decayed: $1 - 1/8 = 7/8$.
        
    

### Type 2: Counting $\alpha$ and $\beta^-$ decays in a chain

1. **Find** **$\alpha$** **particles first** using the mass number $A$ (since $\beta$ doesn't change $A$):
    
    $$n_\alpha = \frac{A_{\text{initial}} - A_{\text{final}}}{4}$$
    
2. **Find** **$\beta^-$** **particles second** using the atomic number $Z$: Each $\alpha$ drops $Z$ by $2$, and each $\beta^-$ raises $Z$ by $1$:
    
    $$Z_{\text{final}} = Z_{\text{initial}} - 2n_\alpha + n_\beta \implies n_\beta = Z_{\text{final}} - Z_{\text{initial}} + 2n_\alpha$$
    

### Type 3: Parallel decay (one nucleus can decay by two paths)

If a nucleus can decay via path 1 (constant $\lambda_1$, half-life $T_1$) **or** path 2 (constant $\lambda_2$, half-life $T_2$), the probabilities simply add:

$$\lambda_{\text{eff}} = \lambda_1 + \lambda_2$$

Since $\lambda = \frac{\ln 2}{T_{1/2}}$, plug that in to get the effective half-life:

$$\frac{1}{T_{\text{eff}}} = \frac{1}{T_1} + \frac{1}{T_2}$$

### Type 4: Kinetic Energy split between products (Momentum Conservation)

When a stationary parent nucleus decays into two pieces (say, an $\alpha$ particle and a daughter nucleus), **linear momentum is conserved**, so both fly off with equal and opposite momentum ($p_1 = p_2 = p$).

Using standard kinetic energy $K = \dfrac{p^2}{2m}$:

$$K \propto \frac{1}{m}$$

The **lighter** particle always carries away almost all of the kinetic energy:

$$K_\alpha = \left(\frac{M_{\text{daughter}}}{M_{\text{daughter}} + M_\alpha}\right) Q = \left(\frac{A - 4}{A}\right) Q$$

_(Intuition: it's just like recoil of a gun—the bullet is tiny compared to the gun, so the bullet gets almost all the kinetic energy.)_

### Type 5: Power output of a nuclear reactor / fusion reaction

1. Find energy released per fission/fusion in **Joules**: $E_1 = Q(\text{in MeV}) \times 1.6 \times 10^{-13}\text{ J}$.
    
2. Number of reactions per second: $n = \dfrac{\text{Power (in Watts)}}{E_1}$.
    
3. Mass of fuel consumed per second: $\text{rate} = n \times (\text{mass of one atom in kg})$.
    

Drop any Nuclear Physics question you want to practice and we'll walk through it the same way.


---

All three—**becquerel**, **curie**, and **rutherford**—are just different units for measuring the exact same thing: **activity**, meaning **how many atoms explode (decay) per second**.

Just like distance can be measured in meters, miles, or kilometers, radioactivity has three different units named after three scientists:

- **1 Becquerel (Bq):** The modern standard (SI) unit. It is literally as simple as it gets:
    
    $$1\text{ Bq} = 1\text{ decay per second}$$
    
    If you hear 10 clicks per second on a Geiger counter (assuming it catches every decay), that's $10\text{ Bq}$.
    
- **1 Curie (Ci):** The old historical unit, defined before people just used "decays per second." Scientists took **1 gram of radium-226** and measured how fast it decayed—it came out to about **$3.7 \times 10^{10}$** **decays per second**. They named that huge number $1\text{ curie}$.
    
    $$1\text{ Ci} = 3.7 \times 10^{10}\text{ decays per second (Bq)}$$
    
    So **1 microcurie (****$\mu\text{Ci}$****)** is just one-millionth ($10^{-6}$) of that: $3.7 \times 10^4$ decays per second ($37,000\text{ Bq}$).
    
- **1 Rutherford (Rd):** Another older unit proposed to replace the messy $3.7 \times 10^{10}$ number with a clean round million.
    
    $$1\text{ Rd} = 10^6\text{ decays per second (Bq)}$$
    
    It never really caught on outside of textbooks and exam questions, which is why you mostly see it in MCQs like this one.


---

