# WEB-AUDIT-001 — Professional Portfolio Audit

## 1. Informations générales

| Paramètre | Information |
|---|---|
| Référence | WEB-AUDIT-001 |
| Auteur | Olivier Eshiki |
| Date de validation | 2 décembre 2026 |
| Durée de la dernière séance | 3 h 30 |
| Environnement | Windows 11 |
| Hébergement | GitHub Pages |
| Versionnement | Git / GitHub |
| Commit de publication | 4c1f542 |
| Statut | Publié — validation fonctionnelle finale à compléter |

## 2. Objectifs

- Actualiser le portfolio en fonction de mon orientation professionnelle dans le domaine informatique.
- Valoriser mes compétences en support informatique, systèmes, réseaux et télécommunications.
- Présenter mes laboratoires techniques et mon travail de diplôme ES.
- Améliorer la qualité, la sécurité, l'accessibilité et les performances du site.
- Valider le déploiement en production.

## 3. Outils et technologies

- Visual Studio Code
- PowerShell
- Git et GitHub
- GitHub Pages
- HTML5 et CSS3
- Bootstrap 5.3.8
- Bootstrap Icons 1.11.3
- Chrome DevTools
- Lighthouse
- Live Server
- Formspree
- SHA-384 et Subresource Integrity (SRI)

## 4. Travaux réalisés

### 4.1. Actualisation du portfolio

- Actualisation de la présentation professionnelle.
- Réorganisation des compétences techniques.
- Classification des projets en trois catégories :
  - Réseaux, systèmes et télécommunications.
  - Microsoft 365 et Microsoft Entra ID.
  - Développement Web.
- Intégration du LAB-001 Infrastructure IT.
- Intégration du LAB-002 TCP/IP and IPv4 Fundamentals.
- Création d'une page dédiée au travail de diplôme ES.
- Création d'un schéma logique de l'architecture réseau multisite.

### 4.2. Qualité et accessibilité

- Vérification des liens internes et externes.
- Vérification de l'affichage responsive.
- Correction des problèmes de contraste.
- Correction des proportions d'une image.
- Création d'une feuille de style personnalisée.
- Création d'un favicon SVG.
- Amélioration des métadonnées HTML.

### 4.3. Sécurité et confidentialité

- Recherche de fichiers et de données potentiellement sensibles.
- Vérification des captures Microsoft Entra ID.
- Renforcement de l'anonymisation d'une capture d'écran.
- Exclusion du rapport original de diplôme contenant des informations potentiellement confidentielles.
- Calcul des empreintes cryptographiques SHA-384.
- Intégration de neuf déclarations SRI.
- Ajout d'une protection antispam de type Honeypot.
- Vérification fonctionnelle du formulaire de contact.
- Renforcement des règles du fichier .gitignore.
- Analyse ciblée de l'historique Git.

## 5. Résultats des tests

### 5.1. Lighthouse

| Critère | Local | Production |
|---|---:|---:|
| Performance | 100/100 | 100/100 |
| Accessibilité | 100/100 | 100/100 |
| Bonnes pratiques | 100/100 | 100/100 |
| SEO | 100/100 | 100/100 |

Les résultats concernent la page principale du portfolio.

### 5.2. Contrôles techniques

| Contrôle | Résultat |
|---|---|
| Liens internes testés localement | 22/22 |
| Ressources HTTP accessibles en production | 10/10 |
| Déclarations SRI | 9 |
| Tests fonctionnels du formulaire en local | 7/7 |
| Commits historiques analysés | 13 |
| Motifs sensibles détectés | 0 |
| Erreurs de recherche Git | 0 |
| Nouvelles règles d'exclusion testées | 8/8 |
| Synchronisation Git | 0/0 |

## 6. Incidents et corrections

| Référence | Anomalie | Action |
|---|---|---|
| AUD-001 | Fichiers de laboratoire présents dans le mauvais dépôt | Comparaison et déplacement vers une sauvegarde |
| AUD-002 | Contrastes insuffisants | Correction CSS |
| AUD-003 | Proportions incorrectes d'une image | Correction CSS |
| AUD-004 | Favicon absent | Création et intégration SVG |
| AUD-005 | Absence de protection SRI | Intégration des empreintes SHA-384 |
| AUD-006 | Masquage partiel d'un identifiant | Renforcement de l'anonymisation |
| AUD-007 | Erreur HTTP lors du contrôle d'une image | Nouveau test HTTP 200 et vérification visuelle |

La cause initiale de l'anomalie AUD-007 n'a pas été déterminée. Aucune modification du code n'a été nécessaire.

## 7. Publication GitHub

- Branche : main
- Commit : 4c1f542
- Fichiers modifiés ou ajoutés : 9
- Insertions : 1 948
- Suppressions : 167
- Push : réussi
- Synchronisation locale et distante : confirmée
- Répertoire de travail après publication : propre

## 8. Compétences mises en pratique

- Diagnostic et résolution d'incidents.
- Utilisation de PowerShell.
- Gestion de versions Git.
- Sécurité des dépendances externes.
- Hachage cryptographique.
- Protection des données.
- Tests fonctionnels et assurance qualité.
- Déploiement en production.
- Documentation technique.

## 9. Limites et améliorations futures

- Les scores Lighthouse ne constituent pas une certification exhaustive d'accessibilité ou de sécurité.
- La recherche de secrets repose sur des motifs ciblés.
- Les empreintes SRI doivent être actualisées lors des mises à jour des dépendances.
- L'empreinte Bootstrap Icons a été calculée localement, sans comparaison avec une empreinte officielle indépendante.
- Les derniers contrôles fonctionnels en production restent à confirmer.
- Des audits périodiques permettront de maintenir la qualité du portfolio.

## 10. Conclusion

Cet audit a permis d'améliorer la présentation professionnelle, la qualité technique et la sécurité du portfolio.

Les modifications ont été publiées avec succès sur GitHub Pages. Les résultats Lighthouse obtenus en environnement local et en production atteignent 100/100 dans les quatre catégories évaluées.

Ce projet constitue une mise en pratique des compétences nécessaires à la maintenance, à la sécurisation, au diagnostic et au déploiement d'un service informatique.

## 11. Références

- Portfolio : https://oliviereshiki.github.io/
- Dépôt GitHub : https://github.com/oliviereshiki/oliviereshiki.github.io
- Laboratoires IT : https://github.com/oliviereshiki/IT-Infrastructure-Telecom-Labs
- Commit : https://github.com/oliviereshiki/oliviereshiki.github.io/commit/4c1f542