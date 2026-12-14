# Agent Revue du pipeline

*English summary at the bottom.*

L'agent prépare la revue hebdomadaire du pipeline commercial à partir de deux exports Salesforce des opportunités, pris à une semaine d'écart. Il produit un classeur Excel et une note pour la réunion.

> **Banc d'essai.** L'exemple porte sur une société fictive, « Société X ». Les commerciaux et les comptes sont inventés, et il n'y a aucune donnée confidentielle. Le code de l'agent n'est pas publié.

## Entrée et sortie

| | |
|---|---|
| **Entrée** | L'export du jour et celui de la semaine précédente. Il s'agit d'un rapport Salesforce des opportunités, « Détails seulement », au format CSV (en-têtes anglais ou français, séparateur `;` ou `,`). S'y ajoutent les objectifs annuels par commercial (`objectifs.csv`) |
| **Colonnes obligatoires** | ID, nom, propriétaire, étape, montant, date de clôture. Les autres colonnes (probabilité, catégorie de prévision, dernière activité, prochaine étape, origine, type, segment) enrichissent la revue |
| **Sortie** | Un classeur de 7 onglets : Mode d'emploi, Synthèse, Alertes, Évolution, Qualité des données, Opportunités, Contrôles. S'y ajoute une note `.md` du même nom avec les points pour la réunion |

## Ce que fait l'agent

- **Prévision par commercial** : gagné, commit, best case, puis atterrissage (gagné + commit) comparé à l'objectif.
- **Alertes de saisie** sur les opportunités ouvertes : date de clôture dépassée, aucune activité depuis plus de 30 jours (seuil modifiable), prochaine étape vide, probabilité différente de celle de l'étape, montant non saisi, étape inconnue (absente de la table des probabilités).
- **Bridge du pipeline** sur la semaine : affaires nouvelles, gagnées, perdues, avancées, reculées et repoussées, montants revus.
- **Note de réunion** : les points clés, puis les opportunités à mettre à jour par commercial, avec l'action attendue.

L'onglet Alertes est fait pour être transmis aux commerciaux. Il ne montre à chacun que ses propres opportunités et l'action attendue, sans jugement sur les personnes.

![Revue du pipeline : synthèse](<../captures/24 - Agent Revue du pipeline - Synthèse.png>)

![Revue du pipeline : alertes](<../captures/25 - Agent Revue du pipeline - Alertes.png>)

## L'exemple

- Les deux exports fictifs, du 23/11 et du 30/11/2026, sont dans [`exemple/`](exemple). Ils reprennent les 120 opportunités du tableau de bord RevOps de l'[agent de modélisation](../modelisation-financiere).
- Des défauts y sont plantés : 5 clôtures dépassées, 6 affaires sans activité récente (dont 4 au-delà du seuil), 4 prochaines étapes vides, 3 probabilités modifiées à la main et 2 montants effacés.
- La semaine compte aussi des mouvements : 4 affaires nouvelles, 2 gagnées, 1 perdue, 4 avancées, 2 reculées, 4 repoussées sur 2027 et 3 montants revus.
- La revue est rapprochée du tableau de bord RevOps et des défauts plantés : 18 rapprochements sur 18 sont OK ([résultat](sortie/rapprochement_revops.txt)).
- Les sorties sont dans [`sortie/`](sortie), dont la [note de réunion](<sortie/Revue pipeline - Société X 2026-11-30.md>).

## Confidentialité des données

Les données CRM sont traitées en local. Elles ne passent dans un outil d'IA qu'avec l'accord écrit de l'entreprise, et tout est relu avant envoi.

## Limites

- L'agent lit une ligne par opportunité : il ne gère ni les produits (lignes d'opportunité) ni la répartition d'une affaire entre plusieurs commerciaux.
- La dernière activité est celle de l'export (champ Last Activity). Un échange non saisi dans Salesforce n'est donc pas vu.
- Le bridge suppose que les deux exports viennent du même rapport, avec les mêmes filtres.

---

## English summary

**Pipeline review agent.** It takes two Salesforce opportunity exports taken one week apart, plus annual targets per sales rep. It then builds:
- a forecast per rep (won, commit, best case, landing vs. target);
- data-entry alerts (overdue close dates, no recent activity, empty next step, probability changed by hand, missing amount, unknown stage);
- a week-over-week pipeline bridge;
- a meeting note.

The output is an Excel workbook and a note.

**Test bench:** the exports are fictitious and contain planted defects. The review reconciles with the RevOps dashboard of the modeling agent and with the planted defects (18/18 OK). There is no confidential data, and the agent's code is not published.
