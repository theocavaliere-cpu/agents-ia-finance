# Agent Atterrissage (rolling forecast)

*English summary at the bottom.*

L'agent recale le prévisionnel sur le réel depuis le début de l'année et estime la fin d'exercice. Il part du FEC de l'exercice en cours et du budget mensuel, et produit un classeur Excel et une note à relire. Les mois clos reprennent le réel du FEC ; les mois restants suivent le budget, corrigé de la tendance constatée.

> **Banc d'essai.** L'exemple fourni est celui d'une société fictive, « Société X » : FEC de janvier à octobre 2026 et budget 2026. Il ne contient aucune donnée de client. Le code de l'agent n'est pas publié.

## Entrée et sortie

| | |
|---|---|
| **Entrée** | Le FEC de l'exercice en cours, à la dernière clôture mensuelle (format de l'article A47 A-1 du LPF), et le budget mensuel par poste (CSV : poste, comportement, comptes, 12 mois). En option, le business plan du [modèle de portfolio](../modelisation-financiere) |
| **Sortie** | Un classeur Excel de 7 onglets : Mode d'emploi, Synthèse, Prévision mensuelle, Réel, Budget, Export BP, Contrôles. S'y ajoute une note `.md` du même nom, projet à relire avant l'échange avec le client |

## Ce que fait l'agent

1. Il lit le réel mensuel par poste dans le FEC, selon les comptes de chaque poste du budget. Les comptes d'exploitation absents du budget sont isolés en lignes « Hors budget ».
2. Il prévoit les mois restants selon la méthode du modèle de budget du portfolio :
   - le CA suit le budget, corrigé d'une part (la persistance, 50 % par défaut) de l'écart cumulé constaté ;
   - les coûts variables restent au taux budgété, appliqué à l'activité prévue ;
   - les coûts fixes et les salaires restent au budget.
3. Il calcule l'atterrissage en trois scénarios. Le central prolonge l'écart constaté ; le bas et le haut appliquent −/+ 5 % au CA des mois restants, et les coûts variables suivent. Tout est comparé au budget.
4. Il donne l'atterrissage annuel aux lignes du business plan (CA, achats, sous-traitance, charges externes, impôts et taxes, personnel, EBITDA). Avec `--bp`, il le compare au BP de l'année.

Principes :
- Tout est en formules : la persistance, l'amplitude et le scénario actif se changent dans le classeur (cellules crème, liste déroulante).
- Un écart au budget est un **point à justifier** avec le client, jamais une conclusion : la note le dit.
- Chaque chiffre de la note est recalculé par les formules du classeur. Un contrôle vérifie qu'ils concordent.

![Synthèse](<../captures/28 - Agent Atterrissage - Synthèse.png>)

![Prévision mensuelle](<../captures/29 - Agent Atterrissage - Prévision mensuelle.png>)

## L'exemple

- Les données viennent de `../exemple-2026` (FEC et `budget_2026.csv`). Le réel reproduit celui du modèle « Budget et reporting mensuel » du portfolio. Une seule exception, volontaire : un séminaire de juin de 4,8 k€, hors budget (compte 6257).
- Atterrissage central à fin octobre : CA de 5 464 k€ (−102 k€ par rapport au budget) et EBITDA de 548 k€ (−40 k€). La fourchette d'EBITDA va de 522 k€ à 574 k€.
- Une vérification rapproche l'atterrissage de l'onglet Prévision du modèle de budget et du FEC : 12 rapprochements sur 12 sont OK ([résultat](sortie/rapprochement_budget.txt)). La différence du séminaire y est traitée explicitement.
- Les sorties de l'exemple sont dans [`sortie/`](sortie), dont la [note](<sortie/Atterrissage - Société X 2026-10.md>).

## Données du client

Le traitement se fait en local uniquement. Les écritures d'un client ne passent dans un outil d'IA qu'avec son accord écrit, et tout est relu avant envoi. Ni FEC réel ni classeur de client n'est publié.

## Limites

- La persistance est la même pour tous les mois restants. Ni carnet de commandes ni pipeline ne sont pris en compte.
- Les coûts variables restent au taux budgété : un taux constaté différent n'est pas prolongé. Son effet est chiffré dans la Synthèse.
- Les charges hors budget ne sont pas prévues sur les mois restants.
- Le budget doit décrire le comportement de chaque poste (produit, variable, fixe, effectif) et ses comptes.

---

## English summary

**Landing (rolling forecast) agent.** It takes the current year's FEC (the French legal export of accounting entries) up to the last monthly close, plus the monthly budget. Closed months are restated from actuals. Remaining months follow the budget, corrected for the year-to-date revenue variance; variable costs stay at budgeted rates. It gives the year-end landing in three scenarios (low, base, high) against budget, and maps it to the business-plan lines to update the plan. The output is a formula-driven 7-tab Excel workbook plus a draft note for review.

**Test bench:** fictitious company data (FEC January–October 2026 and 2026 budget). A verification step reconciles the landing with the forecast tab of the budget model (12/12 OK). There is no client data.
