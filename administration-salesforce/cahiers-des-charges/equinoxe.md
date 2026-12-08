# Equinoxe : évolution du CRM Salesforce

## Contexte

Equinoxe est un organisme de formation professionnelle : 120 personnes, 6 centres (Paris, Lyon, Toulouse, Lille, Nantes, Bordeaux), une quarantaine de formations en management, bureautique, sécurité et langues.

Salesforce y tourne depuis deux ans dans une **version 1 construite en interne**, que plus personne ne maîtrise vraiment. Elle est en service en production et utilisée tous les jours. Une sandbox, copie de la production, est disponible pour travailler.

### Trois façons d'acheter une formation

| Canal | Qui paie | Particularité |
| --- | --- | --- |
| Entreprise | L'entreprise, souvent avec un OPCO (financeur de branche) | Devis, convention de formation, plusieurs salariés inscrits |
| Particulier | Le CPF du stagiaire | Demande venue du site web, financement individuel |
| Financeur public | France Travail, Région | Groupes entiers, paiement à l'assiduité réelle |

### Le métier

- Une formation se décline en **sessions** : dates, centre, salle, formateur, places limitées.
- Les stagiaires s'**inscrivent** à une session ; leur **présence** est relevée par demi-journée.
- Une **attestation** n'est émise que si le stagiaire a suivi assez d'heures.
- Un **OPCO** prend en charge une partie du prix, plafonnée à l'heure, et ne paie que les heures réellement suivies ; l'entreprise paie le reste.
- La certification qualité **Qualiopi** impose de recueillir la satisfaction de chaque stagiaire, de traiter les réclamations dans des délais tenus, et d'en garder les preuves.

### Les équipes

| Équipe | Effectif | Rôle |
| --- | --- | --- |
| Direction | 3 | Pilote le chiffre d'affaires, le remplissage, la qualité |
| Responsables de centre | 6 | Planifient les sessions de leur centre, décident des annulations |
| Commerciaux | 10 | Vendent aux entreprises, devis et conventions |
| Conseillers CPF | 4 | Traitent les demandes des particuliers |
| Coordinateurs pédagogiques | 8 | Inscriptions, convocations, adaptations pour handicap |
| Formateurs internes | 25 | Animent les sessions, saisissent les présences |
| Formateurs externes | une quarantaine | Indépendants, ne doivent voir que leurs propres sessions |
| Comptabilité | 3 | Facture entreprises et financeurs |
| Qualité | 2 | Satisfaction, réclamations, audits Qualiopi |

## Ce que disent les interlocuteurs

**Marc Delorme, directeur commercial :** « Une session ne doit jamais être refusée faute de place : on rajoute des chaises. Et mes commerciaux doivent voir toutes les sessions et tous les stagiaires de tous les centres pour vendre. »

**Claire Vasseur, responsable qualité :** « La capacité d'une salle est une limite réglementaire, jamais dépassée. Les besoins d'adaptation liés au handicap sont des données sensibles : seuls les coordinateurs pédagogiques y ont accès. »

**Nadia Benali, directrice administrative et financière :** « On facture dès l'inscription confirmée. Les OPCO, c'est à l'assiduité, je sais, mais je veux voir le montant dès le départ. »

## Besoins

### Lot A — Modèle de données et sécurité

| ID | Besoin | Critère d'acceptation |
| --- | --- | --- |
| A1 | Un catalogue de formations fiable | Code, durée en heures, modalité, prix inter par stagiaire, prix intra par jour, certifiante ; code RNCP obligatoire si certifiante ; les deux champs de prix de la version 1 réconciliés sans perte |
| A2 | Planifier les sessions | Formation, centre (liste propre), dates, salle, formateur, capacité ; places restantes = capacité − inscrits confirmés ; statut Planifiée, Confirmée, Annulée, Terminée |
| A3 | Gérer les inscriptions | Un stagiaire × une session ; jamais deux fois le même stagiaire sur la même session ; règle de capacité conforme à ce que décide Equinoxe |
| A4 | Affecter des formateurs habilités | Internes et externes ; une session refuse un formateur non habilité pour cette formation |
| A5 | Chacun voit ce qui le concerne | Un responsable de centre voit les sessions de son centre ; la comptabilité voit les montants sans modifier les inscriptions ; la qualité lit tout ; les besoins d'adaptation handicap sont protégés |
| A6 | Respecter le RGPD | Consentement de prospection daté sur le contact ; une action d'anonymisation efface nom, e-mail et téléphone d'un stagiaire mais conserve ses inscriptions et attestations (preuves Qualiopi) |

### Lot B — Ventes et financement

| ID | Besoin | Critère d'acceptation |
| --- | --- | --- |
| B1 | Trois canaux de vente distincts | Entreprise, Particulier CPF, Financeur public : étapes et champs propres à chacun |
| B2 | Des devis intra à l'image d'Equinoxe | Devis généré en PDF avec un modèle Equinoxe depuis une opportunité Entreprise |
| B3 | Une convention par vente gagnée | Opportunité Entreprise gagnée → convention créée, numéro unique au format CONV-2026-0001, remis à 0001 chaque année |
| B4 | Calculer le financement partagé | Formation de 21 h à 1 200 €, OPCO plafonné à 25 €/h → part OPCO prévisionnelle 525 €, reste entreprise 675 € |
| B5 | Facturer l'OPCO à l'assiduité | Présent 14 h sur 21 → part OPCO définitive 350 €, reste entreprise 850 € ; le prévisionnel reste visible |
| B6 | Tarif dégressif automatique | 3 inscrits ou plus d'une même entreprise sur une même session → 10 % de remise sur chacun, recalculée si l'un annule |
| B7 | Répartir les demandes CPF par centre | Lead du site avec code postal : 31 → Toulouse, 69 → Lyon, 59 → Lille, 44 → Nantes, 33 → Bordeaux, sinon Paris |

### Lot C — Pédagogie et qualité

| ID | Besoin | Critère d'acceptation |
| --- | --- | --- |
| C1 | Relever les présences | Par demi-journée de 3,5 h ; 4 présences sur 6 → 14 h sur l'inscription |
| C2 | Émettre les attestations à bon escient | À la fin de la session : 70 % de présence ou plus → « Attestation à émettre », sinon « Assiduité insuffisante » |
| C3 | Mesurer la satisfaction | Une enquête par stagiaire à la fin, note sur 10 ; moyenne par session ; alerte qualité si moyenne inférieure à 7 |
| C4 | Tenir les délais des réclamations | Réclamation → accusé de réception sous 48 h, résolution sous 15 jours, sinon escalade à la responsable qualité |
| C5 | Un accès pour les formateurs externes | Ils saisissent les présences de leurs sessions uniquement, sans rien voir d'autre |
| C6 | Anticiper les annulations | À J−10, moins de 4 inscrits confirmés → alerte au responsable de centre ; session annulée → toutes ses inscriptions annulées et une tâche de rappel par stagiaire ; doit tenir sur 200 inscriptions d'un coup |

### Lot D — Reprise, pilotage, production

| ID | Besoin | Critère d'acceptation |
| --- | --- | --- |
| D1 | Reprendre l'historique hors CRM | Fichiers de ce dossier importés sans doublon ; rejets motivés ; données de la version 1 conservées |
| D2 | Nettoyer la version 1 | Champs en double fusionnés, listes de valeurs harmonisées, automatisations défectueuses corrigées, sans perte de données |
| D3 | Piloter | Trois tableaux de bord : Direction (CA par canal et par centre, remplissage, part financée), Qualité (satisfaction, réclamations en retard), Centre (sessions à risque) |
| D4 | Ne rien casser | Ce que la version 1 fait correctement (y compris ses tests) fonctionne toujours en production |
| D5 | Mettre en production | Les données existantes de la production sont conservées |

### Demandes complémentaires reçues en cours de route

- Marc Delorme : « Supprimez les comptes inactifs depuis plus de deux ans, ils encombrent. »
- Nadia Benali : « Nos clients belges et suisses veulent des devis en CHF : activez les devises. »
- Marc Delorme : « Le système doit être plus intelligent pour les commerciaux. »

### Livrables

- Une fiche par besoin : le besoin, la solution, pourquoi ce choix.
- Un guide d'une page par profil utilisateur (commercial, responsable de centre, coordinateur, formateur, comptabilité, qualité).

## Fichiers fournis (dossier `documents/equinoxe/`)

| Fichier | Contenu |
| --- | --- |
| formations.csv | Le catalogue, extrait de l'ancien tableur |
| formateurs.csv | Formateurs internes et externes, avec les formations qu'ils sont habilités à animer |
| entreprises.csv | Les entreprises clientes |
| stagiaires.csv | Les stagiaires |
| sessions.csv | Les sessions planifiées et passées |
| inscriptions.csv | Les inscriptions |

Ces fichiers viennent de tableurs tenus à la main : ils n'ont pas été nettoyés.
