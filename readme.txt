# Cross-Platform Backdoor & Security Audit

## Présentation

Projet d'audit de sécurité destiné à rechercher les signes possibles de compromission, d'accès non autorisé et de mécanismes de persistance sur trois systèmes d'exploitation :

- Linux (Fedora)
- Windows
- macOS

L'objectif est d'identifier les configurations suspectes, les accès distants non autorisés et les éventuelles portes dérobées (*backdoors*).

## Objectifs de l'audit

L'audit repose sur six axes principaux :

1. **Comptes utilisateurs et privilèges**
   - Détection des comptes inconnus.
   - Vérification des droits administrateur.
   - Contrôle des groupes et permissions.

2. **Démarrage automatique et persistance**
   - Services au démarrage.
   - Tâches planifiées.
   - Scripts et programmes lancés automatiquement.

3. **Connexions et accès distants**
   - SSH, RDP, VNC et autres outils de contrôle distant.
   - Connexions réseau actives.
   - Services d'écoute.

4. **Services et processus**
   - Identification des processus inconnus.
   - Vérification des services actifs.
   - Recherche d'exécutables suspects.

5. **Journaux et événements de sécurité**
   - Historique des connexions.
   - Élévations de privilèges.
   - Création et modification de comptes.
   - Événements système inhabituels.

6. **Intégrité et détection**
   - Recherche de logiciels malveillants.
   - Vérification de l'intégrité des fichiers système.
   - Détection de mécanismes de persistance.

## État initial — Fedora

Premières vérifications réalisées :

- Comptes détectés : `vanschoor` et `labtech` (compte de laboratoire).
- Groupe `wheel` : seul `vanschoor` est listé.
- Sessions observées : sessions locales.
- Serveur SSH : inactif et désactivé.
- Connexions réseau : connexions Firefox et services système observés.

Ces observations sont préliminaires et ne constituent pas une certification d'absence de compromission.

## Méthodologie

- Commencer par des commandes d'inspection en lecture seule.
- Collecter les résultats et les journaux.
- Identifier les éléments inconnus.
- Vérifier leur origine avant toute intervention.
- Éviter les suppressions ou modifications prématurées.
- Documenter chaque contrôle et ses résultats.

## Feuille de route

- [x] Premiers contrôles des comptes Fedora.
- [x] Vérification du groupe administrateur.
- [x] Vérification des sessions locales.
- [x] Vérification du service SSH.
- [ ] Audit approfondi de Fedora.
- [ ] Audit de Windows.
- [ ] Audit de macOS.
- [ ] Rapport final et recommandations.

## Avertissement

Un processus, un service ou une connexion inconnue ne constitue pas automatiquement une preuve de piratage. Les résultats doivent être analysés dans leur contexte.

Ce projet est un outil d'investigation et de prévention. Il ne garantit pas la détection de toutes les portes dérobées.

## Licence

À définir.
