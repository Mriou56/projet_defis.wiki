# Description
   
Notre projet, Friend Challenge, est une application Android sociale dans laquelle des amis réalisent des défis hebdomadaires, votent entre eux le week-end, et accumulent des scores visibles dans un classement.

Chaque semaine :
- Un défi est proposé à tous les utilisateurs.
- Chacun peut y participer avec des photos
- Le week-end, les amis votent pour les participations.
- Le dimanche soir, les scores sont calculés automatiquement.

Ce projet utilise :
- Jetpack Compose (Android)
- Firebase Authentication & Firestore
- Firebase Cloud Functions 

# Structure de l'application
- `app/friendchallenge/component` : Dossier avec des composables utilisables dans différentes interface pour fragmenter le code
- `app/friendchallenge/data` : Dossier permettant la récupération ou le stockage de données
- `app/friendchallenge/model` : Dossier rassemblant tous les modèles utilisé pour l'application
- `app/friendchallenge/navigation` : Dossier composé de tous les interfaces et composables nécessaires à la navigation au sein de l'application.
- `app/friendchallenge/screen` : Dossier composé de toutes les interfaces graphiques de notre application
- `app/friendchallenge/ui` : Dossier rassemblant les fichiers propre à l'identité visuelle de notre application
- `app/friendchallenge/utils` : Dossier rassemblant toutes les fonctions propres à l'utilisation de Firebase
- `app/friendchallenge/viewmodel` : Dossier rassemblant tous les modèles utilisé pour l'application



# Informations

- SDK min: 24
- Target SDK: 35
- Appareil cible: Téléphone 