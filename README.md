# TP_OPTIMISATION_SC : Optimisation Numérique Sans Contraintes

Ce dépôt contient les implémentations et analyses des principaux algorithmes d'optimisation numérique sans contraintes, en lien avec le **Chapitre 2 : Conditions d'Optimalité et Algorithmes de Descente** du cours **INF4127**.

## Objectif du Travail Pratique (TP)

L'objectif de ce TP est d'étudier le comportement et la performance de différentes méthodes de descente (ordre 1 et ordre 2) sur des fonctions tests classiques :

1.  Comparer l'efficacité et la robustesse des méthodes basées sur le **Gradient (Ordre 1)** et sur la **Hessienne (Ordre 2)**.
2.  Analyser l'impact du choix du **pas** (fixe vs. optimal) sur la vitesse de convergence.
3.  Observer la sensibilité des algorithmes sur des problèmes à **mauvais conditionnement** (Rosenbrock).

***

## Méthodes Implémentées

Les algorithmes s'appuient sur l'itération fondamentale de descente : $x_{k+1} = x_k + s_k d_k$.

| Méthode | Ordre | Direction $d_k$ | Pas $s_k$ | Convergence Typique |
| :--- | :--- | :--- | :--- | :--- |
| **Descente de Gradient (Pas Fixe)** | 1 | $d_k = -\nabla f(x_k)$ | Constante $\alpha$ | Linéaire (Lente) |
| **Descente de Gradient (Pas Optimal)** | 1 | $d_k = -\nabla f(x_k)$ | Recherche linéaire exacte ($\arg\min$) | Linéaire (Sujet au Zigzag) |
| **Méthode de Newton Locale** | 2 | $H[f](x_k) d_k = -\nabla f(x_k)$ | $s_k = 1$ (par défaut) | Quadratique (Très rapide) |

***

## Contenu des Notebooks

### 1. `rossenbrock.ipynb` (Analyse du Mauvais Conditionnement)

Ce notebook se concentre sur la **Fonction de Rosenbrock** :
$$f(x, y) = (1-x)^2 + 100(y - x^2)^2$$

* **Minimum Global** : $x^* = (1, 1)$, où $f(x^*)=0$.
* **Analyse** : La fonction de Rosenbrock est célèbre pour son **mauvais conditionnement** (vallée étroite). L'analyse démontre la faible performance des méthodes de Gradient dans ces conditions, notamment un comportement en **zigzag** et une convergence très lente.

### 2. `Quadratique_Function.ipynb` (Analyse du Point-Selle et Vitesse de Convergence)

Ce notebook se concentre sur la **Fonction Quadratique** (avec point-selle) :
$$f(x, y) = x^2 - y^2$$

* **Point Critique** : $x^* = (0, 0)$. La Hessienne étant **indéfinie**, ce point est un **point-selle** (ni minimum, ni maximum).
* **Analyse** :
    * Le comportement de la Descente de Gradient est exploré autour du point-selle.
    * La **Méthode de Newton Locale** est appliquée pour illustrer sa propriété de convergence vers le point critique en **une seule itération** sur les fonctions strictement quadratiques.

***

## Configuration et Exécution

### Prérequis

Assurez-vous d'avoir les librairies Python suivantes installées :

```bash
pip install numpy matplotlib scipy jupyter