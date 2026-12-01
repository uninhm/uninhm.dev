---
date: 2026-12-01
# description: ""
# image: ""
lastmod: 2026-12-01
showTableOfContents: false
# tags: ["",]
title: "Lemme des tubes"
type: "post"
lang: fr
---

**Théorème.** Soit \(E\) un espace topologique et \(F\) un espace compact[^1]. Soient \(x_0 \in E\) et \(O\) un ouvert de \(E \times F\) contenant \(\{x_0\} \times F\). Alors, il existe un ouvert \(W\) de \(E\) contenant \(x_0\) tel que \(W \times F \subseteq O\).

**Exercice.**[^2] Soit \(E\) un espace topologique et \(F\) un espace compact. On fixe \(x_0 \in E\) et \(O\) un ouvert de \(E \times F\) contenant \(\{x_0\} \times F\). L'objectif de cet exercice est de montrer que \(O\) contient alors une partie du type \(W \times F\) où \(W\) est un ouvert de \(E\) contenant \(x_0\).

1. Expliquer pourquoi la fonction \(f : F \to E \times F, y \mapsto (x_0, y)\) est continue.
2. En déduire que \(\{x_0\} \times F\) est compact (sans utiliser la stabilité de la compacité par produit).
3. Montrer qu'il existe une famille finie \((U_j \times V_j)_{j \in J}\) où chaque \(U_j\) est un ouvert de \(E\), et \(V_j\) un ouvert de \(F\), telle que
   \[
   \{x_0\} \times F \subseteq \bigcup_{j \in J} U_j \times V_j \subseteq O.
   \]
   Indice : on rappelle qu'un ouvert d'un produit est une union de produits d'ouverts.
4. Vérifier que la sous-famille finie \((U_j \times V_j)_{j \in J_0}\) où \(J_0 := \{j \in J : x_0 \in U_j\}\) recouvre aussi \(\{x_0\} \times F\).
5. Vérifier que \(W := \bigcap_{j \in J_0} U_j\) est un ouvert contenant \(x_0\) et que \((V_j)_{j \in J_0}\) recouvre \(F\). Conclure.

**Solution.**

1. Il suffit que les composantes soient continues. Or, la première est constante et la deuxième est l'identité donc continue.

2. Comme \(f\) est continue, l'image directe d'un compact est un compact ; donc \(f(F) = \{x_0\} \times F\) est un compact.

3. Par définition de la topologie produit il existe une famille \((U_i \times V_i)_{i \in I}\) (de produits d'ouverts de \(E\) et \(F\) respectivement) telle que
   \[
   O = \bigcup_{i \in I} U_i \times V_i
   \]
   Par hypothèse, \(\{x_0\} \times F \subseteq O = \bigcup_{i \in I} U_i \times V_i\).
   Or, ceci est un recouvrement ouvert de \(\{x_0\} \times F\), qui est compact, donc il existe \(J \subseteq I\) fini tel que
   {{< eq id="eq-1" >}}
   \[
   \{x_0\} \times F \subseteq \bigcup_{j \in J} U_j \times V_j \subseteq O
   \tag{1}
   \]
   {{< /eq >}}

4. Montrons que \(\{x_0\} \times F \subseteq \bigcup_{j \in J_0} U_j \times V_j\).
   Soit \(y \in F\).
   D'après [\((1)\)](#eq-1), il existe \(j \in J\) tel que \((x_0, y) \in U_j \times V_j\)
   Or, ceci implique que \(x_0 \in U_j\) donc \(j \in J_0\). QED.

5. \(W\) est une intersection finie d'ouverts donc un ouvert. De plus, \(\forall j \in J_0, x_0 \in U_j\) donc \(x_0 \in W\).

   Montrons que \((V_j)_{j \in J_0}\) recouvre \(F\).
   Soit \(y \in F\). On sait que \(\exists j \in J_0\), \((x_0, y) \in U_j \times V_j\) donc \(y \in V_j\). QED.

   Or,
   \[
   \begin{align*}
   W \times F &= W \times \bigcup_{j \in J_0} V_j \\
   &= \left(\bigcap_{j \in J_0} U_j\right) \times \left(\bigcup_{j' \in J_0} V_{j'}\right) \\
   &= \bigcup_{j' \in J_0} \bigcap_{j \in J_0} U_j \times V_{j'}
   \end{align*}
   \]

   Montrons d'abord \(\forall j' \in J_0, \bigcap_{j \in J_0} U_j \times V_{j'} \subseteq O\).

   Soit \(j' \in J_0\).

   Soit \((x,y) \in \bigcap_j U_j \times V_{j'}\). On a
   \[
   (\forall j \in J_0,\; x \in U_j) \land y \in V_{j'}
   \]
   en particulier \(x \in U_{j'}\)
   donc \((x,y) \in U_{j'} \times V_{j'} \subseteq O\).

   Ceci pour tout \(j' \in J_0\) donc 
   \[
   \bigcup_{j' \in J_0} \bigcap_{j \in J_0} U_j \times V_{j'} \subseteq O
   \]

   Finalement, on a bien
   \[
   W \times F \subseteq O
   \tag*{$\square$}
   \]

[^1]: On prend comme convention que *compact* n'est pas nécessairement *séparé*.
[^2]: J'ai pris cet énoncé tel quel d'un contrôle de topologie fait par mon professeur Cyril Levy. Je le remercie de m'avoir laissé l'utiliser ici.