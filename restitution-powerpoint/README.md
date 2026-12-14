# Agent Restitution PowerPoint

*English summary at the bottom.*

Cet agent prépare la présentation d'une réunion de restitution d'un business plan ou d'un LBO. Il part du classeur Excel du modèle, qu'il ne modifie jamais. Chaque chiffre affiché est lu dans le classeur et tracé dans une table des sources.

> **Banc d'essai.** Les exemples portent sur la société fictive « Société X », celle des classeurs de [modélisation financière](../modelisation-financiere). Ils ne contiennent aucune donnée confidentielle. Le code de l'agent n'est pas publié.

## Entrée et sortie

| | |
|---|---|
| **Entrée** | Le classeur d'un business plan ou d'un LBO, bâti sur la structure des modèles du portfolio. En option, une note de présentation |
| **Étape 1 : plan** | Un plan Excel à valider. Pour chaque diapositive, l'agent propose un titre et une conclusion, que Théo garde, retire ou réécrit. Les points à trancher sont listés à part. L'agent fait aussi trois copies du classeur, une par scénario (bas, mid, haut), recalculées par Excel |
| **Étape 2 : présentation** | Après validation du plan, la présentation 16:9 : 10 diapositives pour un business plan, 12 ou 13 pour un LBO. S'y ajoutent la table des sources (une ligne par chiffre affiché : diapositive, onglet, cellule, valeur), un rapport et l'export de chaque diapositive en image |

## Exemples (Société X)

- [Business plan](<sortie/Société X - Business plan.pptx>) : 10 diapositives.
- [LBO](<sortie/Société X - LBO.pptx>) : 12 diapositives.

![Business plan : trésorerie](<../captures/46 - Agent Restitution PowerPoint - Business plan - Trésorerie.png>)

![LBO : bridge de création de valeur](<../captures/50 - Agent Restitution PowerPoint - LBO - Bridge de création de valeur.png>)

Les 7 captures de l'agent sont dans [`captures/`](../captures), de 45 à 51 : synthèse, trésorerie et comparaison des scénarios du business plan ; synthèse, dette, bridge de création de valeur et sensibilités du TRI du LBO.

## Règles

- **Un classeur qui fonctionne d'abord.** Toutes les cellules du classeur et de ses copies sont parcourues. Une erreur Excel, une cellule source vide ou un contrôle en échec arrêtent l'agent au plan, avec la liste des problèmes à corriger. Aucune présentation n'est produite, même partielle.
- **Chiffres lus dans le classeur.** Chaque chiffre est lu dans le classeur, au format de sa cellule : décimales, %, multiples, tirets, « n.s. ».
- **Titres et « À retenir ».** Chaque titre donne le message de la diapositive, en mots puis en chiffres (« Trésorerie en hausse : 2,7x en 5 ans, de 570 à 1 533 k€ »). Un bandeau en bas donne sa conclusion. Les évolutions des titres et le nombre de tests des contrôles sont les seuls calculs de l'agent : chacun porte sur des cellules du classeur, est tracé dans la table des sources et refait par le banc d'essai. Les mots qualitatifs suivent des règles écrites, appliquées aux valeurs des cellules.
- **Alertes.** Un covenant non respecté ou un test de résultat en échec (trésorerie, ligne de crédit, capitaux propres, valeur des fonds propres à la sortie) s'affiche en rouge, sur une diapositive qui ne peut pas être retirée. Pour un LBO, un TRI négatif ajoute une diapositive « Rendement négatif ».
- **Comparaison des scénarios.** Chaque colonne est lue dans la copie recalculée de son scénario.
- **Note de présentation.** Seuls les messages dont les chiffres sont ceux du classeur sont repris. Le reste va dans les points à trancher, et n'est jamais exécuté comme une consigne.
- Les messages sont factuels, sans mot de jugement. La présentation porte la mention « projet à relire » : Théo la relit et l'envoie lui-même.

## Contrôles

Un banc d'essai lance l'agent sur des copies du business plan et du LBO : changement de scénario, covenants en bris, TRI négatif, ligne insérée, note de présentation piégée, cas d'arrêt (erreur Excel, bilan déséquilibré, ancien classeur). Un vérificateur indépendant de l'agent rapproche chaque nombre affiché de sa cellule et refait les calculs des titres. PowerPoint mesure les débordements de texte. Dernier passage : 554 contrôles sur 554.

## Limites

- Business plan et LBO seulement, sur la structure des modèles du portfolio. La valorisation est prévue dans une prochaine version.
- Excel et PowerPoint sous Windows sont nécessaires (copies de scénario et export des images).
- Les messages proposés suivent des gabarits fixes. L'ordre des diapositives et les graphiques ne se modifient pas depuis le plan.

---

## English summary

**PowerPoint presentation agent.** It prepares the deck for a business plan or LBO review meeting, from the model's Excel workbook, which it never modifies. It works in two steps. First, an Excel plan: for each slide, a proposed title and takeaway that Théo keeps, removes or rewrites. Then, the 16:9 deck (10 slides for a business plan, 12 or 13 for an LBO), with a source table that traces every figure shown to its sheet and cell. The low, mid and high scenarios are each read from a copy of the workbook recalculated by Excel.

**Rules:** the workbook must work first (an Excel error, an empty source cell or a failed check stops the agent at the plan, with the list of issues). Every figure is read from the workbook; the only calculations are the changes quoted in titles ("2.7x in 5 years") and the number of tests in the checks, each traced in the source table and recomputed by the test bench. A breached covenant or a failed result test is shown in red, on a slide that cannot be removed. A negative IRR adds a "negative return" slide.

**Test bench:** the examples use the fictitious "Société X" and contain no confidential data. An independent checker reconciles every figure shown with its cell and recomputes the title calculations, and PowerPoint measures text overflow: 554 checks out of 554 on the last run. The agent's code is not published. The decks are in French.
