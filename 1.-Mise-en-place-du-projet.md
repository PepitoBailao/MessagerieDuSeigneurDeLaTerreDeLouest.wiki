# 1.1 Prérequis

    1. Installation d'Android Studio
    2. Création d'une base de donnée Firebase

# 1.2 Configuration de Firebase

Nous avons suivi les étapes suivantes : 
    1. Créer un projet Firebase sur la console Firebase.
    2. Ajouter une application Android en renseignant le nom du package (ex. app.java.messagerietkp).
    3. Télécharger le fichier google-services.json.
    4. Placer ce fichier dans le dossier app/ du projet.
    5. Ajouter les dépendances Firebase suivantes dans build.gradle :

dependencies {
    implementation platform('com.google.firebase:firebase-bom:33.7.0')
    implementation 'com.google.firebase:firebase-auth'
    implementation 'com.google.firebase:firebase-database'
}
