# DSP – Dimensionnement Solaire Photovoltaïque

Plateforme web de dimensionnement de systèmes solaires photovoltaïques (autonomes, hybrides ou raccordés au réseau), adaptée au contexte du Sénégal et de l'Afrique de l'Ouest.

**Utiliser la plateforme :** ouvrez la version en ligne publiée avec GitHub Pages. L'accès est protégé par un code, fourni par l'auteur aux personnes autorisées ; la plateforme est chiffrée et ne peut pas être utilisée ni lue sans ce code.

![Page d'accueil](captures/accueil.jpg)

## Installer l'application

DSP s'installe comme une application, avec son icône, et fonctionne ensuite hors connexion :

- **Android (Chrome)** : ouvrez le lien, puis menu ⋮ → **Installer l'application** (ou « Ajouter à l'écran d'accueil »).
- **iPhone / iPad (Safari)** : ouvrez le lien, bouton **Partager** → **Sur l'écran d'accueil**.
- **Ordinateur (Chrome ou Edge)** : bouton **Installer l'application** dans la barre de la plateforme, ou icône d'installation dans la barre d'adresse.

## Fonctionnalités

- **Site et ensoleillement** : profils estimés par zone climatique, import des données PVGIS ou NASA POWER.
- **Bilan de consommation** : appareils, puissances, horaires, mois d'utilisation.
- **Équipements** : technologies de modules (PERC, TOPCon, bifacial, HJT, CdTe…), batteries lithium ou plomb, parcs 48 V ou haute tension, onduleurs.
- **Dimensionnement** : champ, câblage des chaînes (IEC 62548), batterie, onduleur, câbles et protections, avec le détail des formules.
- **Simulation des 8 760 heures** : production, état de charge de la batterie, énergie prise au réseau, durée de vie de la batterie. Chaque appareil a ses heures, ses mois et ses jours de la semaine d'utilisation ; le rendement de l'onduleur varie avec la charge (courbe comme dans PVsyst).
- **Budget et rentabilité** : prix du marché de Dakar, grille tarifaire Senelec (CRSE 2026), retour sur investissement, coût actualisé du kWh.
- **Champ en 3D**, analyse multicritère, graphiques et rapports PDF ou Word.
- Interface en français et en anglais.

![Résultats du dimensionnement](captures/resultats.jpg)

## Validation

Le modèle de production a été comparé à PVsyst sur trois projets réels d'Afrique de l'Ouest (Gorgo, Santiou Dara et Guéda Thiam) : l'écart sur la production annuelle reste compris entre 0,5 et 2 %.

## Exemple

Le dossier `exemples/` contient le projet de la chambre froide de 20 t de Yène (groupe CO₂ bi-étagé, champ bifacial de 37,1 kWc, batterie de 81,9 kWh sous 409,6 V). Ouvrez-le depuis l'onglet **Projets → Importer un fichier**.

![Simulation heure par heure](captures/production.jpg)

## Fonctionnement technique

Application en un seul fichier HTML/JavaScript, sans serveur : tous les calculs se font dans le navigateur. Le fichier publié est chiffré (AES-256-GCM, clé dérivée du code d'accès par PBKDF2) et n'est déchiffré que dans le navigateur de la personne qui saisit le bon code. Les bibliothèques (Chart.js, three.js) et les polices sont chargées depuis des CDN publics ; une connexion internet est donc nécessaire au premier chargement.

## Licence

Copyright © 2026 Papa Touty Traoré. Tous droits réservés : voir le fichier `LICENSE`. Toute copie, modification ou redistribution demande l'autorisation écrite de l'auteur.

## Auteur

Papa Touty Traoré – plateforme développée dans le cadre d'un mémoire de master sur le dimensionnement solaire d'une chambre froide à Yène (Sénégal), 2026.
