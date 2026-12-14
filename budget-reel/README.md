# Agent Budget vs réel

*English summary at the bottom.*

L'agent compare chaque mois le réel comptable d'une PME à son budget. Il part du FEC (fichier des écritures comptables) et du budget mensuel par poste, et produit un classeur Excel et un commentaire de gestion à relire.

> **Banc d'essai.** L'exemple fourni est celui d'une société fictive, « Société X », à fin octobre 2026. Il ne contient aucune donnée confidentielle. Le code de l'agent n'est pas publié.

## Entrée et sortie

| | |
|---|---|
| **Entrée** | Le FEC de l'exercice en cours jusqu'au dernier mois clos ; le budget mensuel par poste (CSV : poste, comportement, comptes, 12 mois) ; l'effectif mensuel (CSV, facultatif) |
| **Sortie** | Un classeur Excel de 7 onglets : Mode d'emploi, Synthèse, Analyse des écarts, Écarts mensuels, Réel, Budget, Contrôles. S'y ajoute une note `.md` du même nom : le commentaire de gestion, projet à relire avant envoi |

## Ce que fait l'agent

1. Il reconstitue le réel mensuel de chaque poste du budget à partir du FEC. Les comptes d'exploitation qui n'ont pas de poste sont isolés en « charges hors budget ».
2. Il calcule les écarts du mois et du cumul, avec les sous-totaux : chiffre d'affaires, marge brute, charges externes, charges de personnel, EBITDA.
3. Il décompose chaque écart en effet volume (activité ou effectif), effet prix ou taux, et nouvelles charges, puis analyse l'écart de marge brute en effet volume et effet taux.
4. Il classe les écarts significatifs (seuil réglable), rédige une explication pour chacun et écrit le commentaire de gestion : faits marquants, mois, cumul, principaux écarts, charges hors budget, points d'attention, questions à poser.

Principes :
- Tout le classeur est en formules : le mois de clôture se choisit dans une liste, le seuil se modifie dans la Synthèse.
- Un écart est un **point à justifier**, jamais une conclusion. Le FEC ne donne ni quantités ni prix unitaires : un écart de ventes reste un écart d'activité.
- Chaque chiffre cité dans le commentaire est vérifié contre la formule du classeur (onglet Contrôles).

![Synthèse](<../captures/26 - Agent Budget vs réel - Synthèse.png>)

![Analyse des écarts](<../captures/27 - Agent Budget vs réel - Analyse des écarts.png>)

## L'exemple

- Le FEC et le budget de `../exemple-2026/` reproduisent le modèle « Budget et reporting mensuel » du portfolio. Une exception est voulue : un séminaire de juin de 4,8 k€, au compte 6257, n'a pas de poste au budget.
- À fin octobre, l'EBITDA cumulé atteint 326,1 k€ pour 363,5 k€ budgétés (−37,4 k€). Les ventes de marchandises sont en retard de 134,5 k€, en partie compensées par les prestations (+45,3 k€) et par l'effet volume sur les achats (+76,7 k€).
- Une vérification rapproche le classeur du modèle de budget : 10 rapprochements sur 10 sont OK ([résultat](sortie/rapprochement_budget.txt)).
- Les sorties de l'exemple sont dans [`sortie/`](sortie), dont la [note](<sortie/Budget vs réel - Société X 2026-10.md>).

## Confidentialité des données

Le traitement se fait en local uniquement. Les écritures d'une entreprise ne passent dans un outil d'IA qu'avec son accord écrit, et tout est relu avant envoi. Aucun FEC réel ni classeur réel n'est publié.

## Limites

- Le périmètre s'arrête à l'EBITDA.
- Le réel est celui des écritures passées : sans écritures d'inventaire mensuelles, un écart peut n'être qu'un décalage. La note pose la question.
- Les sous-totaux suivent la rubrique du plan comptable général du premier compte de chaque poste.
- Les explications et la note sont rédigées pour le mois de l'analyse. Pour un autre mois, il faut relancer l'agent sur ce mois.

---

## English summary

**Budget vs actual agent.** It starts from a French company's FEC (the legally required export of all accounting entries) and a monthly budget by line item. It rebuilds actuals by budget line, isolates unbudgeted accounts, and computes month and year-to-date variances down to EBITDA. Each variance is split into volume, price or rate, and new-cost effects, and the gross margin variance into volume and rate effects. The output is a 7-tab Excel workbook, driven by formulas, with an EBITDA bridge, plus a draft management commentary to be reviewed.

**Test bench:** the example is a fictitious company at the end of October 2026, with one planted unbudgeted cost. A verification step reconciles the workbook with the budget model of the portfolio (10/10 OK). There is no confidential data.
