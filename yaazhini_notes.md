# Notes d'analyse Yaazhini

## Analyse du Manifeste
L'analyse statique du `AndroidManifest.xml` révèle des configurations critiques :
- Attribut `android:allowBackup="true"`, permettant l'extraction de données via ADB.
- Activités explicitement marquées comme `exported="true"`, exposant des composants internes.

## Composants exposés
- **Activités :** Liste des activités exposées incluant `PostLogin`, `DoTransfer`, `ViewStatement`.
- **Receivers :** `MyBroadCastReceiver` est marqué comme `exported="true"`, ce qui constitue un point d'entrée pour des applications tierces.