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

