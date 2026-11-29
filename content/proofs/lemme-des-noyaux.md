---
date: 2026-11-28T12:01:46+01:00
# description: ""
# image: ""
lastmod: 2026-11-28
showTableOfContents: false
# tags: ["",]
title: Lemme des noyaux
type: "post"
lang: fr
---

**Théorème.** Soit \(\mathbb{K}\) un corps. Soient \(P, Q \in \mathbb{K}[X]\) deux polynômes premiers entre eux et soit \(u \in \mathcal{L}(E)\) un endomorphisme d'un \(\mathbb{K}\)-espace vectoriel \(E\). Alors on a :

\[
ker PQ(u) = ker P(u) \oplus ker Q(u)
\]

**Démonstration.** Il suffit de montrer :
1. [\(ker PQ(u) \subseteq ker P(u) + ker Q(u)\)](#1)
2. [\(ker PQ(u) \supseteq ker P(u) + ker Q(u)\)](#2)
3. [\(ker P(u) \cap ker Q(u) = \{0_E\}\)](#3)

---

## 1. \(ker PQ(u) \subseteq ker P(u) + ker Q(u)\)

Soit \(x \in ker PQ(u)\). D'après le théorème de Bézout,

\[
\exists U, V \in \mathbb{K}[X],\; PU + QV = 1
\]

En évaluant ces polynômes en \(u\), on a
\[
PU(u) + QV(u) = id_E
\]

En évaluant ces endomorphismes en \(x\), on retrouve
{{< eq id="eq-x-decomposition" >}}
\[
PU(u)(x) + QV(u)(x) = x
\tag{1}
\]
{{< /eq >}}

Posons
\[
x_Q := PU(u)(x) \\
x_P := QV(u)(x)
\]

On a bien
\[
\begin{align*}
Q(u)(x_Q) &= Q(u)(PU(u)(x)) \\
          &= (Q(u) \circ PU(u))(x) \\
          &= QPU(u)(x) \\
          &= UPQ(u)(x) \\
          &= U(u)(PQ(u)(x)) \\
          &= U(u)(0_E) \\
          &= 0_E
\end{align*}
\]

Et similairement \(P(u)(x_P) = 0_E\). D'où
\[
x = x_P + x_Q \in ker P(u) + ker Q(u)
\tag*{$\square$}
\]

---

## 2. \(ker PQ(u) \supseteq ker P(u) + ker Q(u)\)

Soit \(x = x_P + x_Q \in ker P(u) + ker Q(u)\) avec \(x_P \in ker P(u)\) et \(x_Q \in ker Q(u)\).

On a
\[
\begin{align*}
PQ(u)(x) &= PQ(u)(x_P + x_Q) \\
         &= PQ(u)(x_P) + PQ(u)(x_Q)
\end{align*}
\]

Or,
\[
\begin{align*}
PQ(u)(x_P) &= Q(u)(P(u)(x_P)) \\
           &= Q(u)(0_E) \\
           &= 0_E
\end{align*}
\]

Et similairement \(PQ(u)(x_Q) = 0_E\). D'où
\[
x \in ker PQ(u)
\tag*{$\square$}
\]

---

## 3. \(ker P(u) \cap ker Q(u) = \{0_E\}\)

Soit \(x \in ker P(u) \cap ker Q(u)\). D'après l'[équation 1](#eq-x-decomposition) (étant donné que l'on n'utilise aucune hypothèse sur \(x\)) :
\[
x = PU(u)(x) + QV(u)(x)
\]
Ainsi,
\[
\begin{align*}
x &= U(u)(P(u)(x)) + V(u)(Q(u)(x)) \\
  &= 0_E + 0_E \\
  &= 0_E
\tag*{$\square$}
\end{align*}
\]
