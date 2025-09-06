# FAQ et Dépannage

Bienvenue dans la section dédiée aux questions fréquentes et aux problèmes rencontrés avec **Mxlw Browser**.

---

## Questions fréquentes (FAQ)

### ❓ Pourquoi la fenêtre ne s’ouvre pas ?

Cela peut venir de :

- Un fichier manquant (ex : `home.html`)
- Un chemin incorrect dans `main.js` ou `settings.json`
- Une erreur Electron : vérifiez le terminal avec `npm start`

---

### ❓ Mon thème sombre ne fonctionne pas

Vérifie que dans `settings.json` le thème est bien défini :

```json
"theme": "dark"
```
Assure-toi que la logique de style est bien liée à la classe ou au data-theme dans le HTML (<body data-theme="dark">).

### ❓ Le navigateur n’ouvre pas les liens dans un nouvel onglet

Mxlw Browser est conçu pour bloquer les fenêtres pop-up. Les liens avec target="_blank" sont interceptés et redirigés dans l’onglet actuel.
Cette sécurité est voulue, mais peut être désactivée manuellement dans le code si besoin.

## ❓ Où sont stockés les paramètres ?

Dans le fichier local : settings.json
Ce fichier est généré automatiquement au premier lancement.

<html>
<body>
<!--StartFragment--><h3 data-start="1306" data-end="1362">❓ Le navigateur ne se lance pas après un <code data-start="1351" data-end="1362">npm start</code></h3>
<p data-start="1364" data-end="1397">Voici les vérifications à faire :</p>
<ol data-start="1399" data-end="1717">
<li data-start="1399" data-end="1473">
<p data-start="1402" data-end="1440">Avez-vous installé les dépendances ?</p>
<pre class="overflow-visible!" data-start="1444" data-end="1473"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>npm install
</span></span></code></div></div></pre>
</li>
<li data-start="1475" data-end="1534">
<p data-start="1478" data-end="1534">Le fichier <code data-start="1489" data-end="1500">home.html</code> est-il présent dans <code data-start="1521" data-end="1532">renderer/</code> ?</p>
</li>
<li data-start="1536" data-end="1610">
<p data-start="1539" data-end="1561">Lancez avec des logs :</p>
<pre class="overflow-visible!" data-start="1565" data-end="1610"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>electron . --trace-warnings
</span></span></code></div></div></pre>
</li>
<li data-start="1612" data-end="1717">
<p data-start="1615" data-end="1643">Essayez un <code data-start="1626" data-end="1641">clean install</code> :</p>
<pre class="overflow-visible!" data-start="1647" data-end="1717"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">rm</span></span><span> -rf node_modules package-lock.json
npm install
</span></span></code></div></div></pre>
</li>
</ol>
<hr data-start="1719" data-end="1722">
<h2 data-start="1724" data-end="1743">Dépannage rapide</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Problème | Solution
-- | --
ERR_FILE_NOT_FOUND | Vérifiez que le fichier HTML visé existe et que le chemin est correct
Fichier .AppImage ne se lance pas | Lancer avec chmod +x puis ./Mxlw\ Browser.AppImage
electron: not found | Refaire npm install dans le dossier du projet
Page blanche au lancement | Ouvrir la console devtools avec Ctrl+Shift+I pour inspecter les erreurs
Problèmes CSS/JS non appliqués | Vérifiez les chemins relatifs dans home.html

</div></div>
<hr data-start="2524" data-end="2527">
<h2 data-start="2529" data-end="2571">Contacter le support ou remonter un bug</h2>
<p data-start="2573" data-end="2627">Si tu rencontres un problème qui n'est pas listé ici :</p>
<ol data-start="2629" data-end="2874">
<li data-start="2629" data-end="2721">
<p data-start="2632" data-end="2721">Crée une <a data-start="2641" data-end="2721" rel="noopener" target="_new" class="decorated-link" href="https://github.com/Maxlware-Developement/Mlxw-browser/issues">issue sur GitHub<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="2722" data-end="2874">
<p data-start="2725" data-end="2758">Donne un maximum d’informations :</p>
<ul data-start="2762" data-end="2874">
<li data-start="2762" data-end="2774">
<p data-start="2764" data-end="2774">OS utilisé</p>
</li>
<li data-start="2778" data-end="2809">
<p data-start="2780" data-end="2809">Version de Node.js / Electron</p>
</li>
<li data-start="2813" data-end="2839">
<p data-start="2815" data-end="2839">Message d’erreur complet</p>
</li>
<li data-start="2843" data-end="2874">
<p data-start="2845" data-end="2874">Étapes pour reproduire le bug</p>
</li>
</ul>
</li>
</ol>
<hr data-start="2876" data-end="2879">
<h2 data-start="2881" data-end="2913">Besoin d’aide personnalisée ?</h2>
<p data-start="2915" data-end="2930">Tu peux aussi :</p>
<ul data-start="2932" data-end="3127">
<li data-start="2932" data-end="2975">
<p data-start="2934" data-end="2975">Contacter <a data-start="2944" data-end="2975" rel="noopener" target="_new" class="decorated-link" href="https://maxlware.fr">Maxlware<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="2976" data-end="3047">
<p data-start="2978" data-end="3047">Ouvrir une discussion via GitHub Discussions (à activer dans le repo)</p>
</li>
<li data-start="3048" data-end="3127">
<p data-start="3050" data-end="3127">Ou demander une assistance via un canal Discord ou Matrix (optionnel à créer)</p>
</li>
</ul>
<hr data-start="3129" data-end="3132">
<h2 data-start="3134" data-end="3183">Envie de contribuer à corriger ces problèmes ?</h2>
<p data-start="3185" data-end="3271">Consulte la page <a data-start="3202" data-end="3228" class="decorated-link cursor-pointer" rel="noopener">Contribuer<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a> pour aider à l’amélioration du navigateur.</p><!--EndFragment-->
</body>
</html>❓ Le navigateur ne se lance pas après un npm start

Voici les vérifications à faire :

Avez-vous installé les dépendances ?

npm install


Le fichier home.html est-il présent dans renderer/ ?

Lancez avec des logs :

electron . --trace-warnings


Essayez un clean install :

rm -rf node_modules package-lock.json
npm install

Dépannage rapide
Problème	Solution
ERR_FILE_NOT_FOUND	Vérifiez que le fichier HTML visé existe et que le chemin est correct
Fichier .AppImage ne se lance pas	Lancer avec chmod +x puis ./Mxlw\ Browser.AppImage
electron: not found	Refaire npm install dans le dossier du projet
Page blanche au lancement	Ouvrir la console devtools avec Ctrl+Shift+I pour inspecter les erreurs
Problèmes CSS/JS non appliqués	Vérifiez les chemins relatifs dans home.html
Contacter le support ou remonter un bug

Si tu rencontres un problème qui n'est pas listé ici :

Crée une [issue sur GitHub](https://github.com/Maxlware-Developement/Mlxw-browser/issues)

Donne un maximum d’informations :

OS utilisé

Version de Node.js / Electron

Message d’erreur complet

Étapes pour reproduire le bug

Besoin d’aide personnalisée ?

Tu peux aussi :

Contacter [Maxlware](https://maxlware.fr/)

Ouvrir une discussion via GitHub Discussions (à activer dans le repo)

Ou demander une assistance via un canal Discord ou Matrix (optionnel à créer)

Envie de contribuer à corriger ces problèmes ?

Consulte la page Contribuer
 pour aider à l’amélioration du navigateur.