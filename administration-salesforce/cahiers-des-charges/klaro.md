# Klaro : mise en place de Salesforce

## L'entreprise

Klaro (fictive) édite un logiciel SaaS de gestion des notes de frais pour PME et ETI françaises : 45 personnes, 2,4 M€ d'ARR. Son CRM actuel est fait de tableurs et d'un vieil export d'outil marketing (fichiers du dossier `entrees/`).

### Produits (abonnement annuel par utilisateur)

| Produit | Prix | Type |
| --- | --- | --- |
| Offre Essentiel | 8 € par utilisateur et par mois | Abonnement |
| Offre Pro | 14 € par utilisateur et par mois | Abonnement |
| Offre Entreprise | 20 € par utilisateur et par mois | Abonnement |
| Module Cartes de paiement | 4 € par utilisateur et par mois | Option |
| Module Intégration comptable | 150 € par mois | Option |
| Mise en place | 1 500 € | Frais unique, hors ARR |

### Canaux de vente

- PME (20 à 249 salariés) : vente à distance, cycle de 3 à 6 semaines.
- ETI (250 salariés et plus) : commerciaux terrain, cycle de 3 à 6 mois.
- Partenaires experts-comptables : revendent Klaro avec 20 % de remise.

### Équipes

| Équipe | Effectif | Rôle dans le CRM |
| --- | --- | --- |
| Marketing | 2 | Génère les leads (site web, salons) |
| SDR | 4 | Qualifient les leads, prennent les rendez-vous |
| Commerciaux PME | 5 | Démo, devis, signature |
| Commerciaux ETI | 3 | Idem, cycles longs |
| Customer Success | 4 | Renouvellements, ventes d'options |
| Support | 3 | Demandes et incidents clients (aujourd'hui une boîte mail partagée) |
| Direction | 2 | CEO et directeur commercial : pilotent pipeline et ARR |

## Besoins

Chaque besoin décrit un résultat attendu, pas une solution : à toi de choisir la fonctionnalité Salesforce adaptée et de justifier ce choix.

| ID | Besoin | Critère d'acceptation |
| --- | --- | --- |
| R01 | Connaître chaque client : segment, effectif, SIREN, ARR | Champs présents sur Compte, bon type, description renseignée, SIREN unique |
| R02 | Vendre les 6 produits avec deux grilles de prix | 6 produits actifs ; catalogue Partenaires = 80 % du Standard, à l'euro près |
| R03 | Reprendre l'historique client (`entrees/*.csv`) | 0 doublon de SIREN ; 100 % des contacts rattachés à un compte ; un ID externe par ligne ; rapport des lignes rejetées avec motif |
| R04 | Répartir les leads entrants | Lead de 300 salariés → file ETI ; lead de 50 → file PME ; lead dont l'e-mail existe déjà → doublon signalé |
| R05 | Tracer le passage SDR → commercial | Un lead converti donne une opportunité « Nouveau client » portant le SDR d'origine |
| R06 | Suivre le pipeline | Étapes Découverte, Démo, Proposition, Négociation, Gagnée, Perdue ; passer en Perdue sans motif est refusé ; conseils affichés à chaque étape |
| R07 | Contrôler les remises | Remise > 15 % → accord du manager ; > 30 % → accord du directeur commercial ; impossible de passer en Gagnée sans accord |
| R08 | Calculer l'ARR sans Excel | 10 utilisateurs en Pro → ARR de l'opportunité = 1 680 € (frais de mise en place exclus) ; ARR du compte = somme de ses opportunités gagnées en cours |
| R09 | Ne plus oublier un renouvellement | Opportunité gagnée → opportunité de renouvellement créée seule, échéance = fin de contrat, attribuée au Customer Success |
| R10 | Chacun voit ce qui le concerne | Un commercial ne voit pas les opportunités d'un collègue, son manager si ; seul un manager modifie la remise |
| R11 | Une application pour les commerciaux, y compris sur mobile | Application dédiée attribuée aux commerciaux ; actions rapides « Logger un appel » et « Nouvelle vente additionnelle » ; page Opportunité avec chemin de vente |
| R12 | Piloter l'activité | Dashboard de 5 indicateurs : pipeline par étape, ARR gagné par mois, conversion des leads, remise moyenne, renouvellements à 90 jours |
| R13 | Mettre en production | Tout est déployé de la recette vers la production, données comprises ; plan de retour arrière écrit |
| R14 | Documenter | Une fiche par besoin : le besoin, la solution, pourquoi ce choix |
| R15 | Traiter les demandes clients (support) | E-mail reçu → Case créé seul, avec accusé de réception ; type Question, Incident ou Facturation ; Incident non pris en charge sous 4 h → escaladé au responsable support |
| R16 | Réutiliser les bonnes réponses | Base de connaissances active ; 5 articles publiés ; un agent support retrouve un article et le joint à un Case |
