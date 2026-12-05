# ArriveCV

ArriveCV est un outil web qui aide les personnes immigrées à adapter
leur CV au pays où elles cherchent du travail et à trouver des offres
d'emploi.

🔗 **Site en production :** [arrivecv.com](https://arrivecv.com)

## Le problème

Quand on arrive dans un nouveau pays, notre CV n'est souvent pas adapté :
le format, les informations attendues et les règles changent d'un pays
à l'autre. Beaucoup de candidatures sont rejetées par les filtres
automatiques (ATS) avant même d'être lues. Je l'ai vécu moi-même en
arrivant en Suisse.

## La solution

- **Analyse du CV** : l'utilisateur envoie son CV, choisit le pays
  et l'IA vérifie s'il correspond aux attentes de ce pays.
- **CV et lettre de motivation adaptés** : générés à partir du CV
  et de l'offre visée, téléchargeables en PDF.
- **Recherche d'offres** : offres actives par pays, via plusieurs
  API d'emploi. ⚠️
- **Simulateur d'entretien** : préparation par métier. ⚠️

Pays disponibles : Espagne, Suisse et France. ⚠️

## Stack technique

PHP, MySQL, JavaScript/CSS vanilla, API d'IA (Groq, avec Cerebras
en secours), API d'emploi (Adzuna, Jooble, Careerjet…) ⚠️,
notifications push ⚠️, hébergement Hostinger.

## Mon rôle

**Conception du produit**
- J'ai eu l'idée à partir de ma propre expérience de recherche
  d'emploi en Suisse.
- J'ai défini le parcours utilisateur : envoyer son CV, choisir le pays,
  obtenir un CV adapté.
- J'ai choisi de viser toutes les personnes immigrées, pas seulement
  les hispanophones, et une interface simple, sans surcharge visuelle.

**Déploiement et intégrations**
- J'ai mis en ligne le site sur Hostinger avec son nom de domaine.
- J'ai créé les comptes et configuré les API d'IA et d'emploi. ⚠️
- J'ai prévu une IA de secours pour que le service continue
  si la première ne répond pas.

**Validation**
- Je mesure l'utilisation réelle avant d'ajouter de nouvelles
  fonctionnalités. ⚠️
- Je fais la promotion du projet dans des groupes en ligne.

## Utilisation de l'IA

J'ai utilisé l'IA pour écrire une grande partie du code. J'ai défini
les fonctionnalités, testé chaque version et pris les décisions
sur le produit.

## Captures d'écran

![Page d'accueil](accueil.png)
![Choix du pays](pays.png)
![Résultat de l'analyse](resultat.png)

## Statut

Version 1 en production sur arrivecv.com, en cours d'amélioration.
Code source privé, disponible sur demande.
