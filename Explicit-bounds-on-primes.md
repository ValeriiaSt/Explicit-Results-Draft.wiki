## 1.  Bounds on primes, in special ranges

The bounds for prime-counting functions are closely related with the zero-free regions for the Riemann zeta function $\zeta(\sigma + i t)$, which are typically of the form $\sigma > 1 - \eta(T)$ for $0 < \eta(T) \leq \frac{1}{2}$ a non-increasing function. This connection may be found in [\[Ingham, 1932\]](https://github.com/ValeriiaSt/Explicit-Results-Draft/wiki/TME%E2%80%90EMT-The-bibliography#colora40000mboxingham-a-e-1932), and works the following way in particular cases listed below:
* A zero free region of the form $\eta(T) = C/\log t$ (due to de la Vallée Poussin), where $C > 0$ is a constant, implies $|\psi(x)-x| \leq x \cdot \exp \left( - C \sqrt{\log x} \right)$ for a (potentially different) constant $C$.
* A zero free region of the form $\eta(T) = C / (\log t)^{2/3} (\log \log t)^{1/3}$ (due to Korobov and Vinogradov), where $C > 0$ is a constant, implies $|\psi(x)-x| \leq x \cdot \exp \left( - C \dfrac{(\log x)^{3/5}}{(\log \log x)^{1/5}} \right)$.
* The Riemann Hypothesis (RH) implies $|\psi(x)-x| \leq C \sqrt{x} \log^2 x$.

The best published results of the first type are in [\[Fiori \& Kadiri \& Swidinsky, 2023\]](https://github.com/ValeriiaSt/Explicit-Results-Draft/wiki/TME%E2%80%90EMT-The-bibliography#colora40000mboxfiori-a--kadiri-h--swidinsky-j-2023), and of the second in [\[Johnston \& Yang, 2023\]](https://github.com/ValeriiaSt/Explicit-Results-Draft/wiki/TME%E2%80%90EMT-The-bibliography#colora40000mboxjohnston-dr--yang-a-2023).

**Theorem ([\[Schoenfeld, 1976\]](https://github.com/ValeriiaSt/Explicit-Results-Draft/wiki/TME%E2%80%90EMT-The-bibliography#colora40000mboxschoenfeld-l-1976)).** 
Under RH, the following bounds hold:
```math
\begin{align}
&|\psi(x)-x| \leq \dfrac{\sqrt{x}}{8\pi} \log^2 x \quad \text{when } x \geq 59, \nonumber\\
&|\theta(x)-x| \leq \dfrac{\sqrt{x}}{8\pi} \log^2 x \quad \text{when } x \geq 599, \nonumber\\
&|\pi(x)-\mathrm{Li}(x)| \leq \dfrac{\sqrt{x}}{8\pi} \log x \quad \text{when } x > 2657,
\end{align}
```
where $\mathrm{Li}(x) = \int_{2}^x \frac{dt}{\log t}$.

 In [\[Büthe, 2016\]](https://github.com/ValeriiaSt/Explicit-Results-Draft/wiki/TME%E2%80%90EMT-The-bibliography#colora40000mboxbüthe-jan-2016), the author provides the same bounds in the range for $x$ dependent on the height of `partial' RH.

**Theorem (2016).** 
Let $H > 0$ be such that the Riemann Hypothesis holds up to the height $H$. Then, under the condition $4.92 \sqrt{x/\log(x)} \leq H$, all estimates from the theorem above hold.

If we use the value $H = 3 \cdot 10^{12}$ obtained in [\[Platt \& Trudgian, 2021\]](https://github.com/ValeriiaSt/Explicit-Results-Draft/wiki/TME%E2%80%90EMT-The-bibliography#colora40000mboxrosser-platt-trudgian-rh-2021), the assumption from the theorem becomes valid for all $x \leq 2 \cdot 10^{25}$. In addition, in [\[Büthe, 2018\]](https://github.com/ValeriiaSt/Explicit-Results-Draft/wiki/TME%E2%80%90EMT-The-bibliography#colora40000mboxb%C3%BCthe-jan-2018), the author obtained the better asymptotic bounds.

**Theorem (2018).** 
We have:
```math
\begin{align}
&|\psi(x)-x| \leq 0.94 \sqrt{x} \quad \text{when } 11 < x \leq 10^{19}, \\
&0 < \mathrm{Li}(x) - \pi(x) \leq \dfrac{\sqrt{x}}{\log x} \left( 1.95 + \dfrac{3.9}{\log x} + \dfrac{1.95}{\log^2 x} \right) \quad \text{when } 2 \leq x \leq 10^{19}.
\end{align}
```

<!--- 

The paper [\[Rosser \& Schoenfeld, 1962\]](https://github.com/ValeriiaSt/Explicit-Results-Draft/wiki/TME%E2%80%90EMT-The-bibliography#colora40000mboxrosser-jb--schoenfeld-l-1962) contains several bounds on prime-counting functions for $x$ up to $10^{8}$.

``` ${\it Theorem (2016)}$: $\sum\limits_{j = 1}^{\infty}$  ```

<div class="theorem">
$
\textbf{Theorem 1.} \quad \text{If } a > b \text{ and } b > c, \text{ then } a > c.
$
</div> ---!>

