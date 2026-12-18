# Création d'un tableau de bord professionnel de suivi des projets IT Operations

## 1. Contexte et objectif

Je suis chef de projet IT Operations (ITO) chez Lefebvre Dalloz, au sein de la DSI.

Je pilote plusieurs projets d'infrastructure, de cybersécurité et des demandes provenant d'autres équipes.

Je souhaite créer un **rapport de suivi professionnel, moderne et interactif**, destiné principalement à mon tuteur.

Ce rapport doit lui permettre de comprendre rapidement :
- Les différents sujets que je pilote.
- Leur état d'avancement.
- Les travaux déjà réalisés.
- Les prochaines étapes.
- Les éventuels blocages et dépendances.
- Les liens vers les outils de suivi Jira et ServiceNow (SNOW).

**L'objectif principal est la lisibilité : en moins de 30 secondes, mon tuteur doit pouvoir identifier les sujets en cours, les projets qui avancent normalement et ceux qui nécessitent une attention particulière.**

Je ne veux pas d'une page surchargée d'informations.

Je souhaite une interface avec deux niveaux de lecture :
1. Une vue principale très synthétique.
2. Une vue détaillée accessible en cliquant sur chaque projet.

---

## 2. Technologies et livrable attendu

Créer une application web autonome utilisant :
- HTML5
- CSS3
- JavaScript vanilla

Le résultat doit être un fichier HTML unique, contenant le CSS et le JavaScript.

Aucune installation, aucun serveur et aucune dépendance externe ne doivent être nécessaires.

Je dois pouvoir ouvrir directement le fichier dans Microsoft Edge ou Google Chrome.

Le code doit être propre, structuré, commenté et facilement maintenable.

**Important : je veux un fichier HTML réellement fonctionnel et téléchargeable, pas simplement une maquette ou une description.**

---

## 3. Design général

Je souhaite une interface très professionnelle, inspirée des outils de pilotage de projets et des dashboards modernes.

### Direction artistique

- Design sobre, élégant et premium.
- Fond gris très clair.
- Cartes blanches.
- Bleu foncé comme couleur principale.
- Couleurs discrètes pour les différents statuts.
- Typographie moderne et lisible.
- Espacements généreux.
- Bordures fines.
- Coins légèrement arrondis.
- Icônes simples et cohérentes.
- Animations légères et fluides.

Éviter :
- Les couleurs trop vives.
- Les éléments décoratifs inutiles.
- Les gros blocs de texte.
- Les tableaux Excel classiques.
- Les interfaces surchargées.
- Les cartes disposées sur plusieurs colonnes.

Je souhaite un rendu digne d'un outil professionnel utilisé par une DSI.

---

## 4. Organisation générale de la page

Le tableau de bord doit comporter trois parties.

### Partie A : En-tête

Afficher :

**Rapport de suivi des projets et demandes IT Operations**

Sous-titre :
Suivi des activités, avancement et points d'attention.

Ajouter :
- La date de dernière mise à jour.
- Un bouton d'export PDF.
- Un bouton permettant d'ajouter un sujet.
- Un bouton d'export/import des données.

### Partie B : Indicateurs de synthèse

En haut de la page, afficher cinq indicateurs :

1. Nombre total de sujets suivis.
2. Nombre de sujets en cours.
3. Nombre de sujets terminés.
4. Nombre de sujets bloqués.
5. Nombre de sujets à démarrer.

Chaque indicateur doit être affiché dans une petite carte élégante.

Les valeurs doivent être calculées automatiquement à partir des données.

### Partie C : Liste des sujets

Séparer les sujets en deux grandes catégories :

**1. Projets ITO**

Projets internes pilotés dans le cadre des activités IT Operations.

**2. Demandes externes**

Demandes provenant d'autres équipes, nécessitant une intervention ou une coordination ITO.

Les deux catégories doivent utiliser exactement le même modèle visuel.

---

# 5. Élément le plus important : affichage des projets

Je veux que chaque sujet soit représenté par **un grand rectangle horizontal occupant toute la largeur disponible**.

Il faut impérativement respecter :

**UN PROJET = UNE LIGNE = UNE CARTE HORIZONTALE.**

Ne jamais afficher deux projets côte à côte sur ordinateur.

### Vue principale : carte fermée

Par défaut, les cartes doivent être repliées.

Chaque ligne doit afficher uniquement :

**1. Titre du projet**

Exemple : Mise en place d'un Bastion d'administration.

**2. Petite description**

Une phrase courte décrivant l'objectif du projet.

**3. Statut**

Un badge coloré :

- Gris : À démarrer
- Bleu : En cours
- Vert : Terminé
- Rouge : Bloqué
- Orange : En attente

**4. Barre de progression**

Une barre horizontale affichant visuellement l'avancement du projet.

Exemples :
- 25 %
- 50 %
- 75 %
- 100 %

Le pourcentage doit être affiché à côté de la barre.

**5. Prochaine étape**

Afficher une phrase très courte indiquant la prochaine action importante.

**6. Liens de suivi**

Ajouter des boutons discrets permettant d'ouvrir :
- Le ticket ou projet Jira.
- La demande ServiceNow
