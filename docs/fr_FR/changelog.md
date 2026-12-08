# Changelog Jeedom V4.5

# 4.5.3.91 (Jee-Limad, branche alpha)

## Accessibilité

- Thèmes coreX (sombre, clair, bleu, zinc) et tailwind : textes « succès » et « info » du journal d'exécution des scénarios, et « (action) » / « (info) » du titre de « Configuration commande », assez contrastés (4,6:1 au lieu de 1,0 à 4,4), même teinte qu'avant.

# 4.5.3.90 (Jee-Limad, branche alpha)

## Accessibilité

- Journal d'exécution des scénarios (thèmes core2019) : textes verts « succès » et bleus « info » assez contrastés (4,6:1 au lieu de 2,6 à 4,1).
- Titre de « Configuration commande » (thèmes core2019) : « (action) » et « (info) » lisibles sur la barre de titre (4,6:1 au lieu de 1,8 à 2,9).
- Résumé des scénarios : case « Timeline » écartée de la liste voisine pour être plus facile à atteindre.
- Les autres thèmes gardent leurs couleurs.

# 4.5.3.89 (Jee-Limad, branche alpha)

## Accessibilité

- Fenêtres modales avec bouton « Valider » : la touche Entrée sur un autre bouton ou un lien (Annuler, « Vider la recherche »…) déclenche ce bouton au lieu de valider la fenêtre. Entrée dans un champ et sur « Valider » valide toujours.

# 4.5.3.88 (Jee-Limad, branche alpha)

## Accessibilité

- Fenêtres modales : noms accessibles ajoutés aux champs, listes, images et boutons qui n'en avaient pas (case « Log brut » des journaux, cases et dossier « Timeline » du résumé des scénarios, licence et logo de « À propos », recherche par équipement, filtre de plugin du centre de messages, sélection des droits utilisateur, insertion de commande et de scénario, image de l'équipement, bouton d'options de l'historique, colonne de suppression des messages).
- Boutons « Vider la recherche » des journaux et du sélecteur d'icônes atteignables au clavier.
- Contenu des modales et journaux défilants focalisables au clavier pour pouvoir les faire défiler, avec un contour au focus.

# 4.5.3.87 (Jee-Limad, branche alpha)

## Accessibilité

- Mode à fort contraste de Windows (couleurs forcées) : les cases à cocher et boutons radio retrouvent le rendu du système (les cases non cochées étaient invisibles, les cochées sans cadre), l'onglet actif est souligné en couleur de sélection, et les fenêtres modales et listes déroulantes ont une bordure. Aucun changement hors de ce mode.

# 4.5.3.86 (Jee-Limad, branche alpha)

## Accessibilité

- Lien « Aller au contenu » en tête de chaque page : invisible à la souris, il apparaît au premier appui sur Tab et place le focus au début du contenu, sans passer par la barre de menu (WCAG 2.4.1). Il reste valable après une navigation sans rechargement.
- Repères de page : le menu principal est nommé, et la page DashX n'ouvre plus un second contenu principal dans le premier.

# 4.5.3.85 (Jee-Limad, branche alpha)

## Accessibilité

- Page de connexion : chaque champ est relié à son libellé (identifiant, mot de passe, code à 2 facteurs, « Enregistrer cet ordinateur », mot de passe perdu et réinitialisation), l'identifiant et le mot de passe sont proposés au remplissage automatique (`autocomplete`), le bouton œil a un nom (« Afficher / Masquer le mot de passe ») et un état, le formulaire est le contenu principal de la page, et les liens « J'ai perdu mon mot de passe » et « Retour » sont atteignables au clavier.
- Bouton « Connexion » : texte foncé sur le vert (contraste 1,9 → 7,6:1).

# 4.5.3.84 (Jee-Limad, branche alpha)

## Accessibilité

- Zones cliquables d'au moins 24 px (WCAG 2.2, critère 2.5.8) : l'horloge et le nom de la box dans la barre de menu (22 → 24 px de haut), les onglets de la Configuration réduits à l'icône en petit écran (24 px de large au moins), et un espace autour des cases à cocher du Moteur des tâches.

# 4.5.3.83 (Jee-Limad, branche alpha)

## Accessibilité

- Scénarios, interactions, widgets : le message « Vous n'avez encore aucun… » prend la couleur de texte du thème au lieu d'un gris fixe (contraste 3,7 à 3,9 → 4,5 et plus).
- Thème core2019_Light : titres de section de la Configuration et titres de panneau un peu plus foncés (4,28 → 4,9).
- Dashboard X : l'indicateur de connexion temps réel est exposé comme image nommée (son nom n'était pas autorisé sur un élément sans rôle).

# 4.5.3.82 (Jee-Limad, branche alpha)

## Accessibilité

- Petits écrans : les boutons, liens et onglets réduits à leur icône (texte masqué sous 768, 992 ou 1280 px) gardent leur nom pour les lecteurs d'écran. Le texte est masqué visuellement au lieu d'être retiré. Aucun changement à l'écran.

# 4.5.3.81 (Jee-Limad, branche alpha)

## Accessibilité

- Notifications : fond assombri (40 %, 50 % pour les avertissements), texte blanc et opacité pleine. Le texte atteint le contraste WCAG AA (4,5:1) pour les quatre niveaux dans les sept thèmes.

# 4.5.3.80 (Jee-Limad, branche alpha)

## Accessibilité

- Logs : la liste des fichiers de log (zone défilante) peut recevoir le focus au clavier pour être parcourue avec les flèches, et porte le nom « Liste des logs ».
- Éditeur de fichiers : la zone des fichiers d'elFinder peut recevoir le focus au clavier et porte le nom « Fichiers ».

# 4.5.3.79 (Jee-Limad, branche alpha)

## Correction

- Les modifications annoncées en 4.5.3.77 (règles de thème rétablies) et 4.5.3.78 (accessibilité des champs, onglets et listes latérales) n'avaient pas été incluses dans ces versions : elles le sont maintenant.

# 4.5.3.78 (Jee-Limad, branche alpha)

## Accessibilité

- Historique, Timeline, Sauvegardes, Base de données, Système, Logs, Configuration, Objet, Scénario : les champs et listes déroulantes restants ont un nom lu par les lecteurs d'écran (dates, groupement, type de graphique, dossier, commandes SQL, envoi des sauvegardes…).
- Champs précédés d'un intitulé (Latitude, Longitude, CP, Ville…) ou placés après leur libellé dans un groupe à plusieurs libellés : le nom est relié automatiquement, plugins compris. Boutons d'envoi de fichier nommés d'après leur texte.
- Onglets : `aria-controls` pointe vers le vrai panneau (au lieu de « home »/« profile »), ou est retiré s'il n'y en a pas ; les onglets « Retour à la liste » (Objet, Scénario) ont un nom.
- Historique, Rapports, Vues : les listes latérales ne contiennent plus que des éléments de liste.

# 4.5.3.77 (Jee-Limad, branche alpha)

## Correction

- Thèmes coreX et core2019 sombre : rétablissement de règles perdues le 17/06/2026. Le fond semi-transparent de la date des commandes revient sur les widgets. Le texte des notifications info et avertissement est de nouveau sombre en coreX clair, sombre et bleu. Le coin des barres de défilement de l'éditeur est de nouveau transparent.

# 4.5.3.76 (Jee-Limad, branche alpha)

## Correction

- Dashboard : l'en-tête des widgets reprend la couleur de sa catégorie (chauffage, lumière, sécurité…) quand l'option « catégories colorées » est active, comme dans Jeedom 4.6.2. En thème clair, le nom des équipements n'est plus blanc sur fond blanc.

# 4.5.3.75 (Jee-Limad, branche alpha)

## Accessibilité

- Pages Profils, Utilisateurs, Tâches planifiées, Centre de mises à jour et Affichage : les derniers champs sans nom sont annoncés par les lecteurs d'écran. Santé et Remplacer : état déplié des panneaux corrigé pour les lecteurs d'écran. Rien ne change à l'écran.

# 4.5.3.74 (Jee-Limad, branche alpha)

## Accessibilité

- Dashboard : les curseurs, listes et champs des widgets sont annoncés avec le nom de leur commande par les lecteurs d'écran. Rien ne change à l'écran.

# 4.5.3.73 (Jee-Limad, branche alpha)

## Accessibilité

- Le logo de la barre de menu porte le nom de la box : le lien d'accueil est annoncé par les lecteurs d'écran. Les icônes purement décoratives ne sont plus lues. Rien ne change à l'écran.

# 4.5.3.72 (Jee-Limad, branche alpha)

## Accessibilité

- Les champs des formulaires et des tableaux (configuration, tâches planifiées, utilisateurs, commandes des plugins) sont annoncés avec leur libellé ou le titre de leur colonne par les lecteurs d'écran. Rien ne change à l'écran.

# 4.5.3.71 (Jee-Limad, branche alpha)

## Accessibilité

- Les boutons qui n'affichent qu'une icône ont un nom pour les lecteurs d'écran : le texte de leur infobulle, ou un libellé ajouté quand ils n'en ont pas (vider la recherche, tout déplier, tout replier, affichage en liste, aperçu des objets…). Rien ne change à l'écran.

# 4.5.3.70 (Jee-Limad, branche alpha)

## Correction

- En mode jQuery, la feuille `deprecated.main.css` est de nouveau chargée, comme dans le core officiel : les dialogues, tableaux triables et menus contextuels des plugins qui utilisent encore jQuery retrouvent leur style. Rien ne change avec l'option « Sans jQuery ».

# 4.5.3.69 (Jee-Limad, branche alpha)

## Amélioration

- Feuilles de style : les règles de la barre de menu passent de `desktop.fix.css` (hors couche) dans `desktop.main.css` (couche base), à côté des autres règles du menu. Ne restent hors couche que les deux réglages du menu mobile qui doivent l'emporter et l'aspect coché des cases et boutons radio. Aucun changement à l'écran (vérifié sur les 7 thèmes, au survol et menu mobile ouvert).

# 4.5.3.68 (Jee-Limad, branche alpha)

## Amélioration

- Moins d'animations : quand le système demande de réduire les animations, les deux défilements fluides encore commandés par le code (retour en haut de la page Design, nouvel élément ajouté à un scénario) deviennent instantanés, comme le reste de l'interface (transitions et animations déjà coupées par le core). Aucun changement sinon.

# 4.5.3.67 (Jee-Limad, branche alpha)

## Amélioration

- Langue de la page : l'interface se déclare dans la langue choisie dans Jeedom (français : `fr-FR`) au lieu de l'anglais ; les lecteurs d'écran la lisent avec la bonne prononciation. Les notifications (succès, avertissements, erreurs) sont annoncées par les lecteurs d'écran, les erreurs en priorité. Aucun changement à l'écran.

# 4.5.3.66 (Jee-Limad, branche alpha)

## Amélioration

- Fenêtres (configuration d'équipement ou de commande, historique, fenêtres des plugins, messages, confirmations, saisies) : à l'ouverture, le focus va dans la fenêtre ; avec Tab, il y reste tant qu'elle est ouverte (fenêtres à fond grisé) ; Échap la ferme, sauf pendant une saisie dans un champ (un message se ferme comme avec OK, une confirmation comme avec Annuler, y compris quand le bouton Annuler a le focus) ; à la fermeture, le focus revient sur l'élément qui l'a ouverte. Les lecteurs d'écran annoncent la fenêtre par son titre (ou son message) et nomment les boutons Fermer et Agrandir. Le fonctionnement à la souris ne change pas.

# 4.5.3.65 (Jee-Limad, branche alpha)

## Amélioration

- Onglets au clavier : les flèches gauche et droite, Début et Fin font passer le focus d'un onglet à l'autre dans la même barre (onglets désactivés ou masqués sautés, retour au début après le dernier), sans faire défiler la page ; l'onglet s'ouvre toujours avec Entrée ou Espace. Sur petit écran, l'onglet atteint est ramené dans la zone visible de la barre. Les lecteurs d'écran savent quel onglet est ouvert (`aria-selected`, onglets du core et des plugins qui ont des rôles ARIA). Le fonctionnement à la souris et l'ordre de passage avec Tab ne changent pas.

# 4.5.3.64 (Jee-Limad, branche alpha)

## Amélioration

- Barre de menus au clavier : la touche Échap referme le sous-menu ouvert et rend le focus à son menu (Accueil, Analyse, Outils, Plugins et ses catégories, Réglages…) ; un nouvel appui referme le menu parent. Sur petit écran, Échap sur un menu déjà fermé referme le menu mobile et remet le focus sur son bouton. Les lecteurs d'écran annoncent si un sous-menu est ouvert ou fermé (`aria-expanded`). Le sous-menu refermé se rouvre au survol suivant, avec Entrée/Espace ou quand le focus le quitte. Le fonctionnement à la souris ne change pas.

# 4.5.3.63 (Jee-Limad, branche alpha)

## Correction

- Option « Sans jQuery » : les onglets des plugins écrits sans les attributs `role` (onglets Bootstrap simples) fonctionnent de nouveau. Avant : sur certains plugins, cliquer un onglet ne l'ouvrait pas (fiche tailscale_ctrl, fenêtre des rappels d'Alexa Premium) ou affichait le nouvel onglet sous l'ancien, resté visible (onglet Commandes de naEnergie). Sans effet quand jQuery est chargé (option décochée) ; les plugins ne sont pas modifiés.

# 4.5.3.62 (Jee-Limad, branche alpha)

## Amélioration

- Accessibilité : les onglets des pages du core (Configuration, Centre de mise à jour, Moteur de tâches, Résumé domotique, Analyse d'équipements, Profil, Scénario, Objet…) sont atteignables à la touche Tab et s'ouvrent avec Entrée ou Espace, avec l'anneau de focus habituel. Avant : ces onglets n'avaient pas de lien (`href`) et le clavier les sautait. Fonctionne aussi pour les onglets ajoutés après le chargement (navigation sans rechargement, onglets construits par les plugins). Rien ne change à la souris ; les plugins ne sont pas modifiés.

# 4.5.3.61 (Jee-Limad, branche alpha)

## Amélioration

- Fiches équipement, onglet Commandes, écrans de moins de 1024 px : le tableau des commandes ne s'écrase plus dans la largeur de l'écran. Les champs gardent une largeur utilisable (nom de la commande 160 px, autres champs 80 px) et l'onglet défile horizontalement. Avant : nom de la commande réduit à 20-36 px sur certains plugins (illisible et impossible à modifier), et tableau coupé à droite entre 768 et 1023 px. Rien ne change à partir de 1024 px ; les plugins ne sont pas modifiés.

# 4.5.3.60 (Jee-Limad, branche alpha)

## Amélioration

- Petits écrans (moins de 768 px), fiches à onglets : un fondu au bord de la barre d'onglets indique qu'il reste des onglets cachés de ce côté (il disparaît quand le bord est atteint). L'onglet actif est ramené dans la zone visible au clic, au clavier et au rechargement de la fiche sur cet onglet (avant : à moitié caché sur les fiches Objet et Mises à jour). L'anneau de focus des onglets n'est plus coupé en haut et en bas. Rien ne change au-dessus de 767 px ; le fondu demande un navigateur qui gère les animations liées au défilement (Chrome, Edge, Safari récent), sinon la barre reste comme avant.

# 4.5.3.59 (Jee-Limad, branche alpha)

## Amélioration

- Accessibilité, clavier : les menus de la barre (Accueil, Analyse, Outils, Plugins et ses catégories, Réglages, Dashboard, Vue, Design…) et leurs entrées qui ouvrent une fenêtre (Temps réel, Notes, Variables…) se parcourent au Tab. En bureau, un menu atteint au clavier s'ouvre comme au survol ; en mode burger (moins de 768 px), Entrée ou Espace ouvre et ferme le sous-menu. Avant : aucun menu ni aucune entrée de sous-menu atteignable au clavier ; après : 11 menus sur 11 et 53 entrées sur 53 dans les 7 thèmes. Rien ne change à la souris.
- Accessibilité, page Logs : la liste des logs, quand elle reçoit le focus clavier, porte l'anneau du thème au lieu de l'anneau natif presque invisible.

# 4.5.3.58 (Jee-Limad, branche alpha)

## Amélioration

- Accessibilité, survol : un bouton coloré garde au survol la couleur de texte de son état normal (avant : texte clair imposé, 1,55 à 3,8 sur les boutons jaunes, cyan ou verts). Jeton `--btn-hover-mix` : coreX_Blue et le bouton principal de coreX_Zinc, à texte sombre, éclaircissent leur fond au survol au lieu de l'assombrir. coreX_Zinc et tailwind : un bouton à contour posé sur un en-tête de panneau coloré prend au survol la couleur du texte de l'en-tête (jeton `--jeedom-heading-fg`).
- Accessibilité, survol des liens et du menu : `--linkHover-color` plus contrasté dans core2019_Light (gris plus foncé), coreX_Dark et tailwind (bleu plus clair), coreX_Light (bleu plus foncé) : 2,6 à 4,35 → 5 et plus.

# 4.5.3.57 (Jee-Limad, branche alpha)

## Amélioration

- Accessibilité : sur l'en-tête d'un panneau coloré (succès, principal, info, avertissement, danger), le halo du focus clavier prend la couleur du texte de l'en-tête au lieu du fond de page. Boutons « Sauvegarder » et « Ouvrir » des pages de plugin : anneau 1 à 3,3 → 4,5 et plus dans les 7 thèmes.

# 4.5.3.56 (Jee-Limad, branche alpha)

## Amélioration

- Accessibilité : focus clavier visible sur les liens et boutons (contour de 2 px avec halo intérieur, seulement à la navigation au clavier : rien ne change au clic souris). Jetons `--jeedom-focus-color` et `--jeedom-focus-halo` ; core2019_Dark utilise un bleu plus clair. Avant : 118 à 121 éléments sur environ 290 sans aucune indication de focus sur 10 pages ; après : 0. Contraste de l'anneau : 3 et plus, sauf 4 boutons d'en-tête de panneau (2,8).

# 4.5.3.55 (Jee-Limad, branche alpha)

## Amélioration

- Accessibilité (contrastes mesurés sur les 33 pages du core) :
  - page Vues : le lien « ici » du message « aucune vue » prend la couleur du texte de l'alerte, souligné (1,05 à 3,2 avant) ;
  - page Sauvegardes et partout : `.text-warning` suit la couleur d'avertissement du thème au lieu du brun fixe de Bootstrap (3,1 sur fond sombre avant) ;
  - page Système : en-têtes de liste « -- Commandes Sudo -- » en texte du thème sur fond teinté (1,9 à 3,5 avant) ;
  - core2019_Dark : texte d'avertissement un peu plus clair (4,44 → 5,3) ;
  - coreX_Dark, coreX_Zinc, tailwind : étiquette d'un objet sans couleur (`.labelObjectHuman`) sur un bleu plus foncé : 3,7–4,3 → 5,2.

# 4.5.3.54 (Jee-Limad, branche alpha)

## Amélioration

- Accessibilité :
  - libellés d'avertissement (`.warning` hors icônes, ex. « Attention : aucun déclencheur paramétré ! » du scénario) : nouveau jeton `--al-warning-text`, repli sur `--al-warning-color` ; core2019_Light et coreX_Light le foncent (orange mêlé à 50 % de noir) : contraste 1,9 → 6,3 et 1,56 → 5,6. Les icônes orange (`i.warning`, `.warning i`) gardent leur couleur ;
  - coreX_Zinc et tailwind : un bouton à contour posé sur un en-tête de panneau coloré (ex. « Sauvegarder », « Ouvrir » de la page d'un plugin) prend le fond du panneau (y compris via `--btn-success-bg`/`--btn-warning-bg`, lus en `!important` par desktop.compat) ; contraste 1,6–2,1 → 6,3 et plus. Survol et focus inchangés.

# 4.5.3.53 (Jee-Limad, branche alpha)

## Amélioration

- Accessibilité :
  - coreX_Dark : onglet actif, titres de panneau, légendes et survol des menus déroulants passent d'un bleu à 3,8 de contraste sur le fond sombre à `oklch(0.70 0.16 260.2)` (6,4) ;
  - core2019_Light : légendes et titres de panneau gris passent de 2,95 à 4,8 (`hsl(240 3.6% 42%)`) ;
  - dashboard sur téléphone (767 px et moins) : le lien du titre de chaque objet fait au moins 36 px de haut (jeton `--jeedom-tap-min`), au lieu de 23 px. Les widgets (pack iso, plugins) ne sont pas modifiés.

# 4.5.3.52 (Jee-Limad, branche alpha)

## Correction

- `desktop.fix.css` était chargé avec une clé de cache fixe (`?v=20260624b`) alors qu'Apache le garde 7 jours en cache : une modification de ce fichier pouvait rester invisible jusqu'à une semaine. Il utilise désormais l'empreinte du fichier (`md5_file`), comme `bootstrap.css`, `desktop.main.css` et `desktop.compat.css`.

# 4.5.3.51 (Jee-Limad, branche alpha)

## Correction

- Points de rupture : le core reste sur l'échelle de Bootstrap 3 (767/768, 992, 1200 px), celle des grilles `col-sm/md/lg` utilisées par les plugins ; elle est documentée en tête de `desktop.main.css`. Deux seuils propres au fork se chevauchaient avec le palier supérieur au pixel près et sont corrigés : `.modern-form-group` (administration) passe de `max-width: 992px` à `991px`, et le padding réduit du thème tailwind de `max-width: 768px` à `767px`. Seul l'affichage à exactement 992 px et 768 px change. Les seuils hérités de Jeedom 4.6.2 et l'échelle propre de dashx sont conservés.

# 4.5.3.50 (Jee-Limad, branche alpha)

## Amélioration

- Jetons de design : les 27 couleurs et ombres fixes de `desktop.main.css` (et les 2 de `desktop.fix.css`) passent par 21 variables `--jeedom-c-*` et `--jeedom-shadow-*` déclarées sur `:root`, avec les mêmes valeurs qu'avant. Un thème peut désormais les redéfinir sans toucher aux règles. Aucun changement d'affichage : styles calculés de 37 pages identiques avant et après sur les 7 thèmes (360 et 1366 px, mode tableau en plus pour core2019_Dark).

# 4.5.3.49 (Jee-Limad, branche alpha)

## Correction

- Compatibilité des plugins avec le core de Jeedom standard : le fork avait retiré 410 `!important` de Jeedom 4.6.2 dans `desktop.main.css`. Sur un Jeedom standard, ces `!important` battent les styles en ligne et les règles normales des plugins ; sur ce fork, les plugins prenaient la main. Les 362 restants (hors tuiles, traitées en 4.5.3.48) ont été triés un par un : chacun est remis hors couche dans `desktop/css/desktop.compat.css`, et les styles calculés de 37 pages du core sont comparés avant et après, sur les 7 thèmes (360 et 1366 px, mode tableau en plus pour core2019_Dark), en 4 tours jusqu'à ce qu'aucun ne change plus l'aspect du core. **283 sont rétablis**. **79 sont écartés**, car ce sont des choix visibles du fork : couleurs des boutons, étiquettes, alertes, champs, onglets, panneaux et légendes ; tailles de police des tableaux, boutons et titres ; arrondis ; bordures des cases à cocher ; police de tailwind ; opacité du fond des modales. Mesure sur 138 pages de plugins comparées à Jeedom 4.6.2 : 380 styles calculés changent, 376 pour prendre la valeur de Jeedom standard, aucun ne s'en éloigne. Pages du core identiques sur les 7 thèmes

# 4.5.3.48 (Jee-Limad, branche alpha)

## Correction

- Compatibilité des plugins avec les couches CSS du core, tuiles des listes : nouvelle feuille `desktop/css/desktop.compat.css`, chargée **hors couche** juste après `bootstrap.css` et `desktop.main.css`. Elle reçoit les `!important` du core qui règlent les tuiles des listes (modes vignettes et tableau), leurs images et icônes, les étiquettes d'objet et les zones de texte : 53 déclarations sorties de `desktop.main.css`, avec toutes leurs concurrentes de la même couche. Elle reprend aussi 39 `!important` de Jeedom standard sur ces règles, retirés dans le fork, qui battent les styles en ligne des plugins (icônes `font-size: 5em` d'Alexa Premium en mode tableau). Hors couche, un `!important` de plugin plus précis l'emporte de nouveau, comme sur Jeedom standard. Les barres d'actions et les tuiles en mode tableau d'Alexa Premium et d'AI Assistant retrouvent la mise en page de Jeedom standard ; les zones de texte du pack de widgets iso ne sont plus redimensionnables, comme le prévoit le pack. Mesure sur 138 pages de plugins, comparées à Jeedom 4.6.2 : déclarations de plugins battues 11 → 1. Styles calculés des pages du core identiques (26 pages, modes vignettes et tableau, 360 et 1366 px)

# 4.5.3.47 (Jee-Limad, branche alpha)

## Correction

- Compatibilité des plugins avec les couches CSS du core : `desktop.main.css` est chargé dans une couche (`@layer base`), et un `!important` en couche l'emporte sur tout `!important` de plugin, même plus précis, contrairement à Jeedom standard. Retrait de 6 `!important` sans effet sur le core (étiquettes des tuiles en mode tableau, nom des tuiles, images des tuiles, largeur mini des boutons et hauteur des champs `input-sm` dans les widgets) : le logo secondaire et le nom des tuiles SmartHome d'Alexa Premium, ainsi que les champs et boutons du pack de widgets iso, reprennent les tailles prévues par leur plugin. Mesure sur 138 pages de plugins : déclarations de plugins battues à cause des couches 21 → 11, aucune nouvelle ; styles calculés des pages du core identiques (11 pages, 360 et 1366 px)

# 4.5.3.46 (Jee-Limad, branche alpha)

## Correction

- Contraste des 7 thèmes : texte blanc sur étiquettes, boutons et en-têtes de panneaux de couleur claire (info, succès, avertissement, primaire), titres de panneaux qui ignoraient la couleur prévue par le thème, texte secondaire trop pâle en core2019_Light, champs « Latitude/Longitude » quasi invisibles en core2019_Light. Nouveaux jetons `--on-success-fg`, `--on-danger-fg`, `--on-primary-fg`, `--btn-primary-fg` dans `desktop/css/desktop.main.css` ; chaque `core/themes/*/desktop/colors.css` fixe la couleur de texte calculée sur le fond réel de chaque surface (contraste de 4,5 au moins). Textes sous le seuil sur 8 pages à 1366 px : core2019_Dark 62 → 3, core2019_Light 222 → 8, coreX_Blue 107 → 3, coreX_Dark 51 → 11, coreX_Light 46 → 5, coreX_Zinc 69 → 6, tailwind 55 → 6 (restes : couleurs d'objets choisies par l'utilisateur)
- Changement de thème sans rechargement (bouton « Thème alternatif », bascule jour/nuit) : seule la feuille du thème changeait, les couleurs (`colors.css`, injectées dans la page) restaient celles de l'ancien thème. `jeedomUtils.triggerThemechange()` recharge maintenant les couleurs du thème actif (`desktop/common/js/utils.js`)
- Page introuvable (plugin absent ou désactivé) : l'erreur vidait toute la page (en-tête et styles compris) et affichait le chemin complet du fichier sur le serveur. Seuls les tampons ouverts par la page sont vidés (`desktop/php/index.php`), et le message donne un chemin relatif (`core/php/utils.inc.php`)
- Éditeur de fichiers : les miniatures étaient demandées dans `/.tmb/`, refusé par `.htaccess` (403). Elles passent par le connecteur de l'éditeur, réservé aux administrateurs, et le dossier `.tmb` n'est plus alimenté (`core/php/editor.connector.php`)

# 4.5.3.45 (Jee-Limad, branche alpha)

## Correction

- Compatibilité des plugins : la refonte de la barre de menu (4.5.3.x, 06/11) avait modifié les règles Bootstrap de toutes les barres `.navbar` (`desktop/css/bootstrap.css` : flex, sans flottement, sans marges, hauteur 48 px) et `desktop/css/desktop.main.css` forçait aussi `display: flex` et `float: none` sur toutes les `.navbar` à partir de 768 px. Une barre `.navbar` de plugin n'avait donc plus le comportement Bootstrap 3. `bootstrap.css` revient aux règles d'origine pour la navbar ; les valeurs propres à la barre du core sont reprises dans des règles ciblées `#jeedomMenuBar` (en fin de `bootstrap.css`, pour garder la priorité de leurs `!important`, et dans `desktop.main.css`). La barre du core est inchangée (géométrie identique aux 6 largeurs, menu ouvert et au survol)

# 4.5.3.44 (Jee-Limad, branche alpha)

## Correction

- Modales en mobile (moins de 768 px) : les fenêtres de configuration (équipement, commande…) gardaient une petite taille (324 × 507 px à 360 px de large), leurs boutons sortaient de la fenêtre et rien n'indiquait les onglets cachés. Elles s'ouvrent maintenant en plein écran (`desktop/css/dom.ui.css`), leurs barres de boutons et les libellés trop longs passent à la ligne, et les barres d'onglets défilantes affichent une barre de défilement fine (`desktop/css/desktop.main.css`). À partir de 768 px, rien ne change

# 4.5.3.43 (Jee-Limad, branche alpha)

## Correction

- Barres d'outils et tableaux sous 992 px (`desktop/css/desktop.main.css`) : les boutons qui ne tenaient pas sur une ligne sortaient de l'écran et étaient coupés (Mises à jour, Logs, Crons, Scénario, Utilisateurs, Timeline, fiches équipement des plugins, page Configuration). Les barres passent maintenant à la ligne ; les tableaux larges (crons, listeners, démons, file d'attente, utilisateurs, sessions, appareils, mises à jour entre 768 et 991 px), l'onglet Commandes des fiches en mobile et la configuration des plugins défilent horizontalement. Au-dessus de 991 px, rien ne change. Mesure sur la box (22 pages, 360/414/768/1366 px) : 274 contrôles coupés avant, 2 après (tableau de la configuration d'alexaapiv2, largeur fixée par le plugin)

# 4.5.3.42 (Jee-Limad, branche alpha)

## Correction

- Barre de menu en thème clair : les entrées du menu, l'horloge et l'icône d'aide utilisaient des gris clairs codés en dur pour un fond sombre (`desktop/css/desktop.fix.css`), alors que le fond suit le thème : texte gris clair sur blanc, contraste 1,56 en core2019_Light, survol presque invisible en coreX_Light (1,17). Ces couleurs suivent maintenant le thème (`--link-color`, `--txt-color`, `--form-bg-color`) : contraste de 6 à 10 sur les 7 thèmes. Retrait d'une règle `#jeedomMenuBar .navbar` qui ne s'appliquait à aucun élément

# 4.5.3.41 (Jee-Limad, branche alpha)

## Correction

- Menu en mobile (moins de 768 px) : le bouton du menu (burger) n'ouvrait rien quand jQuery et Bootstrap ne sont pas chargés (options « Sans jQuery » / « Sans Bootstrap ») : le gestionnaire sans Bootstrap de `core/dom/dom.ui.js` ne traitait que les liens `a[data-toggle="collapse"]`, pas le bouton à `data-target`. Il ouvre et referme maintenant la cible désignée
- Menu en mobile : une fois ouvert, le menu s'affichait en ligne dans la barre de 48 px et recouvrait le bouton (impossible de le refermer). La mise en ligne de `desktop/css/desktop.fix.css` (flex, 48 px, sans retour à la ligne) ne s'applique plus qu'à partir de 768 px ; en dessous, liste verticale sous l'en-tête, bouton à droite, horloge et résumé masqués, comme Jeedom 4.6
- Pages en mobile : la règle « RESP-03 » de `desktop/css/desktop.main.css` supprimait les marges de la grille et réduisait les colonnes à 8 px, d'où 18 px de largeur utile en moins qu'en Jeedom 4.6 et des barres d'outils coupées à droite. Retirée
- Configuration > Général en mobile : la clé d'installation sortait de l'écran (colonne flex sans `min-width: 0`, élargie par la clé insécable). Elle passe maintenant à la ligne

# 4.5.3.40 (Jee-Limad, branche alpha)

## Correction

- Filtre fail2ban `install/fail2ban/jeedom-filter.conf` : il ne reconnaissait aucune ligne `FAILED_LOGIN`, car fail2ban retire la date avant d'appliquer l'expression, qui l'attendait encore. Vérifié avec `fail2ban-regex` (0 puis 1 ligne reconnue)

# 4.5.3.39 (Jee-Limad, branche alpha)

## Correction

- `resources/install_nodejs.sh` : la priorité APT de nodesource (`/etc/apt/preferences.d/nodesource`) était ajoutée à la suite du fichier et retirée seulement en fin de script ; chaque exécution interrompue avant la fin ajoutait un bloc de plus. Le fichier est maintenant écrasé, et retiré à toute sortie du script, même en erreur

# 4.5.3.38 (Jee-Limad, branche alpha)

## Correction

- Journal d'audit : enregistrer la page Configuration > Logs sans choisir de niveau pour « audit » stockait un réglage vide, et le journal retombait au niveau global (error) : les connexions (« User login ») n'y étaient plus écrites. Un réglage sans niveau coché revient maintenant au niveau info, comme lorsqu'aucun réglage n'existe

# 4.5.3.37 (Jee-Limad, branche alpha)

## Correction

- Page de connexion : entre 438 et 767 px de large (téléphone en paysage, fenêtre réduite), le panneau « Changer votre mot de passe » débordait à droite de la carte à côté du formulaire de connexion. Le panneau inactif est désormais masqué

# 4.5.3.36 (Jee-Limad, branche alpha)

## Sécurité

- `core/php/sleep.php` (pause utilisée par la génération des rapports) : accessible sans connexion, il permettait à n'importe qui de bloquer un processus Apache jusqu'à 600 s par requête, et donc de saturer le serveur. Il n'accepte plus que la box elle-même, et au plus 60 s

# 4.5.3.35 (Jee-Limad, branche alpha)

## Identité visuelle

- Logo et favicon de Jee-Limad en rouge, pour distinguer le fork du core officiel
- Copies de travail retirées du site (anciennes pages `index2.php`/`index3.php` et leurs vues, ancien favicon, patch déjà appliqué) : archivées hors du dossier web

# 4.5.3.34 (Jee-Limad, branche alpha)

## Corrections

- Scénarios : un objet parent à 0 est traité comme « aucun objet ». En PHP 8, `0 == ''` est faux : `setObject_id(0)` gardait 0 et `getObject_id()` le renvoyait au lieu de null (constaté par les tests du core)

# 4.5.3.33 (Jee-Limad, branche alpha)

## Système

- Node.js 24 devient la version installée et la version minimale (jeedom/core#3512) ; sur armv6, Node.js 22 reste installé au mieux, et Debian 11 (bullseye) n'est plus prise en charge par l'installateur après le 31 août 2026. La box Jee-Limad passe de Node.js 22 à 24

# 4.5.3.32 (Jee-Limad, branche alpha)

## Corrections

- Page de connexion : l'onglet du navigateur affiche « Connexion » tant que l'utilisateur n'est pas connecté, au lieu du nom de la page demandée (repris de jeedom/core#3579 ; la refonte complète de la page de connexion de cette PR n'est pas reprise, Jee-Limad garde la sienne)

# 4.5.3.31 (Jee-Limad, branche alpha)

## Dépendances

- `composer.json` : contraintes de version écrites au format standard (`^5.4 || ^6 || ^7`, `^2 || ^3`, PHP `^7.4 || ^8.0`) ; aucune bibliothèque ne change (jeedom/core#3591)

# 4.5.3.30 (Jee-Limad, branche alpha)

## Corrections

- Documentation : les liens s'ouvrent dans la langue de l'utilisateur et suivent le format actuel du site (`doc.jeedom.com/<section>/<version>/<langue>/`). Les liens produits par Jee-Limad depuis la 4.5.3.10 suivaient l'ancien format et renvoyaient une erreur 404 (jeedom/core#3560)
- Choix de la langue : chaque langue est affichée dans sa propre langue (jeedom/core#3561)
- Sélecteur d'icônes : toutes les icônes de Font Awesome 5.15.4 sont proposées (jeedom/core#3545)
- Résumé domotique et Recovery : corrections d'affichage, nom de produit fourni par l'image (jeedom/core#3379, jeedom/core#3398)

# 4.5.3.29 (Jee-Limad, branche alpha)

## Page Santé

- Diagnostics revus et rendus cohérents : contrôle « Apache private tmp » corrigé, version de Node.js comparée à celle attendue par l'installateur, version du noyau, libellés et clés harmonisés (jeedom/core#3491)
- Conteneurs non privilégiés : quand le journal du noyau est illisible, « Mémoire suffisante » et « Erreurs disque » affichent « N/A » au lieu d'écrire des erreurs dans les journaux ; dans un conteneur, les arrêts pour manque de mémoire restent comptés via `memory.events` (jeedom/core#3569)
- Taille de la base : calculée sur la base réellement utilisée, et non plus sur une base nommée « jeedom » en dur

# 4.5.3.28 (Jee-Limad, branche alpha)

## Centre de mises à jour

- Le bouton « Changelog » du core est de nouveau fonctionnel, y compris dans l'avertissement avant mise à jour, et pointe vers la version proposée (jeedom/core#3368)
- Boutons et icônes harmonisés, cadenas « Ne pas mettre à jour » sur chaque plugin, statut affiché en majuscules par le style (jeedom/core#3426, jeedom/core#3405) ; traductions de la page réparées (jeedom/core#3431)
- Les plugins par défaut ne sont plus cochés pour la mise à jour automatique (jeedom/core#3406)
- Installation d'un plugin : invites unifiées entre les sources (Market, GitHub, fichier, URL, Samba) et fenêtre d'ajout refaite (jeedom/core#3428)

# 4.5.3.27 (Jee-Limad, branche alpha)

## Corrections

- Fenêtres de dialogue : le bouton « Annuler » est toujours placé avant le bouton de validation (jeedom/core#3423) ; `jeeDialog.prompt` renvoie la bonne valeur quel que soit le nom du champ, et les champs date et heure reçoivent leur format (jeedom/core#3487)
- Cases à cocher : « Sélectionner tout », « Désélectionner tout » et « Inverser » du menu contextuel déclenchent de vrais événements de clic et de changement (jeedom/core#3427)
- Équipements : confirmation de suppression et redirection après suppression centralisées (jeedom/core#3415)
- Fenêtres de sélection : titres harmonisés (« Sélectionner une commande », « Sélectionner un scénario »…) (jeedom/core#3424)

# 4.5.3.26 (Jee-Limad, branche alpha)

## Corrections

- Widgets : les traductions des widgets de commandes et de scénarios suivent de nouveau le fichier de chaque modèle (cassées depuis le passage au nouvel outil de traduction) ; l'ancienne clé globale `core/template/widgets.html` est retirée (jeedom/core#3363, jeedom/core#3367)
- Commandes : l'unité brute est transmise avec les événements des commandes action liées (jeedom/core#3362)
- Configuration d'une commande : libellés « Nom », « Valeur », « Action » et « Supprimer » traduisibles (jeedom/core#3384)

# 4.5.3.25 (Jee-Limad, branche alpha)

## Corrections

- Plugins : la recherche d'un plugin inexistant ne pollue plus la configuration (jeedom/core#3421) ; `plugin::isInstalled()` est plus rapide et remplace `byId()` pour les tests d'existence (jeedom/core#3446)
- OpenVPN et Virtual : l'installation automatique ne bute plus sur une box où ces plugins n'ont jamais été activés (jeedom/core#3454, jeedom/core#3567)
- API et core : quand un plugin est introuvable, les appels `plugin::dependancyInfo`, `plugin::deamonInfo`, `plugin::deamonStart`… répondent proprement au lieu d'échouer ; `plugin::byId()` lève une exception que plus aucun appelant n'ignorait (jeedom/core#3455)

# 4.5.3.24 (Jee-Limad, branche alpha)

## Corrections

- Journaux : plus d'erreur PHP 8 (`TypeError`) au découpage des journaux quand la taille maximale n'est pas renseignée (jeedom/core#3383)
- Dépendances : plus d'erreur PHP 8 dans la vérification des paquets pip2, et l'installation de plusieurs paquets d'un même type n'est plus relancée à chaque paquet (jeedom/core#3370)
- Recovery : message d'erreur de validation d'image corrigé (jeedom/core#3371)
- DNS Jeedom : l'adresse externe n'affiche plus « http: » seul après l'activation du DNS sur une installation neuve (jeedom/core#3573)
- Sauvegarde cloud : délai d'envoi allongé (jeedom/core#3546)

# 4.5.3.23 (Jee-Limad, branche alpha)

## Sécurité et authentification

- Utilisateurs : l'ajout d'un utilisateur et le changement de mot de passe passent par une même fenêtre, avec un champ masqué, l'œil et un générateur de mot de passe aléatoire ; le mot de passe ne s'affiche plus en clair pendant la saisie (jeedom/core#3488)
- Double authentification : le QR code s'affiche en SVG, sans dépendre de `php-imagick` (jeedom/core#3533)
- Journal d'audit : l'événement `user_connect` n'est plus émis avant la validation de la double authentification, et la gestion des appareils de confiance d'un autre utilisateur n'écrase plus la session de l'administrateur (jeedom/core#3504). Le marqueur `FAILED_LOGIN` du journal de connexion, utilisé par le filtre fail2ban de Jee-Limad, est conservé
- Administration › Sécurité : champs numériques validés et présentés en compteurs (jeedom/core#3517) ; les compteurs déclenchent un événement de changement et ne s'initialisent plus deux fois (jeedom/core#3436)

# 4.5.3.22 (Jee-Limad, branche alpha)

## Sécurité

- Widget « bouton image » (modale `widget.modal`) : la version mobile lisait n'importe quel fichier passé en paramètre. Desktop et mobile n'acceptent plus qu'une image réelle (type vérifié, 10 Mo au plus) située dans Jeedom ou son dossier temporaire, ou une adresse http(s) ; la version desktop, limitée jusqu'ici au dossier `data/`, affiche de nouveau les images d'URL et de plugins (jeedom/core#3583)
- Apache et PHP : corps de requête plafonné à 1 Gio par Apache, `session.upload_progress` désactivé, imbrication des paramètres limitée à 32 niveaux, appliqués avant que PHP ne lise la requête (jeedom/core#3594). Le `memory_limit -1` de cette PR n'est pas repris : la limite de 512 Mo reste en vigueur

# 4.5.3.21 (Jee-Limad, branche alpha)

## Corrections

- Démarrage : quand Apache démarre avant MariaDB (redémarrage de la box), les requêtes AJAX reçues dans ces quelques secondes finissaient en erreur fatale `Class "ajax" not found`. Le chargement du core lit la langue en base avant d'avoir enregistré son autoloader ; l'erreur de connexion remontait alors à la page, qui ne pouvait plus charger la classe `ajax` pour répondre. L'autoloader est désormais enregistré en premier : la page renvoie une erreur JSON normale et le navigateur réessaie. Le même ordre existe chez Jeedom

# 4.5.3.20 (Jee-Limad, branche alpha)

## Sécurité

- `symfony/expression-language` passe de 5.4.45 à 5.4.54 (CVE-2026-109449 : une expression très imbriquée pouvait faire planter le processus PHP). Cette bibliothèque évalue les expressions des scénarios. La CI bloque désormais toute dépendance de production signalée par `composer audit`

# 4.5.3.19 (Jee-Limad, branche alpha)

## Corrections

- Dépôt : la règle `log/` du `.gitignore` excluait aussi `vendor/psr/log`. Un clone frais de Jee-Limad n'avait donc pas cette bibliothèque et le core s'arrêtait au chargement (`Class "Psr\Log\AbstractLogger" not found`). Les règles `data/`, `backup/`, `log/`, `tmp/` et `plugins/` ne visent plus que la racine, et `vendor/psr/log` est suivi
- CI : PHPUnit a le droit d'écrire dans le dépôt (tests du shell) ; le contrôle ESLint n'ouvre plus de PR automatique de baseline (jeton en lecture seule) ; actions passées en v5

# 4.5.3.18 (Jee-Limad, branche alpha)

## Développement

- Tests : PHPUnit (9.6, dépendance de développement) tourne sur une base de test isolée ; le bootstrap refuse toute base dont le nom ne finit pas par `_test`, et `tests/ci/init_db.php` crée le schéma sans exécuter `install/consistency.php` (qui modifie le système). Tests périmés corrigés (journaux sans Monolog, état des scénarios en cache, délai des scénarios entier, crons) : 107 tests au vert
- Test de fumée de la connexion (`tests/smoke/login.mjs`, Playwright) : page de connexion, œil du mot de passe, validation par Entrée, arrivée sur le dashboard, aucune erreur console, chemins sensibles en 403
- CI GitHub sur la branche `alpha` : syntaxe PHP (7.4 et 8.4), composer validate et audit, PHPStan, PHPUnit sur MariaDB, test de fumée ; le contrôle ESLint visait la branche `develop` et ne tournait donc jamais

# 4.5.3.17 (Jee-Limad, branche alpha)

## Corrections

- Utilisateurs : la liste « Sessions actives » se remplit de nouveau. Les fichiers de session sont lus directement (ils appartiennent au serveur web), au lieu d'un `sudo cat` refusé par la liste sudo
- Connexion : le nettoyage des sessions expirées (au-delà de 500 sessions) est autorisé dans la liste sudo (`/usr/lib/php/sessionclean`)
- Dépendances npm : l'installation ne bute plus sur le refus de sudo de passer `NODE_OPTIONS` ; la variable est placée avant sudo et seule elle est conservée pour npm (`env_keep`)
- Dépendances yarn : `yarn` ajouté à la liste sudo
- Sauvegarde Samba : `smbclient` tourne sans sudo. Il n'en a pas besoin, et le fichier temporaire d'identifiants n'était pas supprimé (le `sudo rm -f` était refusé) : le mot de passe restait dans le dossier temporaire
- Liste sudo : `ip` autorisé aussi sous `/usr/bin/ip` (emplacement réel sur Debian 13)

# 4.5.3.16 (Jee-Limad, branche alpha)

## Sécurité

- Échappement HTML des valeurs encore affichées brutes : noms et couleurs des objets, équipements et commandes dans l'historique, paquets de la vérification des dépendances, nom et icône du produit (page principale), options du profil dans les vues et la double authentification ; le nom du produit passe en JSON dans le script de la page. Constat repris de l'audit de sécurité du projet Jeedom X (S-02) ; les noms étaient déjà nettoyés à l'enregistrement, ce correctif ferme les autres chemins

## Corrections

- Historique : le groupe « Aucun » (équipements sans objet) avait un attribut HTML non fermé

# 4.5.3.15 (Jee-Limad, branche alpha)

## Sécurité

- Les dossiers cachés (`.git`, `.claude`, `.codex`…) ne sont plus jamais servis par Apache, où qu'ils soient dans l'arborescence (plugins compris) ; seul `.well-known` reste accessible. Jusqu'ici, un fichier PHP placé dans un tel dossier, par exemple une copie de travail du core laissée par un outil de développement dans un plugin, pouvait être exécuté depuis le navigateur

# 4.5.3.14 (Jee-Limad, branche alpha)

## Connexion

- Le bouton œil de la page de connexion affiche de nouveau le mot de passe (le script n'écoutait que des liens, la page affiche un bouton)
- La touche Entrée valide de nouveau la connexion (champs identifiant, mot de passe et code à 2 facteurs), ainsi que les formulaires « mot de passe perdu » et « nouveau mot de passe » ; elle avait disparu avec la reprise de la procédure de mot de passe perdu (4.5.3.9)

# 4.5.3.13 (Jee-Limad, branche alpha)

## Sécurité

- Liste sudo de www-data (`install/sudoers.jeedom`) : les scripts de plugins ne sont plus autorisés que dans `plugins/*/resources/`, comme sur la box en service (avant : tout le dossier `plugins/`). Les scripts de dépendances et d'aide des plugins restent dans `resources/`, selon la convention Jeedom

# 4.5.3.12 (Jee-Limad, branche alpha)

## Designs 3D (repris de Jeedom)

- Un équipement placé sur un design 3D ne provoque plus d'erreur fatale à la recherche de ses utilisations (« Utilisé par », confirmation avant suppression) : appel à une méthode inexistante corrigé ([Détails](https://github.com/jeedom/core/pull/3653), encore ouverte chez Jeedom ; bug établi dans le code du fork)

# 4.5.3.11 (Jee-Limad, branche alpha)

## Sécurité

- `'unsafe-eval'` est réellement retiré de la politique de sécurité (CSP) : le retrait précédent ne touchait que `script-src-attr` et `script-src-elem`, où il est sans effet, et laissait `eval` autorisé par `script-src`. Le seul usage d'`eval` du core (suppression des accents dans les recherches des fenêtres d'insertion) est réécrit sans `eval`

# 4.5.3.10 (Jee-Limad, branche alpha)

## Graphiques (repris de Jeedom)

- Bibliothèque Highstock/Highcharts passée de 10.3.2 à 12.6.0, réduite aux fichiers utilisés (768 fichiers / 13 Mo → 85 fichiers / 3 Mo) ; jsPDF de l'export PDF passe de 2.5.0 à 4.2.1 ([Détails](https://github.com/jeedom/core/pull/3457))
- Export des graphiques en local (sans service externe) et export CSV activés
- Plus de graduation pour une date sans donnée en bout d'axe ; la barre de défilement suit de nouveau son réglage ; noms complets des jours et des mois dans les axes et les infobulles
- La politique de sécurité (CSP) du fork est conservée ; seule l'origine `blob:` est ajoutée aux images pour l'export

# 4.5.3.9 (Jee-Limad, branche alpha)

## Sécurité et comptes (repris de Jeedom)

- Mot de passe perdu : depuis la page de connexion, un lien de réinitialisation valable 5 minutes et à usage unique est envoyé par la commande de notification configurée dans le profil de l'utilisateur ; une demande par IP toutes les 5 minutes, réponse identique que le compte existe ou non ([Détails](https://github.com/jeedom/core/pull/3519))
- Appareils enregistrés (connexion sans double authentification) : durée de vie réglable de 7 à 90 jours (30 par défaut), prolongée à chaque utilisation, nettoyage automatique des appareils expirés ([Détails](https://github.com/jeedom/core/pull/3511))
- Nouveau journal `audit` : connexions, déconnexions, échecs, changements de mot de passe ou de clé API, création et suppression d'utilisateurs ([Détails](https://github.com/jeedom/core/pull/3493)) ; dans le fork, il écrit au niveau info par défaut
- Les cookies de connexion portent le drapeau `secure` aussi en HTTPS direct

## Historique (repris de Jeedom)

- Mode de rétention par commande numérique : dernière valeur du jour ou du mois, ou première et dernière ([Détails](https://github.com/jeedom/core/pull/3401))

## Retrait

- #3605 (détection de Node hors apt, ajoutée en 4.5.3.6) est retirée : la PR est encore ouverte et contestée chez Jeedom, et inutile ici

# 4.5.3.8 (Jee-Limad, branche alpha)

## Interface (repris de Jeedom)

- Redimensionnement des widgets (dashboard, vues, designs) : la fin du redimensionnement déclenche enfin le recalage et l'enregistrement de la position ([#3439](https://github.com/jeedom/core/pull/3439)) ; dans un design zoomé, un widget redimensionné ne déborde plus et le zoom invalide retombe à 1 ([#3441](https://github.com/jeedom/core/pull/3441))
- Designs : widgets d'une zone placés au bon endroit, plus de doublons ([Détails](https://github.com/jeedom/core/pull/3572))
- Tableaux : le tri d'une colonne mélangeant nombres et texte ne casse plus l'ordre ([Détails](https://github.com/jeedom/core/pull/3413))
- Fenêtres et menus : position de la fenêtre principale ([#3359](https://github.com/jeedom/core/pull/3359)), menus contextuels réaffichés correctement ([#3369](https://github.com/jeedom/core/pull/3369)), effacement des notifications limité à la fenêtre concernée ([#3414](https://github.com/jeedom/core/pull/3414))
- Les événements Jeedom sont aussi diffusés en événements JavaScript natifs pour les plugins ([Détails](https://github.com/jeedom/core/pull/3416))
- Recherche dans le sélecteur d'icônes ([Détails](https://github.com/jeedom/core/pull/3477))
- Correctifs JavaScript divers (dashboard, objets, widgets, édition en masse, utilisateurs, scénarios) ([#3318](https://github.com/jeedom/core/pull/3318), [#3326](https://github.com/jeedom/core/pull/3326), [#3333](https://github.com/jeedom/core/pull/3333))
- Interactions, API et designs 3D : plus d'erreur PHP lors du remplacement des tags ([#3407](https://github.com/jeedom/core/pull/3407), [#3408](https://github.com/jeedom/core/pull/3408))

# 4.5.3.7 (Jee-Limad, branche alpha)

## Corrections reprises de Jeedom

- Batterie des équipements : niveau borné entre 0 et 100, valeur non numérique ignorée, alertes recalculées quand on change les seuils et au plus une notification par jour et par niveau ([Détails](https://github.com/jeedom/core/pull/3543))
- La clé API du core générée à la première utilisation enregistre son mode sous la bonne clé (`api::core::mode`) ([Détails](https://github.com/jeedom/core/pull/3623))
- Ports série : les chemins `/dev/serial/by-id` sans nœud `ttyUSB`/`ttyACM` (périphérique passé à un conteneur) sont proposés ([Détails](https://github.com/jeedom/core/pull/3609))
- Chargement des classes : une classe `plugin_xxx` est cherchée dans son propre fichier `xxx.class.php` du plugin ([Détails](https://github.com/jeedom/core/pull/3444))
- Import d'équipement : option pour enregistrer sans relancer les traitements de sauvegarde ([Détails](https://github.com/jeedom/core/pull/3471))

# 4.5.3.6 (Jee-Limad, branche alpha)

## Mises à jour du core

- Les scripts de migration (`install/update/X.php`) suivent la numérotation à 4 chiffres du fork : chaque script est lancé une seule fois, quand le core atteint sa version (`4.5.4.php` à partir de 4.5.4.1), et non plus en avance

## Debian 13 et installation (repris de Jeedom, adapté à Debian 11 à 13)

- Santé : le contrôle « Version OS » accepte Debian 11 à 13 (`os::max` manquait et le faisait échouer) ; le compteur de processus tués par manque de mémoire lit le cgroup dans un conteneur ([Détails](https://github.com/jeedom/core/pull/3483), [#3595](https://github.com/jeedom/core/pull/3595))
- Paquets : liste mise à jour (plus de `software-properties-common`, absent de Debian 13, ni de paquets Python 2), espeak-ng ou espeak, libcurl4t64 ou libcurl4 ([Détails](https://github.com/jeedom/core/pull/3483))
- Le serveur NTP saisi dans la configuration est utilisé par la resynchronisation de l'heure ([Détails](https://github.com/jeedom/core/pull/3483))
- Installation : plus de redémarrage nécessaire (tmpfs `/tmp/jeedom` monté tout de suite, Apache relancé pour les nouveaux groupes), attente du verrou apt/dpkg, droits de `/etc/cron.d`, composer sans `HOME` ([#3544](https://github.com/jeedom/core/pull/3544), [#3535](https://github.com/jeedom/core/pull/3535), [#3537](https://github.com/jeedom/core/pull/3537), [#3612](https://github.com/jeedom/core/pull/3612))
- Gestion des paquets : utilisation d'apt revue, diagnostic d'installation plus clair ([Détails](https://github.com/jeedom/core/pull/3558)) ; Node détecté même installé hors apt ([Détails](https://github.com/jeedom/core/pull/3605))
- Sauvegarde : la sauvegarde du jour n'est plus supprimée pour respecter la taille maximale ([Détails](https://github.com/jeedom/core/pull/3542))
- Les logs ne plantent plus quand la base de données est indisponible au démarrage ([Détails](https://github.com/jeedom/core/pull/3536))
- Migration Debian 13 préparée pour 4.6.3 (`install/update/4.6.3.php`) ([Détails](https://github.com/jeedom/core/pull/3597))

La liste sudo restreinte du fork et les arguments shell échappés sont conservés.

# 4.5.3.5 (Jee-Limad, branche alpha)

## Historique et graphiques (repris de Jeedom)

- Les valeurs lues dans les archives d'historique sont rattachées à la table `historyArch` : les modifier ou les supprimer agit sur la bonne table ([Détails](https://github.com/jeedom/core/pull/3377), PR encore ouverte chez Jeedom)
- Une période (« 1 semaine »…) avec une date de fin se compte à partir de cette date de fin, et non plus d'aujourd'hui ([Détails](https://github.com/jeedom/core/pull/3458))
- Calculs d'historique : l'horodatage sert de clé entière, plus d'avertissement PHP 8.1 sur une clé flottante ([Détails](https://github.com/jeedom/core/pull/3399))
- Graphiques en direct : transformations appliquées et camemberts mis à jour ([Détails](https://github.com/jeedom/core/pull/3434)), échelle Y recalculée et garde-fous ([Détails](https://github.com/jeedom/core/pull/3437)), plus de mise à jour pendant un zoom ([Détails](https://github.com/jeedom/core/pull/3451)), zone en pointillé retirée à l'arrivée d'une nouvelle valeur ([Détails](https://github.com/jeedom/core/pull/3456))
- La valeur d'une commande n'est plus modifiée par son affichage ; balises HTML retirées dans le tableau des commandes ([Détails](https://github.com/jeedom/core/pull/3452))

# 4.5.3.4 (Jee-Limad, branche alpha)

## Sécurité

- Les options d'une mise à jour du core (API `jeedom::update`, centre de mises à jour) sont échappées avant d'être passées à `install/update.php`

## Centre de mises à jour (repris de Jeedom)

- Le message « De nouvelles mises à jour sont disponibles » suit l'état réel : mis à jour après chaque vérification ou mise à jour, retiré quand il n'y a plus rien à faire ([Détails](https://github.com/jeedom/core/pull/3410))
- Une source de mise à jour introuvable ou inactive donne une erreur claire au lieu d'un échec silencieux ([Détails](https://github.com/jeedom/core/pull/3526))
- Changer la source d'un plugin efface les réglages de l'ancienne source (dépôt, jeton GitHub…) ([Détails](https://github.com/jeedom/core/pull/3575))

# 4.5.3.3 (Jee-Limad, branche alpha)

## Sécurité

- Scénarios : un utilisateur non administrateur ne peut plus lister, lire, modifier ni importer des scénarios ou des modèles via l'AJAX ; il garde l'affichage des widgets, leur ordre et le lancement autorisé. L'ordre et la taille envoyés sont assainis ([Détails](https://github.com/jeedom/core/pull/3584))

## Corrections reprises de Jeedom

- Scénarios : un déclencheur entouré d'espaces ou de retours à la ligne est reconnu ([Détails](https://github.com/jeedom/core/pull/3494))
- Scénarios : timeout vide toléré après lecture en base (PHP 8), `save()` renvoie le résultat réel ([Détails](https://github.com/jeedom/core/pull/3393))

# 4.5.3.2 (Jee-Limad, branche alpha)

## Sécurité

- Les mots de passe sont hachés avec l'algorithme natif de PHP (`password_hash`, bcrypt) au lieu de SHA-512 sans sel. Les comptes existants sont migrés automatiquement à leur prochaine connexion, sans changer de mot de passe ; la migration est notée dans le log `audit` ([Détails](https://github.com/jeedom/core/pull/3476))
- La connexion n'accepte plus le hash SHA-512 du mot de passe à la place du mot de passe lui-même ([Détails](https://github.com/jeedom/core/pull/3476))
- La régénération du jeton d'accès d'un utilisateur ne provoque plus de double sauvegarde ([Détails](https://github.com/jeedom/core/pull/3470))

# 4.5.3.1 (Jee-Limad, branche alpha)

Version dérivée de Jeedom 4.5.3 (fork Jee-Limad). Numérotation : version officielle de base + numéro de fork (`4.5.3.1`, `4.5.3.2`…), le nom du fork est dans `core/config/fork`. Les correctifs repris de Jeedom sont liés à leur pull request d'origine.

## Sécurité

- Les sessions sont revérifiées à chaque requête : un compte désactivé, passé en « accès local uniquement » ou rétrogradé perd l'accès sans attendre la fin de sa session ([Détails](https://github.com/jeedom/core/pull/3520))
- L'accès par `localhost` en IPv6 (`::1`) est reconnu comme local, comme `127.0.0.1` : la double authentification n'est plus demandée à tort ([Détails](https://github.com/jeedom/core/issues/3547))
- L'adresse IP du client n'est lue dans `X-Forwarded-For` / `X-Real-IP` que si la requête vient d'un proxy de confiance déclaré (`security::trustedProxies`) ([Détails](https://github.com/jeedom/core/issues/3531))
- Les commandes système (gestion des paquets, processus) protègent leurs arguments contre l'injection shell ([Détails](https://github.com/jeedom/core/pull/3574))
- Le mot de passe Samba n'apparaît plus dans la ligne de commande : il passe par un fichier temporaire protégé, supprimé après usage ([Détails](https://github.com/jeedom/core/pull/3475))
- Le HTML des infobulles est nettoyé, et les liens `javascript:`, `vbscript:` et `data:` y sont retirés ([Détails](https://github.com/jeedom/core/pull/3440))
- Lot de correctifs de fuites de secrets et de contrôles d'accès (configuration, API, utilisateurs) ([#3482](https://github.com/jeedom/core/pull/3482), [#3500](https://github.com/jeedom/core/pull/3500), [#3507](https://github.com/jeedom/core/pull/3507), [#3576](https://github.com/jeedom/core/pull/3576), [#3580](https://github.com/jeedom/core/pull/3580))
- La modale widget en mobile applique les mêmes contrôles d'accès que sur ordinateur ([Détails](https://github.com/jeedom/core/pull/3538))
- Correctifs d'audit : traversée de chemin (modèles de scénarios), injection shell, XSS et CRLF dans les utilitaires PHP, `unsafe-eval` retiré de la CSP, `.git`/`.ssh` exclus du `chmod` de remise en ordre des droits
- Modèle fail2ban optionnel et guide `docs/SECURITY-HARDENING.md`

## Dashboard alternatif dashx

- Nouveau dashboard `dashx` avec mise à jour en temps réel (SSE)
- Les droits de l'utilisateur s'appliquent aux commandes et aux équipements affichés
- Un code d'accès et une confirmation sont exigés avant d'exécuter une action

## Corrections reprises de Jeedom

- Scénarios : délais différés fractionnaires, cibles d'annulation manquantes, liens d'objet invalides des scénarios désactivés ([#3617](https://github.com/jeedom/core/pull/3617), [#3637](https://github.com/jeedom/core/pull/3637))
- Événements et listeners : lecture des options, abonnements vidés, conservation des événements lors des conversions JSON ([#3615](https://github.com/jeedom/core/pull/3615), [#3624](https://github.com/jeedom/core/pull/3624))
- Commandes et variables : références de commandes conservées dans les options JSON, notifications de variables entre portées ([#3620](https://github.com/jeedom/core/pull/3620), [#3619](https://github.com/jeedom/core/pull/3619))
- Résumés d'objets à jour après l'enregistrement d'un objet ([#3618](https://github.com/jeedom/core/pull/3618))
- Plugins et mises à jour : état des équipements après désactivations répétées, protections de relance actives par défaut, mises à jour bloquées exclues du compteur, version des dépendances alternatives conservée ([#3625](https://github.com/jeedom/core/pull/3625), [#3626](https://github.com/jeedom/core/pull/3626), [#3627](https://github.com/jeedom/core/pull/3627), [#3622](https://github.com/jeedom/core/pull/3622))
- Base de données : succès des écritures et suppressions renvoyé, opérateurs de filtre reconnus seulement en préfixe, valeurs par défaut du schéma préservées, différences de clés primaires détectées et réparées ([#3633](https://github.com/jeedom/core/pull/3633), [#3634](https://github.com/jeedom/core/pull/3634), [#3635](https://github.com/jeedom/core/pull/3635), [#3636](https://github.com/jeedom/core/pull/3636))
- Utilitaires : sélection JSON vide, marqueur de chiffrement reconnu seulement en préfixe, valeurs nulles préservées à l'import d'objets ([#3629](https://github.com/jeedom/core/pull/3629), [#3630](https://github.com/jeedom/core/pull/3630), [#3628](https://github.com/jeedom/core/pull/3628))
- Timeline : sélection littérale des dossiers, dédoublonnage avant la rétention ([#3631](https://github.com/jeedom/core/pull/3631), [#3632](https://github.com/jeedom/core/pull/3632))
- Messages : décodage des apostrophes ([#3621](https://github.com/jeedom/core/pull/3621))

## Interface et thèmes

- Nouveaux thèmes coreX_Blue, coreX_Zinc et tailwind ; couleurs des thèmes en design tokens (oklch), sans conflit entre thèmes
- Boutons : liens `a.btn` remplacés par de vrais boutons, styles sémantiques homogènes
- Mobile : connexion tactile, tableaux responsives, logs lisibles
- Corrections : cases à cocher, lecture des couleurs `rgb()`, rafraîchissement des tables, fenêtre de configuration
- Bouton de redémarrage d'Apache dans l'onglet Système de l'administration
- CSS servi depuis les sources (fichiers minifiés supprimés)

## Performances et système

- moment.js (360 Ko) remplacé par day.js (22 Ko) ; requête N+1 du dashboard corrigée
- Debian 13 : synchronisation de l'heure par chrony
- Scripts PHP en arrière-plan : erreurs `sudo` corrigées (cohérence, restauration, nettoyage de la base, découpage des logs)

# 4.5.3

- Diverses corrections de bugs et optimisations
- Mise à jour dans les contrôles de version
- Mise à jour du nommage des ports de communication ([Détails](https://github.com/jeedom/core/issues/3210))
- Limitation de la taille maximale des fichiers de logs ([Détails](https://github.com/jeedom/core/pull/3045))
- Ajout du contenu de la page "Santé" aux demandes d'assistance communautaire ([Détails](https://github.com/jeedom/core/pull/3224))
- [Développeurs] Ajout de la prise en charge de configurations spécifiques au matériel via un fichier `core/config/specific.config.ini` dans le dossier du plugin ([Détails](https://github.com/jeedom/core/issues/3218))
- [Développeurs] Ajout de la méthode `config::byValue($_value, string $_key = null)`([Détails](https://github.com/jeedom/core/pull/3212/changes/559a010))

# 4.5.2

- Mise à jour indispensable qui corrige un bug sur la vérification de la date empêchant tout lancement de scénario ou de tâche planifiée.

# 4.5.1

- Le déclencheur de scénarios `#user_connect#` inclut dorénavant le tag `#trigger_value#` qui renseigne le nom de l'utilisateur venant de se connecter ([Détails](https://github.com/jeedom/core/pull/3109))
- Montée de version de nodejs 20 vers 22 ([Détails](https://github.com/jeedom/core/issues/3147))
- La sauvegarde se fera maintenant a une heure aléatoire entre 00:10 et 9:59
- Correction d'un warning sur les valeurs de tags null

# 4.5

- [Développeurs] Ajout de la fonction `$listener->removeEvent($_id)`
- Possibilité de rendre les colonnes des tableaux redimensionnables (seulement la liste des variables pour le moment ça sera étendu à d'autres tables si besoin) [LIEN](https://github.com/jeedom/core/issues/2499)
- Ajout d'une alerte si l'espace disque de jeedom est trop faible (la vérification se fait une fois par jour) [LIEN](https://github.com/jeedom/core/issues/2438)
- Ajout d'un bouton sur la fenêtre de configuration d'une commande au niveau du champ de calcul de valeur pour aller chercher une commande [LIEN](https://github.com/jeedom/core/issues/2776)
- Possibilité de masquer certains menus pour les utilisateurs aux droits limités [LIEN](https://github.com/jeedom/core/issues/2651)
- Les graphiques se mettent à jour automatiquement lors de l'arrivée de nouvelles valeurs [LIEN](https://github.com/jeedom/core/issues/2749)
- Jeedom ajoute automatiquement la hauteur de l'image lors de la création des widgets pour éviter les soucis de chevauchement en mobile [LIEN](https://github.com/jeedom/core/issues/2539)
- Refonte de la partie backup cloud [LIEN](https://github.com/jeedom/core/issues/2765)
- [Développeurs] Mise en place d'un système de queue pour l'exécution d'actions [LIEN](https://github.com/jeedom/core/issues/2489)
- Les tags des scénarios sont maintenant propres à l'instance du scénario (si vous avez deux lancements de scénarios très proches, les tags du dernier n'écrasent plus le premier) [LIEN](https://github.com/jeedom/core/issues/2763)
- Changement sur la partie trigger des scénarios : [LIEN](https://github.com/jeedom/core/issues/2414)
  - ``triggerId()`` est maintenant deprecated et sera retiré dans les futures mises à jour du core. Si vous avez ``triggerId() == 587`` il faut le remplacer par ``#trigger_id# == 587``
  - ``triggerValue()`` est maintenant deprecated et sera retiré dans les futures mises à jour du core. Si vous avez ``triggerValue() == 10`` il faut le remplacer par ``#trigger_value# == 10``
  -  ``trigger()`` est maintenant deprecated et sera retiré dans les futures mises à jour du core. Si vous avez ``trigger(#[objet][equipement][commande]#)`` il faut le remplacer par ``#trigger_name# == '[objet][equipement][commande]'``
  - ``#trigger#`` : Peut être :
    - ``api`` si le lancement a été déclenché par l'API,
    - ``TYPEcmd`` si le lancement a été déclenché par une commande, avec TYPE remplacé par l'id du plugin (ex virtualCmd),
    - ``schedule`` s'il a été lancé par une programmation,
    - ``user`` s'il a été lancé manuellement,
    - ``start`` pour un lancement au démarrage de Jeedom.
  - ``#trigger_id#`` : Si c'est une commande qui a déclenché le scénario alors ce tag prend la valeur de l'id de la commande qui l'a déclenché
  - ``#trigger_name#`` : Si c'est une commande qui a déclenché le scénario alors ce tag prend la valeur du nom de la commande (sous forme '[objet][équipement][commande]'). Notez qu'en utilisant la syntaxe : ``#trigger_name# == '[objet][equipement][commande]'``, en cas de modification de nom de votre objet ou équipement ou commande, ce ne sera pas mis à jour automatiquement dans votre code.
  - ``#trigger_value#`` : Si c'est une commande qui a déclenché le scénario alors ce tag prend la valeur de la commande ayant déclenché le scénario
  - ``#trigger_message#`` : Message indiquant l'origine du lancement du scénario
- Amélioration de la gestion des plugins sur github (plus de dépendances à une librairie tierce) [LIEN](https://github.com/jeedom/core/issues/2567)
- Suppression de l'ancien système de cache. [LIEN](https://github.com/jeedom/core/pull/2799)
- Possibilité de suppression les blocs DANS et A en attente d'un autre scénario [LIEN](https://github.com/jeedom/core/pull/2379)
- Correction d'un bug dans Safari sur les filtres avec accents [LIEN](https://github.com/jeedom/core/pull/2754)
- Correction d'un bug sur la génération des informations *generic type* dans les scénarios [LIEN](https://github.com/jeedom/core/pull/2806)
- Ajout d'une confirmation lors de l'ouverture de l'accès support depuis la page de gestion des utilisateurs [LIEN](https://github.com/jeedom/core/pull/2809)
- Amélioration du système de cron pour éviter quelques ratés de lancement [LIEN](https://github.com/jeedom/core/commit/533d6d4d508ffe5815f7ba6355ec45497df73313)
- Ajout dans l'assistant de condition des scénarios des conditions *supérieur ou égal* et *inférieur ou égal* [LIEN](https://github.com/jeedom/core/issues/2810)
- Possibilité d'exclure des commandes de l'analyse des commandes mortes [LIEN](https://github.com/jeedom/core/issues/2812)
- Correction d'un bug sur la numérotation du nombre de lignes des tableaux [LIEN](https://github.com/jeedom/core/commit/0e9e44492e29f7d0842b2c9b3df39d0d98957c83)
- Ajout d'openstreetmap.org dans les domaines externes autorisés par défaut [LIEN](https://github.com/jeedom/core/commit/2d62c64f0bd1958372844f6859ef691f88852422)
- Mise à jour automatique du fichier de sécurité apache lors de la mise à jour du core [LIEN](https://github.com/jeedom/core/issues/2815)
- Correction d'un warning sur les vues [LIEN](https://github.com/jeedom/core/pull/2816)
- Correction d'un bug sur la valeur du select du widget par défaut [LIEN](https://github.com/jeedom/core/pull/2813)
- Correction d'un bug si une commande dépasse son min ou son max la valeur passait à 0 (au lieu du min/max) [LIEN](https://github.com/jeedom/core/issues/2819)
- Correction d'un bug d'affichage du menu réglage dans certaines langues [LIEN](https://github.com/jeedom/core/issues/2821)
- Possibilité dans les déclencheurs programmés des scénarios d'utiliser des calculs/commandes/tags/formules donnant en résultat l'heure de lancement sous la forme Gi (heures sans zero initial et minutes, exemple pour 09h15 => 915 ou pour 23h40 => 2340) [LIEN](https://github.com/jeedom/core/pull/2808)
- Possibilité de mettre une image personnalisée pour les équipements dans les plugins (si le plugin le supporte), cela se fait dans la configuration avancée de l'équipement [LIEN](https://github.com/jeedom/core/pull/2802) [LIEN](https://github.com/jeedom/core/pull/2852)
- Ajout du nom de l'utilisateur qui a lancé le scénario dans le tag ``#trigger_value#`` [LIEN](https://github.com/jeedom/core/pull/2382)
- Correction d'une erreur qui pouvait arriver en quittant le dashboard avant la fin du chargement de celui-ci [LIEN](https://github.com/jeedom/core/pull/2827)
- Correction d'un bug sur la page de remplacement lors d'un filtre sur les objets [LIEN](https://github.com/jeedom/core/issues/2833)
- Amélioration de l'ouverture du changelog du core sous iOS (plus dans une popup) [LIEN](https://github.com/jeedom/core/issues/2835)
- Amélioration de la fenêtre de création avancée de widget [LIEN](https://github.com/jeedom/core/pull/2836)
- Amélioration de la fenêtre de configuration avancée des commandes [LIEN](https://github.com/jeedom/core/pull/2837)
- Correction d'un bug sur la création de widget [LIEN](https://github.com/jeedom/core/pull/2838)
- Correction d'un bug sur la page scénario et la fenêtre d'ajout d'actions qui pouvait ne plus fonctionner [LIEN](https://github.com/jeedom/core/issues/2839)
- Correction d'un bug qui pouvait changer l'ordre des commandes lors de l'édition du dashboard [LIEN](https://github.com/jeedom/core/issues/2841)
- Correction d'un erreur javascript sur les historiques [LIEN](https://github.com/jeedom/core/issues/2840)
- Ajout d'une sécurité sur l'encodage json en ajax pour éviter les erreurs dues à des caractères invalides [LIEN](https://github.com/jeedom/core/commit/0784cbf9e409cfc50dd9c3d085c329c7eaba7042)
- Si une commande d'un équipement est de type générique "Batterie" et a pour unité "%" alors le core va automatiquement affecter le niveau de batterie de l'équipement à la valeur de la commande [LIEN](https://github.com/jeedom/core/issues/2842)
- Amélioration des textes et correction de fautes [LIEN](https://github.com/jeedom/core/pull/2834)
- Lors de l'installation de dépendances npm le cache est nettoyé avant [LIEN](https://github.com/jeedom/core/commit/1a151208e0a66b88ea61dca8d112d20bb045c8d9)
- Correction d'un bug sur les plan 3d pouvant bloquer complètement la configuration [LIEN](https://github.com/jeedom/core/pull/2849)
- Correction d'un bug sur la fenêtre d'affichage des historiques [LIEN](https://github.com/jeedom/core/pull/2850)
- Possibilité de choisir le port d'écoute d'Apache en mode docker [LIEN](https://github.com/jeedom/core/pull/2847)
- Correction d'un warning lors d'une sauvegarde sur la table event [LIEN](https://github.com/jeedom/core/issues/2851)
- Ajout d'un nom d'affichage (display name) pour les objets [LIEN](https://github.com/jeedom/core/issues/2484)
- Ajout d'un bouton pour supprimer les historiques et évenements de la timeline dans le futur [LIEN](https://github.com/jeedom/core/issues/2415)
- Correction d'un soucis sur les commandes de type select dans les designs [LIEN](https://github.com/jeedom/core/issues/2853)
- Possibilité d'indiquer qu'un équipement n'a pas de batterie (en cas de mauvaise remontée) [LIEN](https://github.com/jeedom/core/issues/2855)
- Refonte de l'écriture dans les logs, suppression de la bibliothèque monolog (attention l'option d'envoi des logs dans syslog n'est plus disponible pour le moment, si la demande est forte nous verrons pour la remettre) [LIEN](https://github.com/jeedom/core/pull/2805)
- Meilleure gestion du niveau de log des sous log des plugins [LIEN](https://github.com/jeedom/core/issues/2860)
- Suppression du dossier vendor (utilisation de composer de manière normale), permet de réduire la taille du core [LIEN](https://github.com/jeedom/core/commit/3aa99c503b6b1903e6a07b346ceb4d03ca3c0c42)
- Les paramètres spécifiques des widgets peuvent maintent être traduits [LIEN](https://github.com/jeedom/core/pull/2862)
- Correction d'un bug sous mac sur les designs lors d'un clic droit [LIEN](https://github.com/jeedom/core/issues/2863)
- Ajout de widget badge pour les commandes de type texte [LIEN](https://github.com/jeedom/core/issues/2864)
- Amélioration du systeme de lancement des scénarios programmés [LIEN](https://github.com/jeedom/core/issues/2875)
- Amélioration des messages d'erreur d'exception si le niveau de log est debug [LIEN](https://github.com/jeedom/core/issues/2886)
- Sur la page de remplacement possibilité de demander la désactivation de l'équipement [LIEN](https://github.com/jeedom/core/issues/2893)
- Lors d'une mise à jour la sauvegarde avant prend maintenant en compte les exclusions des plugins [LIEN](https://github.com/jeedom/core/commit/22aa19b85028b0de6f7d3028ae0424d4f238f7df)
- Si un plugin est en beta mais n'a pas de changelog beta alors le centre de mise à jour renverra vers le changelog stable [LIEN](https://github.com/jeedom/core/commit/2af7b0a4d8680f68810cf9d07c657c51fe9e40bd)
- Ajout d'une alerte si la version de debian est 10 ou moins [LIEN](https://github.com/jeedom/core/issues/2912)
- Correction d'une erreur de mise à jour DB sur la table cache [LIEN](https://github.com/jeedom/core/commit/a21f3498195f0003c5ead7cd5e8589f1c77c1c06)
- Si la page d'équipement a un élément img_device (balise de type img) alors le core peut lui même configurer l'url pour afficher la bonne image d'équipement (en reprenant celle de la page de présentation de tous les équipements du plugin) [LIEN](https://github.com/jeedom/core/commit/07708ba4cbed982af968919dac3e406707867417)
- Correction d'un bug avec la fonction time_diff [LIEN](https://github.com/jeedom/core/issues/2915)
- Correction de bug sur la gestion de dépendances composer [LIEN](https://github.com/jeedom/core/issues/2920)
- En cas de commande vide Jeedom force le retour en fonction du sous type de la commande (donc 0 pour numerique et binaire) [LIEN](https://github.com/jeedom/core/commit/442d47246373e4f52b1dde7d1c7fdc9f67ea143e)
- Prise en charge des évènements personnalisés de type #pluginClass::*# ou #pluginClass::customId# [LIEN](https://github.com/jeedom/core/pull/2964)
- Ajout d'un bouton de mise à jour sur la ligne "core" en plus de celui en haut à droite [LIEN](https://github.com/jeedom/core/pull/2974)
- Correction de l'écran "package" au niveau des packages python2 [LIEN](https://github.com/jeedom/core/pull/2973)
- Correction d'un bug lors de la mise à jour des équipements sur la page de batterie [LIEN](https://github.com/jeedom/core/pull/3008)
- La vérification de la connexion réseau est désormais effectuée de manière aléatoire toutes les 10 minutes afin d'éviter que toutes les box Jeedom ne tentent de se reconnecter simultanément en cas de microcoupure.
- Correction du système de file d'attente sur la partie DB [LIEN](https://github.com/jeedom/core/pull/3051).

>**IMPORTANT**
>
> Dû à la refonte des logs et la réinternalisation de bibliothèques, lors de la mise à jour vous pouvez avoir une erreur type ``PHP Fatal error`` (rien de grave) il suffit de relancer la mise à jour.

>**IMPORTANT**
>
> La restauration d'un backup 4.4 peut dans certains cas finir par des erreurs dans l'interface web. Rien de grave cela peut facilement se corriger il suffit de faire : `cd /tmp;wget https://github.com/jeedom/core/archive/refs/tags/4.4.20.zip;unzip 4.4.20.zip;cd core-4.4.20;cp -rf * /var/www/html/;rm -rf /tmp/master.zip;rm -rf /tmp/core-4.4.20;`. Vous pouvez lancer cette commande depuis l'interface rescue de jeedom (ajouter `&rescue=1` dans l'url), ou directement en ssh.
