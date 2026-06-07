# Analyse de posture et exposition d'applications mobiles — Mobile Security

## Résumé exécutif
Ce laboratoire porte sur l'analyse de sécurité défensive de l'application Android **InsecureBankv2**, une application intentionnellement vulnérable développée par l'OWASP. L'objectif principal de ce projet est de réaliser une analyse de posture complète (statique et externe) afin de déceler les expositions critiques (composants exportés, trafic réseau non sécurisé, données stockées en clair).

Nous avons combiné deux approches d'audit :
1. **Analyse de posture externe** avec la plateforme BeVigil (CloudSEK) pour identifier des assets exposés.
2. **Analyse statique locale** avec l'outil Yaazhini pour auditer le manifeste et le code binaire.

---

## 1. Environnement de travail et Cible
Le périmètre de l'audit a été strictement défini et respecté.

![Périmètre d'analyse](screenshots/scope.png)

| Paramètre | Valeur |
| :--- | :--- |
| **Cible** | InsecureBankv2.apk |
| **Périmètre** | Audit pédagogique, sans tests intrusifs |
| **Analyste** | Hiba Sidinou |

---

## 2. Analyse de Posture Externe — BeVigil
La plateforme BeVigil a permis d'extraire les métadonnées et d'évaluer le risque global.

### 2.1 Évaluation du score
Le rapport de scan confirme une note de 7.4 (Average), soulignant des vulnérabilités critiques.

![Statut du rapport](screenshots/rapport_BeVigil.png)
![Score de sécurité](screenshots/security_score.png)

### 2.2 Découvertes majeures
L'analyse a révélé plusieurs vecteurs d'attaque :
* **Assets exposés :** Identification de chemins et endpoints sensibles (CWE-200).
  ![Assets](screenshots/assets_BeVigil.jpg)
* **Manifeste :** Activités exportées non sécurisées (CWE-926).
  ![Manifest Scanner](screenshots/manifest_scanner_BeVigil.png)
* **Secrets et Protections :** Détection de chaînes sensibles et mécanismes Anti-VM.
  ![APKiD](screenshots/apkid_BeVigil.png)
  ![Strings](screenshots/strings_BeVigil.png)

---

## 3. Analyse Statique Interne — Yaazhini
L'audit local a permis de confirmer les failles structurelles de l'application.

### 3.1 Inventaire des vulnérabilités
Le scanner a identifié de nombreuses communications non sécurisées et des failles d'implémentation.

![Résumé Yaazhini](screenshots/yaazhini_apk_scanner.png)

### 3.2 Analyse du Manifeste
L'inspection du `AndroidManifest.xml` révèle l'activation des sauvegardes (`allowBackup="true"`) et des composants exportés risqués.

![Manifeste XML](screenshots/android_manifest_scan.jpg)
![Liste des activités](screenshots/activities_yaazhini.png)

---

## 4. Triage, Normalisation et Mapping OWASP
Les vulnérabilités ont été consolidées dans `03-triage/triage.csv` et mappées selon le standard OWASP MASVS.

| ID | Composant | Vulnérabilité | Sévérité | Recommandation |
| :--- | :--- | :--- | :--- | :--- |
| V1 | SharedPreferences | Données en clair | Élevée | Utiliser EncryptedSharedPreferences |
| V2 | Activités | Exportation non protégée | Élevée | Mettre `exported="false"` |
| V3 | Client Réseau | HTTP en clair | Élevée | Forcer HTTPS / TLS |
| V4 | Manifeste | `allowBackup` activé | Moyenne | Mettre `allowBackup="false"` |
| V5 | Logs | Fuites d'infos sensibles | Moyenne | Supprimer les logs en production |

---

## 5. Recommandations et Remédiations
Pour sécuriser cette application, les actions suivantes sont préconisées :
1. **Durcissement des données :** Implémenter le chiffrement matériel pour le stockage local.
2. **Cloisonnement IPC :** Restreindre l'exportation des activités aux composants strictement nécessaires.
3. **Sécurité réseau :** Déployer un `network_security_config.xml` interdisant le trafic en clair.
4. **Obfuscation :** Utiliser R8/ProGuard pour supprimer les fuites d'informations (logs) lors de la compilation.
