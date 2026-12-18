# Laplace Transform Cheatsheet

Unilateral Laplace transform reference (all time-domain functions implicitly assume $t \ge 0$, i.e. multiplied by $u(t)$).

---

## 1. Properties and Rules

| Time Domain $f(t)$                                         | $s$-Domain $F(s) = \mathcal{L}\{f(t)\}$               | Rule / Note                 |
| :--------------------------------------------------------- | :---------------------------------------------------- | :-------------------------- |
| $f(t)$                                                     | $F(s) = \int_{0^-}^{\infty} f(t) e^{-st}\,dt$         | Definition                  |
| $a f(t) + b g(t)$                                          | $a F(s) + b G(s)$                                     | Linearity                   |
| $e^{at} f(t)$                                              | $F(s - a)$                                            | $s$-shift (Frequency shift) |
| $f'(t)$                                                    | $s F(s) - f(0^-)$                                     | 1st Derivative              |
| $f''(t)$                                                   | $s^2 F(s) - s f(0^-) - f'(0^-)$                       | 2nd Derivative              |
| $f^{(n)}(t)$                                               | $s^n F(s) - s^{n-1} f(0^-) - \cdots - f^{(n-1)}(0^-)$ | $n$-th Derivative           |
| $t f(t)$                                                   | $-F'(s)$                                              | Multiplication by $t$       |
| $t^n f(t)$                                                 | $(-1)^n F^{(n)}(s)$                                   | Multiplication by $t^n$     |
| $u(t - a) f(t - a)$                                        | $e^{-as} F(s)$                                        | $t$-shift ($a \ge 0$)       |
| $u(t - a) f(t)$                                            | $e^{-as} \mathcal{L}\{f(t + a)\}$                     | $t$-translation ($a \ge 0$) |
| $(f * g)(t) = \int_{0^-}^{t^+} f(t - \tau) g(\tau)\,d\tau$ | $F(s) G(s)$                                           | Convolution                 |
| $\int_{0^-}^{t^+} f(\tau)\,d\tau$                          | $\frac{F(s)}{s}$                                      | Integration                 |
| $\frac{f(t)}{t}$                                           | $\int_{s}^{\infty} F(\sigma)\,d\sigma$                | Division by $t$             |

### Initial & Final Value Theorems
- **Initial Value Theorem:** $f(0^+) = \lim_{s \to \infty} s F(s)$ *(provided $f(t)$ has no impulses at $t = 0$)*
- **Final Value Theorem:** $\lim_{t \to \infty} f(t) = \lim_{s \to 0} s F(s)$ *(valid only if all poles of $s F(s)$ lie strictly in the open left half-plane, $\operatorname{Re}(s) < 0$)*

---

## 2. Function Table

| Function $f(t)$ | Transform $F(s)$ | Region of Convergence (ROC) |
| :--- | :--- | :--- |
| $1$ *(or $u(t)$)* | $\frac{1}{s}$ | $\operatorname{Re}(s) > 0$ |
| $e^{at}$ | $\frac{1}{s - a}$ | $\operatorname{Re}(s) > \operatorname{Re}(a)$ |
| $t$ | $\frac{1}{s^2}$ | $\operatorname{Re}(s) > 0$ |
| $t^n$ | $\frac{n!}{s^{n+1}}$ | $\operatorname{Re}(s) > 0$ |
| $\cos(\omega t)$ | $\frac{s}{s^2 + \omega^2}$ | $\operatorname{Re}(s) > 0$ |
| $\sin(\omega t)$ | $\frac{\omega}{s^2 + \omega^2}$ | $\operatorname{Re}(s) > 0$ |
| $e^{at}\cos(\omega t)$ | $\frac{s - a}{(s - a)^2 + \omega^2}$ | $\operatorname{Re}(s) > \operatorname{Re}(a)$ |
| $e^{at}\sin(\omega t)$ | $\frac{\omega}{(s - a)^2 + \omega^2}$ | $\operatorname{Re}(s) > \operatorname{Re}(a)$ |
| $\delta(t)$ | $1$ | $\text{all } s$ |
| $\delta(t - a)$ | $e^{-as}$ | $\text{all } s$ ($a \ge 0$) |
| $\cosh(kt) = \frac{e^{kt} + e^{-kt}}{2}$ | $\frac{s}{s^2 - k^2}$ | $\operatorname{Re}(s) > \lvert k \rvert$ |
| $\sinh(kt) = \frac{e^{kt} - e^{-kt}}{2}$ | $\frac{k}{s^2 - k^2}$ | $\operatorname{Re}(s) > \lvert k \rvert$ |
| $\frac{1}{2\omega^3}\bigl(\sin(\omega t) - \omega t \cos(\omega t)\bigr)$ | $\frac{1}{(s^2 + \omega^2)^2}$ | $\operatorname{Re}(s) > 0$ |
| $\frac{t}{2\omega}\sin(\omega t)$ | $\frac{s}{(s^2 + \omega^2)^2}$ | $\operatorname{Re}(s) > 0$ |
| $\frac{1}{2\omega}\bigl(\sin(\omega t) + \omega t \cos(\omega t)\bigr)$ | $\frac{s^2}{(s^2 + \omega^2)^2}$ | $\operatorname{Re}(s) > 0$ |
| $u(t - a)$ | $\frac{e^{-as}}{s}$ | $\operatorname{Re}(s) > 0$ ($a \ge 0$) |
| $t^n e^{at}$ | $\frac{n!}{(s - a)^{n+1}}$ | $\operatorname{Re}(s) > \operatorname{Re}(a)$ |
