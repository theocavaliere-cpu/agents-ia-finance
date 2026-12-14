# Agent Trésorerie à 13 semaines

*English summary at the bottom.*

L'agent prévoit la trésorerie d'une PME semaine par semaine sur 13 semaines. Il part du FEC (fichier des écritures comptables), du budget mensuel et de l'échéancier des décaissements connus, puis produit un classeur Excel et une note à relire : semaines sous le seuil d'alerte, point bas, créances à relancer, leviers.

> **Banc d'essai.** L'exemple fourni est celui d'une société fictive, « Société X » : FEC du 01/01 au 31/10/2026, budget 2026 et échéancier. Il ne contient aucune donnée confidentielle. Le seuil d'alerte de 200 k€ est un choix pour l'exemple, pas une donnée de la société. Le code de l'agent n'est pas publié.

## Entrée et sortie

| | |
|---|---|
| **Entrée** | Un FEC à la date de situation, le budget mensuel par poste (CSV) et, si besoin, l'échéancier des décaissements connus (CSV : emprunts, investissements, impôt sur les sociétés) |
| **Sortie** | Un classeur Excel de 8 onglets : Mode d'emploi, Synthèse, Encaissements, Décaissements, Flux du budget, Délais observés, Hypothèses, Contrôles. S'y ajoute une note `.md` du même nom, projet à relire avant tout envoi |

## Ce que fait l'agent

1. Il lit le FEC :
   - le solde bancaire d'ouverture (comptes 51) ;
   - les factures clients et fournisseurs non lettrées, comme l'agent Diagnostic FEC ;
   - le délai de règlement observé de chaque client et de chaque fournisseur, calculé sur les factures lettrées ;
   - les dettes sociales (431), les impôts et taxes à payer (447) et la TVA à décaisser (44551).
2. Il date chaque flux :
   - facture ouverte : date de facture + délai observé du tiers. Échéance passée → semaine 1, « à relancer » côté clients ;
   - créance de plus de 90 jours : douteuse, exclue de la prévision et listée ;
   - flux nouveaux du budget : ventes et achats réglés au délai observé, loyers le 1er, salaires le 27, charges sociales et impôts du mois M le 15 de M+1 ;
   - un paiement qui tombe un week-end ou un jour férié fixe passe au jour ouvré suivant ;
   - échéancier : à sa date.
3. Il écrit le tableau des 13 semaines (encaissements et décaissements par catégorie, flux net, trésorerie de début et de fin, seuil, alerte), les chiffres clés, un graphique de la trésorerie de fin de semaine avec le seuil et un pont de l'ouverture à la fin S13.

Principes :
- Tout est en formules : changer un délai, un jour de paiement, le seuil ou la date de début (cellules crème) recalcule la prévision.
- Retards et créances douteuses sont des **points à vérifier** avec le dirigeant, jamais des constats définitifs.
- 12 contrôles rapprochent le classeur du FEC (banque, clients, fournisseurs, dettes sociales et fiscales), de l'échéancier et du budget.

![Synthèse](<../captures/30 - Agent Trésorerie 13 semaines - Synthèse.png>)

![Encaissements](<../captures/31 - Agent Trésorerie 13 semaines - Encaissements.png>)

## L'exemple

- Données de [`../exemple-2026`](../exemple-2026) : FEC au 31/10/2026, `budget_2026.csv`, `echeancier.csv`. Horizon du 02/11/2026 au 31/01/2027 ; janvier 2027 reprend le budget de janvier 2026, faute de budget 2027.
- Résultat avec un seuil de 200 k€ : ouverture 105 k€, point bas 126 k€ en semaine 4, semaines 3, 4 et 5 sous le seuil (74 k€ manquent au point bas), fin S13 312 k€. Les 204 k€ de créances en retard sont prévus en semaine 1 : sans leur encaissement, les 13 semaines passent sous le seuil (point bas −78 k€).
- Défauts plantés retrouvés : deux factures d'Hexa Logistique impayées depuis plus de 90 jours et la créance en litige de Delta Froid de 2025 (84,7 k€ de créances douteuses).
- Une vérification rapproche la prévision du FEC, de l'échéancier et du modèle de budget du portfolio : 11 rapprochements sur 11 sont OK ([résultat](sortie/rapprochement_fec_budget.txt)).
- Les sorties de l'exemple sont dans [`sortie/`](sortie), dont la [note](<sortie/Trésorerie 13 semaines - Société X 2026-11-02.md>).

## Confidentialité des données

Le traitement se fait en local uniquement. Les écritures d'une entreprise ne passent dans un outil d'IA qu'avec son accord écrit, et tout est relu avant envoi. Aucun FEC réel ni classeur réel n'est publié.

## Limites

- Chaque tiers est prévu à son délai moyen : un client qui paie irrégulièrement peut décaler la prévision.
- Seuls les jours fériés fixes sont reportés : lundi de Pâques, Ascension et lundi de Pentecôte ne sont pas gérés.
- Le budget est hors TVA : seul le solde de TVA à décaisser du FEC est prévu.
- Les acomptes clients et fournisseurs, les comptes d'attente et les débiteurs ou créditeurs divers ne sont pas prévus : à voir avec le comptable.

---

## English summary

**13-week cash forecast agent.** It starts from a French company's FEC (the legally required export of all accounting entries), the monthly budget and a schedule of known payments. Open customer and supplier invoices are dated with each counterparty's observed payment delay, computed from matched entries. Overdue receivables are flagged for collection, and receivables over 90 days are excluded as doubtful. New flows come from the budget: sales, purchases, rent, payroll, social charges and taxes. The output is an 8-tab Excel workbook, fully formula-driven: a weekly table, alerts below the cash threshold, the low point, a cash bridge and 12 reconciliation checks. A draft note comes with it.

**Test bench:** fictitious company data; the 200 k€ threshold is a demo choice. A verification step reconciles the forecast with the FEC, the payment schedule and the portfolio budget model (11/11 OK). There is no confidential data.
