---
date: 2026-11-29T14:58:15+01:00
# description: ""
# image: ""
lastmod: 2026-11-29
showTableOfContents: false
# tags: ["",]
title: "Deriveé et convergence uniforme"
type: "post"
draft: true
---

**Théorème.** Soit \(I\) un intervalle borné d'intérieur non vide. Soit \((f_n)_{n \in \mathbb{N}}\) une suite de fonctions telle que :

{{< roman-list >}}
1. \(\forall n \in \mathbb{N},\; f_n \in \mathscr{C}^1(I, \mathbb{R})\)
2. \(f_n' \xrightarrow[n \to \infty]{CU} g: I \to \mathbb{R}\)
3. \(\exists x_0 \in I,\; f_n(x_0) \xrightarrow[n \to \infty]{} f(x_0)\)
{{< /roman-list >}}

Alors \(f_n\) converge uniformément vers une fonction \(f: I \to \mathbb{R}\) et \(f' = g\).

**Notation.** On note pour tout \(a, b \in \mathbb{R}\)
\[
[a\ b] = \{(1-\lambda)a + \lambda b\ \;|\; \lambda \in [0, 1]\}
\]

**Démonstration.** Puisque la convergence uniforme préserve la continuité, \(g\) est continue et donc intégrable. Posons
\[
\begin{align*}
f: I &\to \mathbb{R} \\
   x &\mapsto \int_{x_0}^{x} g(t)dt + f(x_0)
\end{align*}
\]

D'après le théorème fondamental de l'analyse, \(f\) est dérivable et on a
\[ f' = g \]

Montrons que
\[
f_n \xrightarrow[n \to \infty]{CU} f
\]
i.e.
\[
\norm{f_n - f}_\infty \xrightarrow[n \to \infty]{} 0
\]

Posons \(h_n := f_n - f\).

Soit \(\varepsilon > 0\). Montrons que
\[
\exists N \in \mathbb{N},\;
\forall n \ge N,\;
\norm{h_n}_\infty \le \varepsilon
\]

Posons
\[d := \sup_{x \in I} \abs{x_0 - x}\]

Puisque \(I\) est supposé borné et d'intérieur non vide, \[0 < d < \infty\]

Par définition des hypothèses ii. et iii.
{{< eq id="def-n1-n2" >}}
\[
\begin{align*}
&\exists N_1 \in \mathbb{N},\;
\forall n \ge N_1,\;
\norm{f'_n - g}_\infty < \frac{\varepsilon}{2d}
\tag{1} \\[0.5em]
&\exists N_2 \in \mathbb{N},\;
\forall n \ge N_2,\;
\abs{f_n(x_0) - f(x_0)} < \frac{\varepsilon}{2}
\tag{2}
\end{align*}
\]
{{< /eq >}}

Posons
\[
N = \max(N_1, N_2)
\]

Soit \(n \ge N\). Soit \(x \in I\).

On a
\[
\begin{align*}
h_n(x) &= \int_{x_0}^{x} h_n'(t)dt + h_n(x_0) \\
&= \int_{x_0}^{x} h_n'(t)dt + f_n(x_0) - f(x_0)
\end{align*}
\]

donc
{{< eq id="it-integrale" >}}
\[
\abs{h_n(x)}
\le_{IT}
\abs{\int_{x_0}^{x} h_n'(t)dt} + \abs{f_n(x_0) - f(x_0)}
\tag{3}
\]
{{< /eq >}}

Pour le premier terme, en utilisant l'inégalité triangulaire des intégrales, on obtient
\[
\begin{align*}
\abs{\int_{x_0}^{x} h_n'(t)dt}
&\le \int_{[x_0\ x]} \abs{h_n'(t)}dt \\
&= \int_{[x_0\ x]} \abs{f_n'(t) - g(t)} dt \\
&\le \int_{[x_0\ x]} \frac{\varepsilon}{2d} dt
\tag*{[par $(1)$]} \\
&= \abs{x_0 - x} \frac{\varepsilon}{2d}
\end{align*}
\]

Or, par définition de \(d\), on a
\[
\abs{x_0 - x} \le d
\]

donc
\[
\abs{x_0 - x} \frac{\varepsilon}{2d}
\le \frac{\varepsilon}{2}
\]

Ainsi, on a que le premier terme est inférieur à \(\frac{\varepsilon}{2}\).

Pour le deuxième terme, d'après [\((2)\)](#def-n1-n2),
\[
\abs{f_n(x_0) - f(x_0)} < \frac{\varepsilon}{2}
\]

Finalement, [\((3)\)](#it-integrale) devient
\[
\abs{h_n(x)} \lt \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon
\]

Ceci pour tout \(x \in I\) donc
\[
\norm{h_n}_\infty \le \varepsilon
\tag*{$\square$}
\]