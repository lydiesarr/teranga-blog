# Teranga Blog — vérification de ton ZIP

## Ce qui a été fait ici

- Seul `src/index.css` a été remplacé : logo à taille adaptée, navigation, cartes, recherche, formulaires et présentation mobile.
- Ton code React est conservé sans correction ni ajout.
- Le ZIP livré exclut les dossiers Git, les dépendances installées et les résultats de compilation. Garde ton dépôt Git original pour le rendu.
- Ce projet n'est pas encore conforme à toutes les consignes ; ne le présente pas comme terminé.

## Les deux blocages prioritaires

1. **Fiche auteur — `src/pages/Auteur.jsx`** : `id` est utilisé dans les requêtes et les dépendances, mais n'est jamais défini. La visite de `/auteurs/1` provoque une erreur. Relis le chapitre 5 sur la lecture des paramètres d'URL ; compare avec ce que tu as déjà fait dans ta page Article.
2. **Commentaires — `src/components/ListeCommentaires.jsx`** : le retour à la ligne immédiatement après `return` déclenche l'insertion automatique d'un point-virgule en JavaScript. Le composant ne renvoie donc pas la liste. Relis les retours JSX sur plusieurs lignes au chapitre 1 et la façon dont tes autres composants renvoient leur contenu.

## Exigences encore à terminer

- **Liens vers les détails** : les cartes d'articles et la liste des auteurs n'ont pas de lien pour ouvrir leurs fiches. Les adresses existent, mais on ne peut pas y accéder en cliquant sur ces listes. Chapitre 5 : Link et paramètres d'URL.
- **Accueil et données distantes** : l'accueil utilise encore `articlesDeTest` au lieu de charger les derniers articles depuis l'API. Chapitre 4 : chargement, succès, erreur et nettoyage.
- **Favoris sans requête** : la page Favoris refait une requête, contrairement au parcours demandé. Le layout ne conserve que les identifiants ; réfléchis aux données nécessaires pour afficher un titre sans requête. Chapitres 2 et 5 : remontée de l'état et partage entre routes.
- **Tous les articles favoris** : la requête de la page Favoris ne récupère que les 12 premiers articles ; un favori d'un auteur en dehors de cette liste ne serait pas retrouvé.
- **Favoris depuis une fiche auteur** : la liste reçoit un tableau vide et une fonction qui ne fait rien ; les boutons ne modifient donc pas les favoris partagés.
- **Compteur dans la navigation** : le compteur existe sur l'accueil, mais pas dans la barre de navigation comme demandé.
- **README** : il décrit encore le projet de départ. Mets-le à jour avec les instructions de lancement, ce qui fonctionne, ce qui manque, ton niveau visé et ton lien en ligne si demandé.
- **Journal** : ajoute honnêtement les échanges d'aide hors CSS dans `JOURNAL.md` (date, question, ce que tu as retenu, ce que tu as écrit toi-même). Le CSS seul n'a pas à y figurer. Aucun journal fictif n'a été créé pour toi.
- **Livraison** : les consignes demandent ton dépôt GitHub personnel, et une adresse en ligne pour les niveaux Argent et Or. Le ZIP seul ne remplace pas ces liens.
- Les pages Connexion et MonEspace ne sont pas reliées au routeur ; elles sont facultatives (Or). Termine d'abord les exigences de base.

## Ordre conseillé avant demain

1. Corriger toi-même les deux blocages ci-dessus.
2. Ajouter l'accès aux fiches depuis les listes.
3. Vérifier la recherche et le partage des favoris pendant la navigation.
4. Terminer l'accueil et la page Favoris selon les consignes.
5. Compléter honnêtement README et JOURNAL, puis vérifier les modalités de remise.

## Vérifications à effectuer toi-même

- Installation : `npm ci`, puis lancement : `npm run dev`.
- Compilation : `npm run build`.
- Tester `/`, `/articles`, `/articles/3`, `/auteurs`, `/auteurs/1`, `/favoris` et une adresse inconnue.
- Ajouter un favori, naviguer vers Favoris, puis le retirer.
- Chercher un titre puis effacer la recherche.
- Tester un nom vide, un message trop court, puis un commentaire valide ; vérifier qu'il apparaît.
- Couper le réseau pour tester les erreurs et essayer `/articles/999`.
- Tester un rechargement direct sur `/articles/3` après la mise en ligne.

## Résultats de la vérification effectuée

- `npm ci --ignore-scripts` a réussi ; `npm run build` a réussi.
- La recherche réduit bien la liste à zéro pour un titre inexistant et restaure les cartes après effacement.
- L'ajout d'un favori fait passer le compteur de l'accueil à 1 ; la page Favoris affiche un article après navigation.
- Attention : l'accueil affiche les titres des données de test, tandis que Favoris affiche les titres de l'API pour les mêmes identifiants ; ce ne sont donc pas les mêmes textes.
- `/articles/3` affiche bien le texte distant et le formulaire.
- La validation refuse un formulaire vide, mais un commentaire valide ne devient pas visible : la liste de commentaires n'est pas rendue.
- `/auteurs/1` affiche l'erreur `id is not defined`, confirmant le blocage identifié.
- Le CSS a été inspecté visuellement sur ordinateur et téléphone de 390 pixels : logo, navigation, cartes et formulaire restent lisibles, sans débordement horizontal constaté sur l'accueil.
- Aucun blocage React n'a été corrigé automatiquement. Les autres cas de la liste précédente restent à vérifier après tes corrections.