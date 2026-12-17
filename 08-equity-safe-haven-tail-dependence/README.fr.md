# Les actions et les valeurs refuges chutent-elles ensemble ?

[English](README.md) | **Français**

On attend des obligations d'État et de l'or qu'ils protègent l'investisseur quand les actions chutent. Ce projet vérifie si cette protection tient là où elle compte le plus : dans les extrêmes et pendant les crises. Il passe des distributions aux corrélations, puis aux copules et à la dépendance de queue, et enfin aux régimes de crise.

## Cadrage

**Question principale :** quand le marché des actions chute fortement, les obligations d'État et l'or chutent-ils aussi ?

| | Question | Hypothèse | Résultat |
|---|---|---|---|
| **QS1** | Les rendements suivent-ils une loi normale ? | Non : les pertes extrêmes sont plus fréquentes que sous la loi normale | **Confirmée** |
| **QS2** | Pearson, Spearman et Kendall donnent-ils le même résultat ? | Non : Pearson est plus sensible aux extrêmes | **Partiellement** (SPY-TLT seulement) |
| **QS3** | Quel modèle de dépendance est le meilleur ? | La copule de Student, car elle autorise les extrêmes communs | **Confirmée** |
| **QS4** | Le lien actions / valeurs refuges change-t-il en crise ? | Oui | **Confirmée**, selon le type de crise |

## Données

| Ticker | Actif |
|---|---|
| SPY | Actions américaines (S&P 500) |
| TLT | Obligations du Trésor américain à plus de 20 ans |
| GLD | Or |

- **Source :** Yahoo Finance via l'API `yfinance` (données téléchargées à l'exécution, non redistribuées)
- **Période :** janvier 2007 à décembre 2026, 5 019 observations quotidiennes par actif
- **Traitement :** prix ajustés, rendements logarithmiques quotidiens

## Méthode

1. **Distributions :** asymétrie, excès d'aplatissement, tests de Shapiro-Wilk et de Jarque-Bera, QQ plots ; ajustement par maximum de vraisemblance des lois normale, de Student, skew-normale et skew-t, comparées par l'AIC.
2. **Corrélations :** Pearson, Spearman et Kendall, avec deux contrôles de robustesse (Pearson sans les jours les plus extrêmes, et équivalent de Pearson tiré du tau de Kendall par la relation de Greiner).
3. **Copules :** pseudo-observations (rangs), ajustement par maximum de vraisemblance des copules gaussienne, de Student, de Clayton et de Gumbel (pivotées pour les paires liées négativement), comparées par l'AIC. Les densités des copules sont écrites explicitement avec `scipy`.
4. **Risque de queue :** coefficient de dépendance de queue λ, probabilités de chute commune et de protection données par la copule de Student ajustée aux seuils de 5 % et 1 % (fonction de répartition par intégration numérique), comparées aux fréquences observées.
5. **Régimes de crise :** crise financière de 2007-2009, krach du Covid en 2020, hausse des taux de 2022 (du plus haut au plus bas du S&P 500), face aux périodes calmes.

## Résultats clés

**Les rendements sont loin d'être normaux.** L'excès d'aplatissement va de 3,2 (TLT) à 13,8 (SPY). La skew-t l'emporte pour les trois actifs, et l'essentiel du gain vient des queues épaisses plutôt que de l'asymétrie.

![QQ plots](assets/1_qq_plots.png)

**La corrélation masque le risque de queue.** L'or n'est pas corrélé aux actions en moyenne (0,08), mais il chute avec SPY lors de 12 % à 14 % des pires jours de SPY. La copule de Student bat la copule gaussienne de plus de 220 points d'AIC pour les deux paires.

![Pseudo-observations](assets/2_pseudo_observations.png)

![Comparaison des copules](assets/3_comparaison_copules.png)

| Copule de Student ajustée | Seuil 5 % : modèle / observé | Seuil 1 % : modèle / observé | λ |
|---|---|---|---|
| Chute commune SPY-GLD | 16,5 % / 13,9 % | 13,2 % / 12 % | 0,116 |
| Chute commune SPY-TLT | 7,1 % / 4,8 % | 5,4 % / 8 % | 0,045 |
| Protection par TLT (TLT dans ses meilleurs jours) | 24,2 % / 29,5 % | 20,3 % / 26 % | 0,183 |

**La protection dépend du type de crise.**

| Rendement cumulé | SPY | TLT | GLD | Spearman SPY-TLT |
|---|---|---|---|---|
| Crise financière 2007-2009 | −54,8 % | +24,9 % | +24,9 % | −0,44 |
| Covid 2020 | −33,4 % | +14,2 % | −3,1 % | −0,44 |
| Hausse des taux 2022 | −24,1 % | **−31,2 %** | −8,8 % | +0,02 |
| Périodes calmes | | | | −0,25 |

![Corrélations par période](assets/4_correlations_par_periode.png)

## Conclusion

En général, les valeurs refuges ne chutent pas avec les actions, mais la protection n'est pas garantie. Les obligations du Trésor à long terme protègent lors des crises de panique (2008, 2020) et échouent lors d'une crise d'inflation : en 2022, TLT a perdu davantage que le S&P 500. L'or n'est pas corrélé aux actions en moyenne, mais ses grands mouvements coïncident encore avec les krachs (λ ≈ 0,12). Une copule gaussienne, qui fixe la dépendance de queue à zéro, ne voit pas ce risque.

## Limites

- Peu de jours de crise (576, dont 24 pour le Covid) : les estimations en crise sont moins précises.
- Copules estimées sur des périodes fixes, sans dépendance variable dans le temps.
- Grappes de volatilité non filtrées (pas d'étape GARCH).
- TLT détient des obligations à plus de 20 ans, les plus sensibles aux taux : les effets seraient moins marqués à 10 ans.

## Structure

```
08-equity-safe-haven-tail-dependence/
├── analyse_dependance.ipynb    # analyse complète
├── assets/                     # figures
├── README.md
└── README.fr.md
```

## Reproduire

```bash
pip install yfinance pandas numpy scipy matplotlib jupyter
jupyter notebook analyse_dependance.ipynb
```

Nécessite `scipy` 1.11 ou plus récent (skew-t de Jones et Faddy). Exécuter toutes les cellules dans l'ordre ; les données sont téléchargées au début.

## Outils

Python · pandas · NumPy · SciPy (statistiques, optimisation, intégration numérique) · Matplotlib · yfinance

---

**Didier Matton** | Ingénieur financier | Data Scientist Full Stack | Python, Django, VBA, BI & LLMs | Finance quantitative
