# Audit des processus financiers – Société X – 2026 (projet à relire)

Source : FEC 123456789FEC20261031.txt, de janvier 2026 à octobre 2026 ; 698 écritures analysées (hors à-nouveaux). Objectif de clôture J+10, délai cible de comptabilisation des factures 10 jours, récurrence à partir de 6 mois, taux de lettrage cible 95 % : paramètres à fixer avec le client.
Projet établi automatiquement : chaque constat est à valider avec le client. Le FEC ne dit pas qui saisit ni comment : l'origine des écritures (saisie, import) est déduite du journal. Les chiffres viennent du classeur du même nom (onglet Contrôles : note = classeur).

## Constats

- Clôture : 5 mois sur 10 clos dans l'objectif de J+10. Achats et paie validés après l'objectif en juillet 2026 (J+24) et août 2026 (J+27). En mars 2026, juin 2026 et septembre 2026, le lot de clôture est à l'heure, mais une écriture a été validée après l'objectif (voir plus bas). Jour de validation moyen des achats et de la paie : J+12,4.
- 41 écritures validées après J+10 (5,9 % des écritures analysées).
- 3 écritures ajoutées après le lot de clôture de leur mois : Impots et taxes 03/2026 (OD, pièce IT26-03), validée à J+35 pour un lot à J+10 ; Impots et taxes 06/2026 (OD, pièce IT26-06), validée à J+38 pour un lot à J+10 ; Impots et taxes 09/2026 (OD, pièce IT26-09), validée à J+33 pour un lot à J+10.
- Factures d'achats : délai moyen de 6,1 jours entre la date de la facture et sa comptabilisation ; Transports Garonne 35,8 jours en moyenne (20 factures), au-delà du délai cible de 10 jours.
- Opérations diverses (saisie manuelle) : 1,7 % des écritures ; aucune écriture sans référence de pièce.
- Lettrage : 92,6 % des lignes de tiers lettrées, en 19,0 jours en moyenne ; 46 lignes non lettrées.
- 18 groupes d'écritures reviennent au moins 6 mois : Euro Fournitures (26 écritures), Agence Com'Sud (20 écritures), Transports Garonne (20 écritures), Comptoir Industriel (18 écritures), Grossiste Materiaux SA (16 écritures), Pose et Services (15 écritures).
- Diagnostic FEC : 11 anomalies, dont 4 de gravité élevée (écriture passée un week-end : 7, créance client de plus de 90 jours : 3, compte d'attente non soldé : 1).

## Plan d'automatisation, classé par priorité

| Rang | Priorité | Domaine | Constat | Écritures | Levier |
|---:|---|---|---|---:|---|
| 1 | Haute | Clôture | Mois clos au-delà de J+10 | 41 | Validation des achats au fil de l'eau et calendrier de clôture daté (tâches de J+1 à l'objectif) |
| 2 | Haute | Achats | Fournisseurs dont les factures sont comptabilisées au-delà du délai cible | 20 | Facture électronique ou lecture automatique (OCR) ; réception des factures à une adresse dédiée |
| 3 | Haute | Clôture | Écritures ajoutées après le lot de clôture du mois | 3 | Liste des écritures de clôture préparée à l'avance et verrouillage de la période après validation |
| 4 | Haute | Anomalies | Diagnostic FEC : créance client de plus de 90 jours | 3 | Relances clients automatiques et suivi de la balance âgée |
| 5 | Haute | Anomalies | Diagnostic FEC : compte d'attente non soldé | 1 | Rapprochement bancaire automatique et revue mensuelle des comptes d'attente |
| 6 | Haute | Récurrences | Factures fréquentes d'un même fournisseur, à montant variable | 156 | Facture électronique ou lecture automatique (OCR) |
| 7 | Moyenne | Lettrage | Taux de lettrage des comptes de tiers | 46 | Lettrage automatique (règles par référence de facture) et rapprochement bancaire automatique |
| 8 | Moyenne | Opérations diverses | Opérations diverses passées chaque mois | 38 | Modèle d'écriture ou calcul automatique |
| 9 | Moyenne | Récurrences | Écritures mensuelles à montant fixe (abonnements, échéances) | 30 | Écriture automatique (abonnement ou échéancier) |
| 10 | Faible | Paie | Écriture de paie passée chaque mois | 10 | Import automatique de l'écriture de paie |
| 11 | Faible | Anomalies | Diagnostic FEC : écriture passée un week-end | 7 | Contrôle de la date d'écriture à la saisie (date de pièce, période ouverte) |

Priorité haute : clôture retardée, factures comptabilisées tard, anomalie de gravité élevée, ou au moins 100 écritures concernées. Aucun gain de temps n'est chiffré : il dépend des outils du client.

## Questions à poser au client

- Pourquoi la clôture glisse-t-elle en juillet 2026 et août 2026 (congés, pièces reçues en retard, validation en un seul lot) ?
- Les écritures ajoutées après la clôture (Impots et taxes 03/2026, Impots et taxes 06/2026, Impots et taxes 09/2026) peuvent-elles être préparées avant la fin du mois ?
- Comment arrivent les factures de Transports Garonne (courrier, courriel, plateforme) et qui les transmet à la comptabilité ?
- Quels journaux sont saisis à la main et lesquels sont importés (facturation, banque, paie) ? Le FEC ne le dit pas.
- Quel logiciel comptable est utilisé, et propose-t-il les écritures d'abonnement, la lecture des factures et le lettrage automatique ?
- Les anomalies du diagnostic FEC (onglet Anomalies) sont-elles connues et justifiées ?

## Limites

- Le FEC ne contient ni la date de saisie ni le mode de saisie : la vitesse de clôture se lit sur les dates de validation.
- Une date de validation unique pour tout un mois (validation en un lot) mesure la clôture, pas le travail au fil de l'eau.
- Les leviers sont des pistes à confirmer selon les outils du client ; aucune automatisation n'est faite par l'agent.
