# Agent Pack de reporting mensuel

*English summary at the bottom.*

L'agent part du FEC du mois clos et du budget d'une PME et prépare le reporting du mois pour la direction : un classeur Excel, une présentation PowerPoint et une note. Le commentaire de gestion est un projet rédigé à partir des chiffres, à relire avant diffusion.

> **Banc d'essai.** L'exemple porte sur une société fictive, « Société X », à fin octobre 2026. Il ne contient aucune donnée confidentielle. Le code de l'agent n'est pas publié.

## Entrée et sortie

| | |
|---|---|
| **Entrée** | Le FEC de l'exercice en cours jusqu'au mois clos (article A47 A-1 du LPF), le budget mensuel par poste (CSV) et, si disponible, l'effectif mensuel (CSV) |
| **Sortie** | Un classeur Excel de 7 onglets : Mode d'emploi, Tableau de bord, Compte de résultat, Trésorerie, Commentaires, Mensuel, Contrôles. S'y ajoutent une présentation PowerPoint de 7 diapositives et une note `.md` du même nom |

## Ce que fait l'agent

1. Il reconstitue le réel mensuel par poste du budget à partir des écritures. Les comptes d'exploitation sans poste sont isolés en « charges hors budget ».
2. Il calcule :
   - le compte de résultat du mois, du cumul et de l'atterrissage de l'année face au budget ;
   - la décomposition de l'écart d'EBITDA cumulé en effet volume, effet prix ou taux et charges hors budget ;
   - la trésorerie, les créances clients, le DSO et les dettes fournisseurs à chaque fin de mois ;
   - les factures clients ouvertes et leur ancienneté.
3. Il rédige un projet de commentaire : faits marquants, principaux écarts, points d'attention, prochaines étapes. Chaque chiffre cité est rapproché des formules du classeur.
4. Il écrit le classeur (formules partout où c'est utile, cellules de saisie en crème), la présentation (graphiques natifs PowerPoint) et la note.

Principes :
- Un écart ou une créance ancienne est un **point à justifier**, jamais une faute certaine.
- Le texte relu dans l'onglet Commentaires se reprend dans la présentation en relançant l'agent sur le classeur relu.
- Les chiffres viennent des seules écritures et du budget : l'agent n'ajoute aucune écriture d'inventaire.

![Tableau de bord](<../captures/32 - Agent Reporting mensuel - Tableau de bord.png>)

![Compte de résultat](<../captures/33 - Agent Reporting mensuel - Compte de résultat.png>)

![PowerPoint indicateurs](<../captures/34 - Agent Reporting mensuel - PowerPoint indicateurs.png>)

![PowerPoint CA et EBITDA](<../captures/35 - Agent Reporting mensuel - PowerPoint CA et EBITDA.png>)

## L'exemple

- Les données sont dans [`../exemple-2026`](../exemple-2026) : FEC du 01/01 au 31/10/2026, budget 2026 et effectif.
- Défauts plantés : une charge non budgétée (séminaire de juin, 4,8 k€), deux factures d'un client impayées depuis plus de 90 jours et une créance de 2025 toujours ouverte. L'agent les remonte dans ses points d'attention.
- Une vérification rapproche le reporting du modèle de budget du portfolio, du FEC et de la présentation : 11 rapprochements sur 11 sont OK ([résultat](sortie/rapprochement_budget.txt)).
- Les sorties de l'exemple sont dans [`sortie/`](sortie), dont la [note](<sortie/Reporting mensuel - Société X 2026-10.md>).

## Confidentialité des données

Le traitement se fait en local uniquement. Les écritures d'une entreprise ne passent dans un outil d'IA qu'avec son accord écrit, et tout est relu avant envoi. Aucun FEC réel ni reporting réel n'est publié.

## Limites

- Le réel suit les préfixes de comptes du budget : un plan de comptes très personnalisé demande d'ajuster la colonne Comptes du budget.
- Un seul exercice : pas de comparaison avec N-1 ; pas de provision ni de charge à payer au-delà de celles du FEC.
- L'atterrissage suit une méthode simple (tendance de CA constatée, coûts variables au taux budgété) ; l'hypothèse de persistance est modifiable dans le classeur.

---

## English summary

**Monthly reporting pack agent.** From a French company's FEC (the legally required export of all accounting entries), its monthly budget by line item and optional headcount, it builds the management reporting of the month: key indicators, income statement for the month, year-to-date and full-year landing versus budget, an EBITDA bridge (volume, price or rate, unbudgeted costs), month-end cash, receivables (DSO, items over 90 days) and payables, plus a draft management commentary. Outputs: a 7-tab Excel workbook, a 7-slide PowerPoint deck with native charts, and a summary note.

**Test bench:** the example is a fictitious company at end of October 2026 with planted issues. A verification step reconciles the pack with the budget model of the portfolio, with the FEC and with the deck (11/11 OK). There is no confidential data.
