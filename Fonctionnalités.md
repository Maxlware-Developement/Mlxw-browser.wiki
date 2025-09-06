# Fonctionnalités

Mxlw Browser est conçu pour offrir une expérience de navigation simple, moderne et personnalisable, tout en restant léger et libre.

---

## 1. Interface multi-onglets

- Système d'onglets avec :
  - Titre dynamique basé sur le site visité
  - Favicon automatiquement récupéré
  - Fermeture d’un onglet à l’unité
- Ajout d’un nouvel onglet à tout moment
- Gestion de l’onglet actif

---

## 2. Barre de recherche intelligente

- Fonctionne comme une barre d’adresse classique
- Si le texte contient un **URL**, l’iframe le charge directement
- Sinon, la recherche est redirigée vers **Google**
- Prévue pour être rendue configurable (moteur de recherche modifiable dans les paramètres)

---

## 3. Page d’accueil personnalisée

- Chargée par défaut au démarrage
- Présente :
  - Une zone de recherche
- Peut être personnalisée via le code source (`renderer/home.html`)

---

## 4. Redimensionnement fluide

- L'`iframe` (navigateur principal) s'adapte à la taille de la fenêtre
- Compatible avec les redimensionnements manuels (agrandissement, réduction, déplacement)

---

## 5. Comportement sécurisé

- Les liens qui utilisent `target="_blank"` ne s'ouvrent **pas dans une nouvelle fenêtre Electron** (évite les pop-ups non voulus)
- Tout est chargé dans l’onglet actuel
- Protection simple contre certaines fenêtres d’attaque type phishing popup

---

## 6. Build multi-plateforme

- Support natif de :
  - Windows (`.exe`, `.nsis`)
  - macOS (`.dmg`)
  - Linux (`.AppImage`, `.deb`, `.tar.gz`)
- Compatible avec les outils de packaging comme `electron-builder`

---

## 7. Architecture modulaire

- Fichier `settings.json` pour stocker les préférences
- Architecture séparée :
  - `main.js` : logique Electron
  - `preload.js` : sécurisation des accès
  - `renderer/` : interface HTML/CSS/JS

---

## 8. Projet libre et extensible

- Licence : **Mozilla Public License 2.0**
- Code source modifiable sans limitation
- Conçu pour être forké, adapté ou intégré à d'autres projets

---

## À venir (Roadmap)

- Synchronisation des onglets
- Favoris / historique
- Gestion des extensions
- Moteurs de recherche alternatifs (Qwant, DuckDuckGo, Brave)
- Intégration d’un bloqueur de pub léger
- Interface à onglets animée en Bento Style

---

Pour plus de détails techniques, consultez la page [Développement](./Developpement) ou [Paramètres](./Parametres).
