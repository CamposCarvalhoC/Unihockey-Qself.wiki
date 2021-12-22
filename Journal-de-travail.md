# Journal de travail

### 10 novembre 2021

* Création d'un github.
* Description du projet.
* Définition des premier objectifs.
* Relecture des travaux pratiques.

### 17 novembre 2021
* Sauvegarde des données.
* Lecture des données.
* Ajout des marqueurs pour les passe/tirs.
* Affichage des données avec marqueurs.
* Concaténation des données tirs et passe avec marqueurs.

Discussion avec l'enseignant : 
Récupérer la taille maximale d'un événement (passe/tir). Puis regarder bloc par bloc les features extraites (range max-min, quartiles, etc..).
Regarder si nécessaire une superposition (par ex: de 50% de la taille) des blocs. 

Prochaine étape:
Diviser bloc par bloc (par rapport à la taille maximale de tous les marqueurs) et décider si c'est une passe, un tir ou rien.

### 24 novembre 2021
* Création des blocs sur le data.
* Récupération de la *window size* (avec la taille maximale des blocs possédant un événement)
* Norme du vecteur puis extraction des features.
* Affichage des marqueurs par rapport aux blocs.
* Affichage des blox plots.

#### Application web
* Installation Flask.
* Tests avec librairie graphique plotly.

Le résultat des blox plots nous dit que la médiane ne semble pas être une bonne feature mais plutôt le max.

Prochaine étape:
Créer et tester un premier modèle machine learning pour la classification des blocs. Avec les features suivantes:
* Max
* Std

### 01 décembre 2021

* Création d'une première classification avec `LogisticRegression`.
* Recherche de nouvelles features (range, quantiles, max, etc..).
* Affichage des features (2D et 3D).
* Concaténation des données pour avoir plus d'échantillons pour la classifcation.
* Suite et tests avec des classifieurs.
* Duplication des données tirs et passes pour les classifeurs (avec bruit).

### 08 décembre 2021

* Lecture des fichiers de données en mouvement.
* Correction des marqueurs.
* Ajout des marqueurs.
* Affichage des données en mouvement.
* Première classification des données en mouvement
* Compte nombre passes et tirs

#### Application web
* Affichage des données temporelles.
* Préparation des labels pour les comptes.

Prochaine étape:
* Ajouter des marqueurs pour les fichiers restants.
* Continuer la classification (avec d'autres classifieurs).
* Faire de la `cross-validation`.
* AppWeb : Terminer l'affichage du nombre de passes et tirs (histogramme).

Idée : Essayer un modèle `autoencoder` sous forme d'anomaly detection pour entraîner sur des données sans mouvement. Donc il détectera une anomalie lors d'une passe ou un tir. Ensuite il faudra ajouter un autre modèle (Neural network ou classifieur simple) pour déterminer entre passe et tir.

### 15 décembre 2021

* Clean code avec classe utilitaire.
* Réflexion sur les étapes futures.
* Préparation des données pour le réseau de neuronne CNN.
* Début du réseau de neuronne CNN

Prochaine étape:
* Finaliser le réseau de neuronne CNN.
* Tester le réseau de neuronne CNN.
* Essayer d'autres NN


### 22 décembre 2021

* Finalisation d'un premier modèle CNN.
* Tests sur le modèle.
  * Over-fitting au niveau des données de *train*.
  * Mauvais fonctionnement avec les données de *test*.
  * `class_weights` : Modifie le poids pour l'équilibrage des classes mais ne marche pas super car donne trop d'importance à la classe (prédiction sur une seule classe par la suite).

Prochaines étapes:
* Modifier le Neural Network avec `keras-tuner`.
* Labéliser d'autres données avec les marqueurs.