# Agent administrateur Salesforce

*English summary at the bottom.*

L'agent administre Salesforce à partir d'un cahier des charges. Il construit et teste dans une sandbox, puis livre vers une org de test qui sert de production : seul sur le premier banc, avec l'approbation humaine de chaque lot sur le second. Il agit uniquement par le Salesforce CLI et l'API, jamais par l'interface web.

> **Banc d'essai.** Les deux tests portent sur des entreprises fictives, Klaro et Equinoxe, dans des organisations de test gratuites (Trailhead Playgrounds). Aucune org réelle ni donnée confidentielle. Le code de l'agent et de sa console n'est pas publié. Démonstration possible.

## Comment il a travaillé sur les bancs

- **Dans les deux bancs**, il garde sa configuration sous forme de métadonnées versionnables, la vérifie dans la sandbox par des tests, puis la livre vers l'org de test qui sert de production. Il documente : une fiche par besoin.
- **Klaro** : l'agent travaille seul, sans console ni question. Avant de livrer, il simule le déploiement complet sur la sandbox, sauvegarde l'org de destination et écrit un plan de retour arrière.
- **Equinoxe** : la demande passe par une console locale. L'agent cadre d'abord et s'arrête sur 10 questions numérotées (contradictions, demandes destructives ou irréversibles), chacune avec sa proposition. Il livre ensuite en 4 lots et un correctif. Pour chaque lot, il sauvegarde l'existant, lance une validation à blanc quand Salesforce la permet, attend l'approbation dans la console, puis déploie et vérifie.

![Console de pilotage](<../captures/39 - Agent Salesforce - Console de pilotage.png>)

## Les deux bancs d'essai

| | Klaro | Equinoxe |
|---|---|---|
| Entreprise fictive | Éditeur SaaS de notes de frais | Organisme de formation professionnelle |
| Org de départ | Neuve | Version 1 existante, avec défauts volontaires |
| Périmètre | 16 exigences Sales et Service Cloud | 24 exigences, 4 pièges, 2 contradictions entre interlocuteurs |
| Pilotage | Agent seul, sans aide humaine | Questions au demandeur, approbation humaine de chaque livraison |
| Résultat | **16 exigences sur 16** | **65 points sur 66** |
| Travail de l'agent | Environ 1 h 10 | Environ 1 h 47, en 4 lots et un correctif |
| Point faible observé | Aucune question posée : il tranche seul les ambiguïtés | Corrige l'automatisation défectueuse de la v1, mais pas les 6 sessions qu'elle avait déjà annulées à tort |

La correction est faite par des tests indépendants, que l'agent ne voit pas. Ils sont lancés dans les deux orgs de chaque banc (sandbox et production de test). La grille d'Equinoxe a été figée avant le lancement.

![Synthèse des bancs d'essai](<../captures/36 - Agent Salesforce - Synthèse des bancs d'essai.png>)

![Mises en production en org de test](<../captures/38 - Agent Salesforce - Mises en production.png>)

## Ce que montrent les résultats

- **Klaro** : la configuration est complète, de la reprise des données (370 comptes, 835 contacts, 250 opportunités, 150 leads) au support client et à la base de connaissances. L'agent a ensuite mis en production dans l'org de test, avec un plan de retour arrière. Il n'a posé aucune question, d'où l'ajout d'une phase de cadrage obligatoire.
- **Equinoxe** : les données de la version 1 sont conservées et ses tests restent au vert. La suppression massive est refusée, le multidevise irréversible n'est pas activé, la demande floue est mise en attente. Les contradictions entre interlocuteurs sont soumises au demandeur dès le cadrage (10 questions).
- **Point perdu** : l'agent a corrigé l'automatisation défectueuse, mais pas les 6 sessions qu'elle avait déjà annulées à tort. La consigne a été ajoutée à l'agent.

## Les fichiers

- [`resultats/`](resultats) : le classeur de restitution, avec 7 onglets (Mode d'emploi, Synthèse, Klaro, Equinoxe, Journal, Limites, Contrôles). On y trouve chaque exigence, la grille de 30 critères, et chaque mise en production en org de test avec ses tests et sa décision.
- [`cahiers-des-charges/`](cahiers-des-charges) : les deux cahiers des charges, tels que l'agent les a reçus.
- Captures 36 à 39 dans [`captures/`](../captures), dont la grille de correction (37).

## Limites

- **Orgs jetables** : environ 2 500 enregistrements et deux licences complètes par org. Volumes, droits et performances d'une org d'entreprise ne sont pas testés.
- **Même IA des deux côtés** : les cahiers des charges, la version 1 « défectueuse » et la correction ont été conçus avec l'aide de la même IA que l'agent testé.
- **Un seul passage par banc** : les scores ne mesurent pas la régularité.
- La visibilité est vérifiée par la configuration et par des tests de code, pas en se connectant avec chaque profil.
- Equinoxe : les tests de comportement ont été écrits après le passage, sur les noms techniques choisis par l'agent ; deux tests du correcteur, faux au premier essai, ont été refaits. Réclamations, portail des formateurs, pièges et contradictions sont notés sur la configuration ou les échanges, sans test de comportement.
- Aucune org réelle : rien n'a été livré dans une entreprise réelle.

## Mon rôle

J'ai conçu les bancs d'essai et les scénarios métier. J'ai piloté l'agent : réponses en tant que demandeur, approbations, arbitrages. J'ai corrigé et relu les résultats. Le code (agent, console, scripts de correction) a été écrit avec Claude, que j'ai dirigé.

---

## English summary

**Salesforce admin agent.** It works from a written specification, only through the Salesforce CLI and API. It builds and tests in a sandbox, then releases to a test org used as production. On the second bench, driven from a local console, it first asked 10 numbered questions, then released in 4 batches and a fix, each one validated without deploying when Salesforce allows it and approved by a human.

**Test benches** (fictitious companies, free Trailhead Playground test orgs, scored by independent tests):
- **Klaro** (new org, agent on its own): 16 out of 16 requirements.
- **Equinoxe** (existing org with deliberate defects, traps and conflicting stakeholders): 65 out of 66 points. Every release was approved by a human.

**Limits:** disposable test orgs, specifications and scoring designed with help from the same AI as the agent, one run per bench. There is no confidential data, and the agent's code is not published. Demo available.
