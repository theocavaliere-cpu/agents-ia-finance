# Agents IA pour la finance d'entreprise

**Français** · [English](README.en.md)

Les textes du dépôt existent aussi en anglais : cette page en entier, et un résumé en anglais en bas de chaque page d'agent. Les classeurs de modélisation financière existent aussi en anglais, dans [`modelisation-financiere/exemples/EN/`](<modelisation-financiere/exemples/EN>), ainsi que 45 des 55 captures, dans [`captures/EN/`](<captures/EN>). Les classeurs des autres agents peuvent être produits en anglais sur demande.

Ce dépôt présente les résultats de mes agents, construits avec Claude Code : modélisation financière, analyse et pilotage FP&A, administration Salesforce. Ils automatisent les tâches répétitives, ce qui laisse plus de temps pour l'analyse. Chaque sortie est relue et validée par un humain.

Voir aussi [saas-fpa-models](https://github.com/theocavaliere-cpu/saas-fpa-models) : quatre modèles FP&A sous Excel, en anglais, pour une société SaaS B2B fictive en cybersécurité (ARR sur 3 ans, capacité Sales et Customer Success, effectifs et charges, KPI).

Vue d'ensemble en PDF, 27 pages : [vitrine portfolio](<vitrine/Vitrine portfolio - Théo Cavalière.pdf>) · [English](<vitrine/EN/Portfolio showcase - Théo Cavalière.pdf>).

## Qui suis-je

Théo Cavalière : 5 ans d'analyste M&A chez Oaklins, administrateur Salesforce certifié.

- 5 ans d'analyste en fusions-acquisitions chez Oaklins (Toulouse) : plus de 25 opérations de PME et d'ETI, en sell-side et en buy-side. J'ai réalisé plus de 50 business plans, ainsi que des modèles de LBO et de valorisation.
- Administrateur Salesforce certifié.
- Création d'agents spécialisés pour automatiser des tâches et rendre les processus beaucoup plus performants.

## Les agents

| Agent | Entrée | Sortie | Dossier |
|---|---|---|---|
| **Modélisation financière** | Hypothèses, ou comptes historiques de l'entreprise | Classeurs Excel en formules : business plan (3 états reliés), LBO, valorisation, budget et reporting mensuel, tableau de bord RevOps, achats et stocks retail | [`modelisation-financiere/`](modelisation-financiere) |
| **Diagnostic FEC** | FEC (fichier des écritures comptables) | Diagnostic financier : comptes reconstitués, BFR et délais, trésorerie mensuelle, balance âgée, anomalies à justifier, EBITDA retraité. Une note de synthèse l'accompagne | [`diagnostic-fec/`](diagnostic-fec) |
| **Revue du pipeline** | Deux exports Salesforce des opportunités, à une semaine d'écart, et les objectifs | Revue hebdomadaire : prévision par commercial, alertes de saisie, bridge du pipeline. Une note de réunion l'accompagne | [`revue-pipeline/`](revue-pipeline) |
| **Budget vs réel** | FEC de l'exercice en cours et budget mensuel par poste | Écarts du mois et du cumul, décomposés en effet volume, effet prix et nouvelles charges. Un commentaire de gestion l'accompagne | [`budget-reel/`](budget-reel) |
| **Atterrissage** | FEC de l'exercice en cours et budget (ou business plan) | Prévision de fin d'année recalée sur le réel, en scénarios bas, mid et haut, avec un export vers le business plan | [`atterrissage/`](atterrissage) |
| **Trésorerie à 13 semaines** | FEC (factures ouvertes, délais observés), budget et échéancier | Prévision glissante semaine par semaine, alertes sous le seuil, créances en retard et douteuses, leviers | [`tresorerie-13-semaines/`](tresorerie-13-semaines) |
| **Reporting mensuel** | FEC de l'exercice en cours et budget | Pack de la direction : indicateurs, compte de résultat, trésorerie et commentaires, sous Excel et sous PowerPoint | [`reporting-mensuel/`](reporting-mensuel) |
| **Restitution PowerPoint** | Classeur Excel d'un business plan ou d'un LBO | Plan des diapositives à valider, puis présentation 16:9 dont chaque chiffre est lu dans le classeur et tracé dans une table des sources, avec la comparaison des scénarios | [`restitution-powerpoint/`](restitution-powerpoint) |
| **Audit des processus financiers** | FEC (dates de pièce, d'écriture et de validation, lettrage) | Vitesse de clôture mensuelle, délais de comptabilisation et de validation, écritures manuelles et récurrentes, lettrage des tiers, anomalies du diagnostic FEC, plan d'automatisation classé par priorité. Une note de synthèse l'accompagne | [`audit-processus/`](audit-processus) |
| **Qualité des données CRM** | Exports Salesforce des opportunités de plusieurs filiales et table de correspondance validée | Score de qualité sur 100 par filiale et pour le groupe (complétude, fraîcheur, cohérence, exactitude, dynamique), pont du pipeline, plan d'action par filiale et un extrait par filiale. Testé sur un groupe fictif : 134 points sur 134 | [`qualite-crm/`](qualite-crm) |
| **Administrateur Salesforce** | Demande écrite et cahier des charges | Configuration Salesforce construite et testée en sandbox, puis livrée dans une org de test (avec l'approbation humaine de chaque lot sur le second banc). Testé sur des organisations fictives : 16 exigences sur 16, puis 65 points sur 66 | [`administration-salesforce/`](administration-salesforce) |

Chaque sortie se contrôle elle-même. Chaque classeur a un onglet « Contrôles », et ses chiffres sont rapprochés de modèles de référence. D'autres agents seront ajoutés.

![Business plan : compte de résultat](<captures/03 - Business plan - Compte de résultat.png>)

![Diagnostic FEC : synthèse](<captures/22 - Agent Diagnostic FEC - Synthèse.png>)

![Trésorerie à 13 semaines : synthèse](<captures/30 - Agent Trésorerie 13 semaines - Synthèse.png>)

![Reporting mensuel : tableau de bord](<captures/32 - Agent Reporting mensuel - Tableau de bord.png>)

Les 55 captures se trouvent dans [`captures/`](captures).

## Comment ça marche

- Les agents tournent en local, avec Claude Code.
- Ils partent d'exports standards : FEC, exports Salesforce, budget en CSV, comptes historiques.
- Ils produisent un classeur Excel en formules, avec son mode d'emploi et ses contrôles, et une note de synthèse. Le reporting y ajoute une présentation PowerPoint.
- Chaque sortie est rapprochée de chiffres de référence, puis relue avant d'être envoyée.
- Le code des agents n'est pas publié. Ce dépôt montre ce qu'ils produisent sur des données fictives.

## Données

Ce dépôt est un **banc d'essai sur données fictives**. Tous les exemples portent sur des sociétés inventées (« Société X », « Magasin X » pour le modèle retail ; Klaro et Equinoxe pour l'agent Salesforce, testé dans des organisations de test) et ne contiennent aucune donnée confidentielle. Les données d'entrée des agents de pilotage se trouvent dans [`exemple-2026/`](exemple-2026) : un FEC de janvier à octobre 2026, le budget, l'effectif et l'échéancier.

Sur un cas réel, les données sont traitées en local. Elles ne passent dans un outil d'IA qu'avec l'accord écrit de l'entreprise concernée.

## Licence

Tous droits réservés : voir [LICENSE](LICENSE). Le dépôt est public pour être consulté. Toute réutilisation demande mon accord écrit.
