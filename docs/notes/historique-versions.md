# Historique des versions et des lots

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## App bureau (2026-08-12)

- `neutroncore-app.sh` : fenetre `google-chrome --app` (instance unique, focus
  Hyprland si deja ouverte). Entree Wofi/Rofi : `~/.local/share/applications/neutroncore.desktop`.
- Endpoints v2 : DELETE /tracking/sessions/{id}, POST /qbit/torrents/{hash}/delete,
  GET /arr/movies|series, GET /launcher/browse, GET /system/journal, POST /tv/app.
- Chat Lyra : lecteur JSON-lines bufferise maison (_LineReader) — ne PAS revenir
  a socket.makefile, il casse apres un timeout.

## v3 (2026-08-12)
- 7 themes (data-theme sur :root, tokens dans styles.css), reglages localStorage (lib/settings.ts, ecran Parametres)
- Scrollbar auto-masquee (classe html.scrolling), responsive <560px
- LyraPanel toujours monte (hidden CSS) : badge non-lu anime + Notification API ; bulles larges en .bub.pre scrollables
- Demandes : saisons/qualite/langue + watchlist maison ($NEUTRONCORE_STATE/watchlist.json)
- Updates systeme : dnf check-update (cache $NEUTRONCORE_STATE/system_updates.json), download-only des paquets surs
- Ambilight : modes JointSpace FOLLOW_VIDEO/FOLLOW_AUDIO/LOUNGE_LIGHT/OFF (pas les libelles courts)

## v4 (2026-08-13)
- Mascottes ASCII (src/mascots.json, 15 fast lyra + 15 slow ephaistos/hestia, 6 etats animes) :
  composant Mascot.tsx + bus lib/mascotBus.ts (onLyraEvent mappe les evenements SSE vers les etats).
  Chaine sur l'accueil + miniatures dans le chat. Choix/toggles dans parametres.
- Scenes ambiance en carres : GET /hue/scenes/{id}/preview (couleurs via lib/huecolor.py, teste),
  mini-piece RoomPreview (positions entertainment), LED glow .scene-sq.on::after.
- /hue/lights renvoie la couleur hex (teinte pleine luminosite) ; sliders bri par lumiere.
- 4 animations de notif lyra (pulse/shake/ring/toast) choisies dans parametres avec apercu.
- Portage TUI Lyra des mascottes : a faire cote projet lyra (les frames sont dans mascots.json).

## v5 (2026-08-17) — accueil du nouvel arrivant
- **Animation de lancement** (`components/BootSplash.tsx`) : allumage du réacteur (CSS)
  puis wordmark ASCII figlet *slant* en dégradé et log de boot qui affiche
  l'installation RÉELLE (services up/total, daemon Lyra, serveurs MCP branchés).
  Passable au clic ou à la touche, respecte `prefers-reduced-motion`.
  Réglage `bootAnim` (défaut activé) dans paramètres > démarrage & aide.
- **Animation de retour** (`components/WelcomeBack.tsx`, 2026-08-23) : version
  courte (~1,8 s) jouée quand l'app est rouverte moins de 4 h après. Halo qui
  respire, mascotte choisie en état « ok », salutation selon l'heure (bon retour
  / te revoilà / bonsoir / « encore debout ? » la nuit) et temps écoulé depuis
  la dernière visite. Réglage `welcomeAnim`.
- Aiguillage dans `pickIntro()` (App.tsx) : première ouverture ou absence de
  plus de 4 h → séquence complète ; retour rapide → salut court ; chaque intro
  se désactive séparément. `neutroncore_last_visit` horodate la visite,
  `neutroncore_force_intro` permet le rejeu depuis les réglages (trois boutons :
  revoir le lancement / le retour / le tutoriel).
- **Tours guidés** (`components/Tour.tsx`) : deux tours — `main` (bienvenue,
  accueil, mode télé, paramètres) et `settings` (thèmes, affichage, mascottes,
  démarrage, puis galerie de choix de mascotte avec aperçu des 5 humeurs).
  Le tour principal propose le second à sa dernière page (`offer: 'settings'`).
  **Une mascotte narratrice différente par page** (champ `mascot`).
  Zone éclairée NETTE : le voile flouté est percé par un `mask-image` radial
  centré sur la cible (variables `--mx/--my/--mw/--mh` inline) ; le halo ne
  porte plus l'assombrissement (plus de `box-shadow: 0 0 0 9999px`). Le halo suit un élément réel via
  sélecteur CSS ; l'étape mode télé bascule vraiment l'affichage. Drapeau
  `neutroncore_tour_v1` en localStorage, relançable depuis les paramètres.
  Cible du bouton télé : attribut `data-tour="tv"` (robuste si un autre bouton
  apparaît dans la topbar).
- **Aide par écran** : `PageTitle` accepte `help="<clé>"` et affiche un bouton `?`
  qui ouvre le contenu de `lib/help.ts` (11 écrans couverts). Le point doré du
  titre est porté par `.ptitle .t::after` pour rester collé au texte.
- Wordmark ASCII : figlet `small` était illisible en JetBrains Mono (traits qui
  fusionnent) — `slant` en graisse 400 est net.

## Tour v2 (2026-08-18)
- Page bienvenue : presente aussi Lyra (chef d'orchestre : choisit le modele,
  traduit la phrase en commande, fait confirmer, execute). Centree AUSSI sur
  telephone (`.tour-card.center` echappe a l'ancrage bas de la media query).
- Rappel visuel : `hintHelp` sur une etape ajoute `.tour-hint-help` sur :root ;
  les boutons `?` passent au-dessus du voile (z-index 195) et pulsent en degrade.
  Repond au cas "le texte parle du ? mais rien ne le montre".
- **Bug du zoom** : en mode tele (`zoom:1.35` au-dessus de 980px),
  getBoundingClientRect renvoie des coordonnees VISUELLES qui etaient reposees
  dans le calque lui-meme zoome -> halo decale (pointait a cote sur ordinateur,
  juste sur telephone ou le zoom vaut 1). Fix : diviser par le zoom du root.
- Curseur anime (`pointer: true`) : part du centre de l'ecran, glisse vers la
  cible (transition .85s) puis joue un anneau de clic en boucle.
- Transitions : le contenu de la carte est remonte a chaque etape (`key`) avec
  une entree laterale dont le sens suit suivant/retour (etat `dir`).
- Textes : mode tele reformule (le bouton devient "quitter tele"), etape
  mascottes ecrite a la premiere personne par la mascotte (moi / Ephaistos).

## Lot 1 des nouveaux volets (2026-10-06)
- **Dialogues maison** : plus aucun `window.confirm` / `window.alert`. `lib/dialog.ts`
  (`confirmDialog`, `ask` avec case a cocher ou `single`, `toast`) rendu par
  `components/Dialogs.tsx`. Entree n'est PAS interceptee : le focus demarre sur
  « annuler » pour une action `danger`. Une meme question ne s'empile pas deux fois.
- **Telecommande** (`components/Remote.tsx`, ecran ambiance) : POST /tv/key
  (liste fermee `TV_KEYS` dans `routers/tv.py`), /tv/app, /tv/source (entree du
  Denon). La carte prend le focus : fleches, Entree, Retour arriere, Espace.
- **Manquants** (`components/Missing.tsx`, onglet de films & series) :
  GET /arr/missing (episodes avec `series_id`, regroupes par `lib/missing.ts`)
  et POST /arr/search. Un film pas encore sorti n'a pas de bouton « relancer ».
- **Services** (`components/Services.tsx`, ecran outils) : clic = demarrer ou
  arreter, seulement si `controllable` (vrai quand un jeton `service_stop_<nom>`
  existe cote API). Toujours avec X-Confirm.
- Volets ecartes par choix : ventilateur, pairs d'un torrent.

## Lot 2 des nouveaux volets (2026-10-06)
- **Alertes typees** : chaque alerte de GET /system/alerts porte `kind` (disk,
  unit, backup, rotation, memory, agenda) et `key` (identite stable, sans le
  pourcentage). L'accueil lit `kind` ; ne plus tester le texte du titre.
- **Centre de notifications** : cloche dans la barre du haut + tiroir
  (`components/NotifCenter.tsx`, mise en forme `lib/notifs.ts`). Cote API,
  `routers/notifications.py` + `lib/notif_center.py` (teste), fil borne a 300
  entrees dans `$NEUTRONCORE_STATE/notifications.json`. Un veilleur (tache du
  lifespan, 60 s) journalise l'apparition, l'aggravation et la resolution des
  alertes meme sans interface ouverte ; le hook des sessions Claude y ajoute
  « attend ta reponse » et « reponse prete » (une ligne par session, comptee
  xN tant qu'elle n'est pas lue). Vider = jeton `notifications_clear`.
- **Palette de commandes** (Ctrl+K ou bouton « chercher ») :
  `components/Palette.tsx`, classement `lib/palette.ts` (teste), registre
  `lib/commands.tsx` (ecrans, mode tele, themes, scenes Hue, TV, favoris du
  lanceur, liens). Etoile ou Ctrl+D = favori (`neutroncore_palette_favs` en
  localStorage) ; les favoris passent en tete et s'affichent en « raccourcis »
  sur l'accueil (`components/HomeShortcuts.tsx`). Ajouter une commande = une
  entree dans `buildCommands`, avec un `id` stable (c'est la cle du favori).

## Lot 3 des nouveaux volets (2026-10-06)
- **Plan de piece** (ecran `plan`, groupe maison) : `screens/Plan.tsx` +
  `components/RoomPlan.tsx` (SVG en centimetres, glisser-deposer par pointer
  events), geometrie pure `lib/plan.ts` (testee). Lit et ecrit GET/PUT /plan
  (voir « Plan de piece : propriete de neutroncore »). Rien n'est ecrit avant
  « enregistrer ». Piege de nommage herite : `roomDims.h` = PROFONDEUR,
  `roomDims.d` = HAUTEUR. Cote API, `validate_update` refuse NaN, infini et
  dimensions hors 100-3000 cm.
- **Ambilight et TV** : POST /screens/ambihue (associer l'Ambilight aux lampes Hue) et
  GET /screens/measured (couleurs mesurees par la TV, filtrees en #rrggbb),
  interroge toutes les 3 s seulement quand « couleurs de la tv en direct » est
  active.
- **Routines** : `components/Routines.tsx` + `RoutineEditor.tsx` sur l'ecran
  ambiance, aussi dans la palette (`routine:<id>`). Cote API
  `routers/routines.py` + `lib/routines.py` (teste) : catalogue FERME d'actions
  (scene Hue, lumieres, TV, ampli, attente), aucune commande libre ; volume de
  l'ampli plafonne a `DENON_MAX`. Une etape en echec n'arrete pas les
  suivantes. Planification facultative (heure + jours) executee par un
  planificateur du lifespan (30 s), fenetre de 10 min pour ne pas rejouer une
  routine du matin apres un redemarrage le soir ; un passage planifie est
  toujours trace dans le centre de notifications. Ajouter une action = une
  entree dans `ACTIONS` + une branche dans `_execute`.
- Apres revue du lot 3 : POST /routines/{id}/run repond aussitot et execute en
  tache de fond (`running` puis `last` dans GET /routines, suivi par
  `lib/routineRun.ts`) ; les routines sont REVALIDEES a chaque lecture du
  fichier (une routine editee a la main hors bornes est mise de cote, jamais
  executee). `components/NumField.tsx` : champ nombre valide a la sortie ou a
  Entree — ne pas borner un champ controle a chaque frappe, la saisie devient
  impossible. `lib/navGuard.ts` : un ecran avec un brouillon (plan) fait
  confirmer avant tout changement d'ecran, retour ou mode tele.

## Preparation du push (2026-10-15)
- Demo : la lumiere 3d a son propre fichier de donnees `src/mock/data/lumiere.ts`, qui RETIENT les
  modifications du pad, des sets et des reglages communs (en memoire, jusqu'au rechargement). Le pad de
  depart recopie `lib/spatial.scenes_de_depart` de l'API (memes identifiants), plus un exemple de reglages
  propres a chaque effet sur « vague de fond ». Changer le pad de depart = les deux fichiers.
- Tutoriel : page « les sections » (les quatre groupes du menu et les nouveaux ecrans), entre l'accueil et
  le mode tele. Le texte de bureau doit tenir dans 900 px de haut : verifie a 1400x900 et 390x844.
- README : tableau des ecrans et elements facultatifs ranges par groupe du menu.
