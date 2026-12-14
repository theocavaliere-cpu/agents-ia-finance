# Agent Diagnostic FEC

*English summary at the bottom.*

L'agent part du FEC (fichier des écritures comptables) d'une PME et en tire un diagnostic financier : un classeur Excel et une note de synthèse. Il ne lui faut rien d'autre que les écritures.

> **Banc d'essai.** L'exemple fourni est le FEC d'une société fictive, « Société X », sur l'exercice 2025. Il ne contient aucune donnée confidentielle. Le code de l'agent n'est pas publié.

## Entrée et sortie

| | |
|---|---|
| **Entrée** | Un FEC au format de l'article A47 A-1 du LPF. Séparateur tabulation ou `\|`, colonnes débit-crédit ou montant-sens, encodage UTF-8 ou ISO 8859-15 |
| **Sortie** | Un classeur Excel de 11 onglets : Mode d'emploi, Synthèse, Compte de résultat, Bilan, Mensuel, Retraitements, Anomalies, Balance âgée, Balance, Fichier FEC, Contrôles. S'y ajoute une note `.md` du même nom, à lire avant la réunion avec le dirigeant |

## Ce que fait l'agent

1. L'agent lit le FEC et contrôle sa conformité avec les 7 tests de l'article A47 A-1. Il calcule ensuite :
   - la balance, le compte de résultat par rubrique et le bilan ;
   - le BFR, les délais clients, fournisseurs et stocks (DSO, DPO, DIO) ;
   - le chiffre d'affaires et la trésorerie par mois ;
   - la balance âgée et la concentration des clients ;
   - les anomalies et les retraitements proposés.
2. Il écrit le classeur et la note.

Principes :
- Une anomalie est un **point à justifier**, jamais une faute certaine : le classeur et la note le disent.
- Les retraitements de l'EBITDA sont des propositions, repérées par leur libellé (litige, rupture, indemnité…). Le dirigeant les valide par Oui ou Non dans l'onglet Retraitements.
- Les chiffres viennent des seules écritures : l'agent n'ajoute aucune écriture d'inventaire.

![Diagnostic FEC : synthèse](<../captures/22 - Agent Diagnostic FEC - Synthèse.png>)

![Diagnostic FEC : anomalies](<../captures/23 - Agent Diagnostic FEC - Anomalies.png>)

## L'exemple

- Le FEC d'exemple, [`exemple/123456789FEC20251231.txt`](exemple/123456789FEC20251231.txt) (2 376 lignes), est généré pour reproduire l'exercice 2025 du business plan de l'[agent de modélisation](../modelisation-financiere).
- 9 anomalies y sont plantées : un compte d'attente non soldé, un doublon fournisseur, une OD ronde passée un dimanche sans pièce, un client créditeur, une grosse facture au 31/12, une créance de 208 jours, une indemnité de rupture et des honoraires de litige.
- Le diagnostic est rapproché du business plan : 21 rapprochements sur 21 sont OK ([résultat](sortie/rapprochement_bp.txt)).
- Les sorties de l'exemple sont dans [`sortie/`](sortie), dont la [note](<sortie/Diagnostic FEC - Société X 2025.md>).

## Confidentialité des données

Le traitement se fait en local uniquement. Les écritures d'une entreprise ne passent dans un outil d'IA qu'avec son accord écrit, et tout est relu avant envoi. Aucun FEC réel ni classeur réel n'est publié.

## Limites

- Les rubriques suivent le plan comptable général. Avec un plan de comptes très personnalisé, des comptes peuvent rester « NON CLASSÉ » : le contrôle passe alors en erreur.
- Les délais clients et fournisseurs sont estimés TTC, à partir du taux de TVA moyen observé.
- Le diagnostic porte sur un seul exercice : il n'y a pas de comparaison avec N-1.

---

## English summary

**FEC diagnostic agent.** It starts from a French company's FEC (the legally required export of all accounting entries). From the entries alone, it rebuilds the income statement and balance sheet, then computes working capital and DSO / DPO / DIO, monthly revenue and cash, aged receivables and customer concentration. It also flags anomalies to be explained and proposes EBITDA adjustments. The output is an 11-tab Excel workbook plus a summary note.

**Test bench:** the example is a fictitious company's FEC with 9 planted anomalies. The diagnostic reconciles with the business plan of the modeling agent (21/21 OK). There is no confidential data, and the agent's code is not published.
