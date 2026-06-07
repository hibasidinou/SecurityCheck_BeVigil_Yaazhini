# Notes d'analyse BeVigil

## Analyse globale
L'application InsecureBankv2 a été scannée avec succès. Le score de sécurité attribué est de **7.4 (Average)**.
![Rapport BeVigil](rapport_BeVigil_2.png)
![Score de sécurité](security_score_2.png)

## Findings
- **Assets exposés :** Plusieurs chemins de fichiers, URLs et endpoints API détectés, présentant un risque de divulgation d'informations (CWE-200).
- **Manifeste :** L'outil a identifié des activités exportées (CWE-926) qui pourraient permettre un accès non autorisé.
- **Sécurité du code :** 
    - Détection de secrets codés en dur dans les chaînes de caractères.
    - Identification de mécanismes anti-VM basés sur des vérifications de modèle de build.