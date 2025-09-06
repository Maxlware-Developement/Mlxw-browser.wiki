# Installation

Cette page vous guide pour installer et lancer **Mxlw Browser** sur les principaux systèmes d’exploitation.  
Le navigateur peut être exécuté directement en mode développeur ou via des fichiers générés (`.exe`, `.dmg`, `.AppImage`, etc.).

---

## Téléchargement

Des versions précompilées seront disponibles prochainement sur la page [Releases GitHub](https://github.com/Maxlware-Developement/Mlxw-browser/releases).

---

## Lancer depuis le code source (mode développeur)

### 1. Prérequis

- [Node.js](https://nodejs.org/) (version 18 ou plus recommandée)
- `npm` (inclus avec Node.js)
- Git (facultatif mais recommandé)

### 2. Cloner le projet

```bash
git clone https://github.com/Maxlware-Developement/Mlxw-browser.git
cd Mlxw-browser
```

### 3. Installer les dépendances
```bash
npm install
```

### 4. Lancer le navigateur
```bash
npm start
```

## Problèmes fréquents
<html>
<body>
<!--StartFragment--><html><head></head><body>
Erreur | Solution
-- | --
ERR_FILE_NOT_FOUND | Vérifiez que home.html est bien présent dans renderer/
electron: not found | Réinstallez avec npm install
App non signée sur macOS | Ouvrez avec clic droit > "Ouvrir" une fois

</body></html><!--EndFragment-->
</body>
</html>

## Questions ?

Consultez la FAQ ou ouvrez une [issue GitHub](https://github.com/Maxlware-Developement/Mlxw-browser/issues).