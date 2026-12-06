# Biot-savart for finite length

![[Pasted image 20261129223153.png]]

## Biot–Savart Law: Finite Straight Wire

### 1. Standard Formula (Signed Angles)

For a finite straight wire carrying current $I$, with perpendicular distance $d$ from point $P$:

$$
\boxed{
B=\frac{\mu_0 I}{4\pi d}
\left(\sin\theta_{\text{upper}}-\sin\theta_{\text{lower}}\right)
}
$$

- Angles are measured **from the perpendicular** drawn from $P$ to the wire.
- Upward angles are taken as positive.
- Downward angles are taken as negative.
- The formula already contains the subtraction sign.


## Example
### 2. Applying to the Given Configuration

![[Pasted image 20261129223255.png]]

Let:

$$
\theta_1=\alpha,\qquad \theta_2=\beta
$$

In the given figure, both endpoints lie **below the perpendicular**.

Therefore, from the standard signed-angle perspective:

$$
\theta_{\text{upper}}=-\beta
$$

$$
\theta_{\text{lower}}=-\alpha
$$

### 3. Substitution

$$
B=\frac{\mu_0 I}{4\pi d}
\left[\sin(-\beta)-\sin(-\alpha)\right]
$$

Using:

$$
\sin(-x)=-\sin x
$$

$$
B=\frac{\mu_0 I}{4\pi d}
\left[-\sin\beta+\sin\alpha\right]
$$

Hence:

$$
\boxed{
B=\frac{\mu_0 I}{4\pi d}
\left(\sin\alpha-\sin\beta\right)
}
$$

Since $\alpha=\theta_1$ and $\beta=\theta_2$:

$$
\boxed{
B=\frac{\mu_0 I}{4\pi d}
\left(\sin\theta_1-\sin\theta_2\right)
}
$$

### Key Approach

1. Draw the perpendicular from $P$ to the wire.
2. Identify the endpoint angles relative to this perpendicular.
3. Assign signs: upward $+$, downward $-$.
4. Substitute into the standard formula.
5. Simplify using $\sin(-x)=-\sin x$.

**Do not memorise a separate formula for every configuration. Use signed angles.**


---

## Important

A moving charge with velocity ( v ) acts as a tiny current element moving.

A moving point charge acts like a tiny current element ($I\,d\vec{l} \leftrightarrow q\vec{v}$). Just like a current element, it produces no magnetic field directly ahead or behind its line of motion ($\theta = 0^\circ$ or $180^\circ$), and maximum magnetic field perpendicular to its velocity ($\theta = 90^\circ$).

**Standard Formula:**

Biot-Savart Law for a moving point charge:

$$B = \frac{\mu_0}{4\pi} \frac{qv\sin\theta}{r^2}$$
basically : 

I = q * v


---

## Always remeber

**Electron** electric field ke opposite jata he, aur Magnetic force bhi uspe opposite lagti hai , cause F = q * V * B * sin theta


---

# Charge important path concept

Look at the angle between $\vec{u}$ and $\vec{B}$:

- If $\vec{u}$ is parallel to $\vec{B}$ ($\theta = 0^\circ$ or $180^\circ$), the path is a **straight line**.
    
- If $\vec{u}$ is perpendicular to $\vec{B}$ ($\theta = 90^\circ$), the path is a **circle**.
    
- If $\vec{u}$ has _both_ a non-zero component parallel to $\vec{B}$ ($u_\parallel \neq 0$) and a non-zero component perpendicular to $\vec{B}$ ($u_\perp \neq 0$), the particle moves forward along $\vec{B}$ while circling around it—tracing a **helix**.
    

**Standard Formula:**

$$\vec{u} = \vec{u}_\parallel + \vec{u}_\perp$$


---

# Important about field due to unknown length wire

> Field near ends = 1/2 of field near center


---

![[Pasted image 20261206124051.png]]