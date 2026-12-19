# Agent de modélisation financière

*English summary at the bottom.*

Cet agent produit des modèles Excel prêts à présenter. Toutes les cellules calculées sont des formules et les hypothèses sont regroupées à gauche. Chaque modèle a son onglet de contrôles.

Il travaille avec Claude Code, en suivant une méthode, une charte et des règles de modélisation fixées par Théo. Il part de générateurs de référence, qu'il adapte au dossier : hypothèses, lignes, libellés.

> **Banc d'essai.** Les classeurs ci-dessous portent sur des sociétés fictives : « Société X » et, pour le retail, « Magasin X ». Ils ne contiennent aucune donnée confidentielle. Sur un cas réel, le modèle part des comptes de l'entreprise : aucun chiffre réel n'est inventé, et Théo relit tout avant diffusion. Le code de l'agent n'est pas publié.

## Les modèles

| Modèle | Contenu | Exemple |
|---|---|---|
| Business plan à 5 ans | 3 ans de réalisé (2023-2025) et 5 ans de prévisionnel (2026-2030). Compte de résultat, investissements, financement, bilan et flux de trésorerie sont reliés. 3 scénarios : bas, mid, haut | [classeur](<exemples/Portfolio - Business plan.xlsx>) · [English](<exemples/EN/Portfolio - Business Plan.xlsx>) |
| LBO | Valorisation d'entrée, emplois et ressources, table de capitalisation. Dette senior (tranches A et B, cash sweep), mezzanine PIK, obligations convertibles, covenants. Sortie au choix entre 2028 et 2030 ; répartition OC / AO avec ratchet du management. TRI et multiples, bridge de création de valeur, sensibilités | [classeur](<exemples/Portfolio - LBO.xlsx>) · [English](<exemples/EN/Portfolio - LBO.xlsx>) |
| Valorisation multicritère | DCF (croissance à l'infini et multiple de sortie), coût du capital (MEDAF, bêta réendetté), comparables boursiers et transactions comparables. Synthèse en football field ; sensibilité WACC × croissance | [classeur](<exemples/Portfolio - Valorisation.xlsx>) · [English](<exemples/EN/Portfolio - Valuation.xlsx>) |
| Budget et reporting mensuel | Budget mensuel, réel et écarts, analyse volume / taux de la marge, atterrissage (prévision glissante). Plan de trésorerie mensuel avec seuil d'alerte | [classeur](<exemples/Portfolio - Budget et reporting mensuel.xlsx>) · [English](<exemples/EN/Portfolio - Budget and Monthly Reporting.xlsx>) |
| Tableau de bord RevOps | À partir d'un export CRM des opportunités : prises de commandes, atteinte des objectifs, pipeline pondéré, entonnoir, performance par commercial et par source | [classeur](<exemples/Portfolio - Tableau de bord RevOps.xlsx>) · [English](<exemples/EN/Portfolio - RevOps Sales Dashboard.xlsx>) |
| Achats et stocks retail | Grand magasin fictif : 4 départements, 12 marques. Bilan de la saison close (ventes face au budget, démarque, écoulement, marge, stock final, orientation par marque), suivi mensuel du stock et de la couverture, enveloppe d'achat de la saison suivante (open to buy), commandes engagées et reste à engager | [classeur](<exemples/Portfolio - Achats et stocks retail.xlsx>) · [English](<exemples/EN/Portfolio - Retail Buying and Inventory.xlsx>) |
| Bibliothèque de graphiques | 12 graphiques réutilisables dans la charte (évolution, bridge, scénarios, entonnoir, football field…), alimentés par les chiffres des modèles | [classeur](<exemples/Bibliothèque de graphiques.xlsx>) · [English](<exemples/EN/Chart Library.xlsx>) |

![Business plan : synthèse](<../captures/02 - Business plan - Synthèse.png>)

![LBO : sortie des investisseurs](<../captures/11 - LBO - Sortie investisseurs.png>)

Les 25 captures des modèles sont dans [`captures/`](../captures), de 01 à 21 et de 52 à 55 pour le retail, et en anglais dans [`captures/EN/`](<../captures/EN>).

## Contrôles

- **Dans chaque classeur**, l'onglet « Contrôles » affiche OK ou ERREUR : bilan équilibré, trésorerie du tableau de flux égale à celle du bilan, sources égales aux emplois… Le résultat est rappelé dans le bandeau de chaque onglet.
- **Entre les modèles**, chaque chiffre partagé est rapproché, avec une tolérance de 0,05 k€. Par exemple, le budget 2026 doit être égal à l'année 2026 du BP, et le LBO et le DCF reprennent l'EBITDA du BP. Le dernier passage compte 52 rapprochements, tous OK : [résultat](rapprochement_resultat.txt).
- **Mise en forme** : un audit vérifie l'absence de cellules fusionnées et d'erreurs de formule, l'absence de format à plus de 2 décimales et de texte qui déborde.

## Comment l'agent est utilisé

1. Cadrage du besoin, à partir des comptes et d'un exemple de fichier.
2. L'agent construit le modèle en formules, dans la charte de Théo ou dans celle de l'entreprise.
3. Contrôles internes, rapprochements et vérification de quelques valeurs à la main (une ligne de BP, un TRI).
4. Théo relit le classeur, son mode d'emploi et la note d'hypothèses.

## Limites

- Les modèles sont des bases à adapter : la structure d'un dossier réel (plan de comptes, tranches de dette, montage) se règle au cas par cas.
- Les classeurs se recalculent à l'ouverture dans Excel.

---

## English summary

**Financial modeling agent.** It builds presentation-ready Excel models. Every calculated cell is a formula, assumptions sit on the left, and each workbook has a controls tab. It works with Claude Code, following Théo's method and house style. It starts from reference generators and adapts them to each case.

The models are:
- a 5-year business plan with three linked statements and three scenarios;
- an LBO model: debt tranches, PIK mezzanine, convertible bonds, covenants, investor exit with ratchet, IRR, value creation bridge;
- a multi-method valuation: DCF, WACC, trading and transaction comparables, football field;
- a monthly budget and reporting model;
- a RevOps dashboard;
- a retail buying and inventory model for a department store: season review by brand, monthly stock tracking, open to buy;
- a chart library.

All seven workbooks are also available in English, in [`exemples/EN/`](<exemples/EN>), with their screenshots in [`captures/EN/`](<../captures/EN>).

**Test bench:** all workbooks use fictitious companies ("Société X", and "Store X" for retail) and contain no confidential data. Each workbook checks itself, and 52 cross-model reconciliations are all OK. The agent's code is not published.
