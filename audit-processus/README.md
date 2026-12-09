# Agent Audit des processus financiers

*English summary at the bottom.*

L'agent audite la fonction comptable et financière d'une PME à partir de son seul FEC (fichier des écritures comptables). Il mesure la vitesse de clôture mensuelle, les délais de comptabilisation et de validation, la part des écritures manuelles et des écritures récurrentes, le lettrage des comptes de tiers, et reprend les anomalies de l'agent Diagnostic FEC. Il produit un classeur Excel et une note : diagnostic et plan d'automatisation classé par priorité, projet à relire.

> **Banc d'essai.** L'exemple fourni est celui d'une société fictive, « Société X », de janvier à octobre 2026. Il ne contient aucune donnée de client. Le code de l'agent n'est pas publié.

## Entrée et sortie

| | |
|---|---|
| **Entrée** | Le FEC de l'exercice en cours (18 champs obligatoires, dont la date de pièce et la date de validation) |
| **Sortie** | Un classeur Excel de 9 onglets : Mode d'emploi, Synthèse, Priorités, Clôture, Délais, Récurrences, Anomalies, Écritures, Contrôles. S'y ajoute une note `.md` du même nom : diagnostic, plan d'automatisation et questions à poser au client, projet à relire avant envoi |

## Ce que fait l'agent

1. **Clôture** : pour chaque mois, le jour de validation des achats et de la paie (le lot de clôture), la dernière validation, les écritures validées après l'objectif (J+10 par défaut) et celles ajoutées une fois le mois clos, au-delà de l'objectif.
2. **Délais** : par flux (ventes, achats, banque, paie, opérations diverses), l'origine probable des écritures et le délai entre l'écriture et sa validation ; par fournisseur, le délai entre la date de la facture et sa comptabilisation.
3. **Écritures manuelles et récurrentes** : part des opérations diverses, écritures sans pièce, groupes d'écritures qui reviennent chaque mois (même fournisseur ou même libellé), avec le levier adapté : écriture d'abonnement, lecture automatique des factures, import de la paie, modèle d'écriture.
4. **Lettrage** des comptes 401 et 411 : taux, délai moyen, lignes non lettrées.
5. **Anomalies** : celles de l'agent Diagnostic FEC (mêmes règles), chacune avec un levier de processus.
6. **Plan d'automatisation** : chaque constat devient une action, avec les écritures concernées, l'enjeu, la priorité (haute, moyenne, faible) et la prochaine étape.

Principes :
- Tout le classeur est en formules : objectif de clôture, délai cible, récurrence, lettrage cible et seuils de priorité se modifient dans la Synthèse.
- Le FEC ne dit pas qui saisit ni comment : l'origine des écritures est déduite du journal, à confirmer avec le client. Aucun gain de temps n'est chiffré.
- Chaque chiffre cité dans la note est vérifié contre la formule du classeur (onglet Contrôles).

![Synthèse](<../captures/40 - Agent Audit des processus - Synthèse.png>)

![Priorités](<../captures/41 - Agent Audit des processus - Priorités.png>)

![Clôture](<../captures/42 - Agent Audit des processus - Clôture.png>)

## L'exemple

- Le FEC d'exemple part de celui de [`../exemple-2026/`](../exemple-2026) et ne change que la date de pièce des factures d'achats et la date de validation des écritures : montants, comptes et dates d'écriture restent identiques au centime. Il simule un processus avec des défauts voulus (`exemple/defauts_plantes.json`) : clôture tardive en juillet (J+24) et en août (J+27), trois OD d'impôts et taxes passées un mois après la clôture, factures d'un fournisseur comptabilisées 28 à 42 jours après leur date.
- L'agent les retrouve : 5 mois sur 10 clos dans l'objectif de J+10, 3 écritures ajoutées après le lot de clôture, factures de Transports Garonne comptabilisées en 35,8 jours en moyenne. Le plan classe 11 actions, dont 6 de priorité haute.
- Une vérification rapproche le classeur des défauts plantés et du FEC source : 12 rapprochements sur 12 sont OK.
- Les sorties de l'exemple sont dans [`sortie/`](sortie), dont la [note](<sortie/Audit des processus - Société X 2026.md>).

## Données du client

Le traitement se fait en local uniquement. Les écritures d'un client ne passent dans un outil d'IA qu'avec son accord écrit, et tout est relu avant envoi. Ni FEC réel ni classeur de client n'est publié.

## Limites

- Le FEC ne contient ni la date ni le mode de saisie : la vitesse de clôture se lit sur les dates de validation. Une validation en un seul lot mesure la clôture, pas le travail au fil de l'eau.
- L'origine des écritures (saisie ou import) est déduite du journal.
- Les leviers sont des pistes à valider selon les outils du client : l'agent ne réalise aucune automatisation et ne chiffre aucun gain de temps.
- Les mois sont ceux des dates d'écriture ; le délai de comptabilisation n'est mesuré que sur les journaux de factures (ventes, achats).

---

## English summary

**Finance process audit agent.** It starts from a French company's FEC (the legally required export of all accounting entries) and measures the monthly close (the day purchases and payroll are validated, entries validated after the target, entries added once the month is closed, beyond the target), booking and validation delays by flow and by supplier, the share of manual journal entries, recurring entries that could be automated, and the lettering of customer and supplier accounts. It reuses the FEC diagnostic agent's anomaly rules. The output is a 9-tab Excel workbook, driven by formulas with adjustable targets, plus a draft note: findings, an automation plan ranked by priority, and questions for the client.

**Test bench:** the example is a fictitious company from January to October 2026, with planted process defects (late close in July and August, three entries posted after the close, one supplier's invoices booked about five weeks late). A verification step reconciles the workbook with the planted defects and the source FEC (12/12 OK). There is no client data, and the agent's code is not published.
