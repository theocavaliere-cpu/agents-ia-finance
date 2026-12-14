# Agent Qualité des données CRM

*English summary at the bottom.*

L'agent mesure la qualité des données d'opportunités d'un groupe à plusieurs filiales, chacune avec sa propre instance Salesforce. Les exports sont ramenés à un référentiel commun, puis l'agent produit un score sur 100 par filiale, un plan d'action et un extrait pour chaque filiale.

> **Banc d'essai.** L'exemple porte sur un groupe fictif, « Groupe X », avec quatre filiales (FR, US, DE, ES). Les commerciaux et les comptes sont inventés, et il n'y a aucune donnée confidentielle. Le code de l'agent n'est pas publié.

## Entrée et sortie

| | |
|---|---|
| **Entrée** | L'export Salesforce des opportunités de chaque filiale (« Détails seulement »). En option, l'export précédent et l'historique. S'y ajoute la table de correspondance validée : étapes, en-têtes, devises, propriétaires et formats de date de chaque filiale |
| **Sortie** | Un classeur Excel de 9 onglets : Mode d'emploi, Tableau de bord, Plan d'action, Indicateurs, Anomalies, Base consolidée, Pont du pipeline, Correspondances, Contrôles. S'y ajoutent un extrait par filiale (son plan d'action et ses anomalies seulement) et une note de synthèse |

## Ce que fait l'agent

1. **Table de correspondance** : l'agent prépare la table de chaque filiale (étapes, en-têtes, devises, propriétaires, formats de date) et liste les points à trancher. Aucune correspondance n'est devinée : la table est validée avant l'analyse.
2. **Référentiel commun** : toutes les opportunités sont ramenées au même référentiel, montants convertis en euros.
3. **Indicateurs** : 12 indicateurs sur cinq dimensions, complétude, fraîcheur, cohérence, exactitude et dynamique. Un indicateur qui ne peut pas être mesuré (fichier optionnel absent, par exemple) est marqué « n.m. » et sorti du score.
4. **Score sur 100** par filiale et pour le groupe, et pont du pipeline ouvert d'un export à l'autre.
5. **Plan d'action** : jusqu'à 5 actions par filiale pour les indicateurs au-dessus du seuil, avec le référent et l'échéance, puis l'extrait de chaque filiale.

Les actions portent sur les données, jamais sur les personnes. Chaque filiale ne reçoit que son propre extrait.

![Qualité des données CRM : tableau de bord](<../captures/43 - Agent Qualité CRM - Tableau de bord.png>)

![Qualité des données CRM : plan d'action par filiale](<../captures/44 - Agent Qualité CRM - Plan d'action.png>)

## Contrôles automatiques

- Lignes lues = lignes de la base, par filiale.
- Chaque anomalie est rattachée à une opportunité de la base, et les anomalies listées égalent les compteurs de l'agent.
- Montant en euros = montant local × taux.
- Score affiché = score recalculé, et pont du pipeline bouclé.
- Chaque action est liée à un indicateur au-dessus du seuil.
- Aucune étape, devise ni propriétaire sans correspondance.
- Exports et table inchangés pendant l'analyse.

## Le banc d'essai

Quatre filiales fictives aux exports différents (en-têtes, formats de date, devises) : 134 points sur 134, notés par un vérificateur indépendant, dont 20 pièges et 3 cas où l'analyse doit s'arrêter.

## Confidentialité des données

Les données CRM sont traitées en local. Elles ne passent dans un outil d'IA qu'avec l'accord écrit de l'entreprise. Les noms des commerciaux sont des données personnelles : le classeur complet reste en local, et chaque filiale ne reçoit que son extrait, après relecture.

## Limites

- Opportunités seulement : comptes, contacts et leads viendront dans une version suivante.
- Les doublons sont cherchés à l'intérieur de chaque filiale, pas d'une filiale à l'autre.
- Excel est nécessaire pour le recalcul des formules.

---

## English summary

**CRM data quality agent.** It measures the quality of opportunity data across a group whose subsidiaries each run their own Salesforce instance. A validated mapping table (stages, headers, currencies, owners, date formats) brings every export to a common model, with amounts converted to euros; nothing is guessed. The agent then computes 12 indicators over five dimensions (completeness, freshness, consistency, accuracy, dynamics), a score out of 100 per subsidiary and for the group, a pipeline bridge, and up to 5 actions per subsidiary above the threshold, with owner and due date. The output is a 9-tab Excel workbook, an extract per subsidiary and a summary note.

**Test bench:** four fictitious subsidiaries with different exports: 134/134 points, scored by an independent checker, including 20 traps and 3 cases where the analysis must stop. There is no confidential data, and the agent's code is not published.
