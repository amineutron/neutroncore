# Atelier 3d

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## Atelier 3d (2026-10-11) — le projet modelisation-3d dans neutroncore
Non commite (branche `feat/atelier-3d`) : l'utilisateur valide d'abord.
- **But** : `$DEV_ROOT/modelisation-3d` (pipeline build123d + boucle d'agents
  `/boucle-3d`) devient une section du hub, comme les MCP. neutroncore lit ses
  sorties, il ne les recalcule pas.
- **API** : `routers/modelisation.py` + `lib/modelisation.py` (ecrits par une
  autre session : modeles, jeu d'une iteration, fichiers, archive, pipeline,
  decoupe) et `routers/modelisation_boucle.py` + `lib/modelisation_boucle.py`
  (lancer une iteration). Racine : variable `MODELISATION_ROOT`.
- **Ecran** `screens/Atelier.tsx`, composants `components/atelier/` :
  `Viewer` (vue 3D), `PieceList`, `ControlsBar`, `IterationsPanel`,
  `Materials`, `Montage`. Logique pure et testee dans `lib/atelier.ts` ;
  tout three.js est dans `lib/atelierScene.ts`, charge a l'ouverture de
  l'ecran seulement (bloc separe d'environ 570 Ko).
- **Trois etats par piece** : affichee, fantome (opacite faible, aretes a la
  couleur de la piece), cachee. Clic sur une piece = menu sur place ; Ctrl,
  Maj ou « selection multiple » pour en prendre plusieurs. Focus = selection
  nette, reste en fantome. Eclate global ou autour de la selection. Une piece
  fantome laisse passer le clic vers une piece affichee derriere elle.
- **Familles** : les composants sont regroupes par cle de nomenclature
  (`familyOf` : `vis_bcd` -> `vis`). Les gabarits de controle sont caches au
  depart.
- **Controles** : bandeau d'une ligne (decomptes par nature), deployable en
  liste filtrable. « voir » retrouve les pieces nommees dans le controle.
- **Iterations** : chaque demande est conservee dans
  `sorties/<modele>/demandes.json` avec les pieces designees et les iterations
  de reference. Lancer = `POST /modelisation/{modele}/boucle` (jeton
  `modelisation_boucle`) : le texte est ecrit dans un fichier, et la commande
  ne contient que des chemins valides (`$(cat fichier)`), jamais le texte.
  La session Claude Code s'ouvre dans une kitty rangee sur l'espace Hyprland
  `special:atelier` (visible a la demande : `POST /modelisation/atelier/
  montrer`) et se suit dans l'ecran par `SessionChat`.
- **Materiaux** : `specs/<modele>.prix.yaml` (cote modelisation-3d) =
  `{releve_le, devise, note, articles: {<cle>: {nom_recherche, conditionnement,
  prix_lot_min, prix_lot_max, plateformes, confiance, remarque, inclus}}}`.
  Un prix non constate reste `null` : on n'estime jamais. Le total est une
  fourchette de lots, hors impression et hors port.
- **Montage pas a pas** : `montageSteps` fait apparaitre les pieces que chaque
  etape de la fiche cite ; celles qu'aucune etape ne nomme arrivent a la fin.
- **Videos** : « video (tour) » et « video (montage) » enregistrent la toile
  (MediaRecorder, webm) telle qu'elle est, coupe et eclate compris.
- **Reponses de Claude** : `lib/markdown.ts` (analyse pure, testee) +
  `components/Markdown.tsx`. Tableaux dans un cadre defilant, schemas et
  arborescences en chasse fixe sans cesure, listes avec leur numero d'origine,
  liens limites a http(s). Les propositions d'une question sont des cartes a
  toucher (`.cs-choice`). Tout nouveau cas mal rendu = un test d'abord.
- **Piege de verification** : pour charger la vraie app dans un navigateur de
  test sans exposer la cle, passer par un relais local en lecture seule qui
  ajoute l'en-tete (jamais la cle dans un script de test).


## Atelier 3d, deuxieme passe (2026-10-12) — montage anime, videos, projets
Non commite (branche `feat/atelier-3d`).
- **Montage en gestes courts** (`lib/atelierMontage.ts`, teste sur la vraie fiche) :
  `splitEtape` coupe une phrase de la fiche sur « puis », « ; » et les verbes
  qui s'enchainent ; parentheses et suite de « : » deviennent l'astuce.
  `montageSteps` place chaque piece au geste qui la nomme le mieux (nom propre
  = 2, objet du geste = 3, precision = 1) ; a egalite, une piece imprimee va a
  sa premiere mention, un composant pres des pieces sures de l'etape ; une piece
  que rien ne nomme rejoint celle qu'elle touche et est signalee « deduite ».
  La fiche peut aussi donner des etapes structurees `{titre, astuce, pieces}` :
  elles sont prises telles quelles (c'est la voie exacte, a faire produire par
  la boucle). Une fiche mal formee ne casse rien.
- **Geste rejoue en boucle** : `insertionDir` dit d'ou arrive une piece (axe le
  plus mince de la piece de base, ou face exterieure contre laquelle elle est
  posee) ; `AtelierScene.setAnim` la fait glisser en boucle, pause et vitesse
  par `setAnimPlayback`. Vignette par geste : `thumbnails`.
- **Videos** : `lib/atelierFilm.ts` (scenario pur : plans, camera, fondus) +
  `lib/atelierDirector.ts` (tournage). La scene est pilotee image par image
  (`beginFilm` / `filmFrame` / `endFilm`), recopiee sur une toile 1280x720 avec
  decor et textes, et c'est cette toile qu'on enregistre (mp4 si le navigateur
  sait, sinon webm). « video de montage » = notice sur fond clair, un plan par
  geste ; « video de presentation » = travelling, plongee, vue eclatee, pose
  finale, sans l'outil imprime pose a cote (`piecesProduit`). Temps reel :
  l'onglet doit rester au premier plan. Pendant un film, tout reglage qui
  arrive (etats, selection) est garde pour la fin, pas applique.
- **Controles dits avec des mots** (`lib/atelierControle.ts`) : titre, phrase
  et consequence par famille (le mot avant « : »). Le sens d'une limite est
  deduit des nombres d'un echec. Famille inconnue = formulation generale, rien
  d'invente. Ajouter une famille = une entree dans `FAMILLES`.
- **Bulle de la boucle** (`components/atelier/LoopBubble.tsx`) : languette sur
  le flanc droit, s'ouvre seule quand Claude attend. Piege CSS : `all:unset`
  sur un enfant remet `pointer-events` a la valeur heritee (`none` ici).
- **Selection dans la liste** : un clic ajoute ou retire, Maj + clic prend la
  plage (`rangeSelection`), « toutes » une famille. L'ancre se lit AVANT
  `setSelection` : la mise a jour d'etat s'execute apres.
- **Projets** (`components/atelier/ProjectBar.tsx`, API
  `routers/modelisation_projets.py` + `lib/modelisation_projets.py`) : creer
  (spec de depart + dossier de sorties), retirer de l'atelier (liste
  `$NEUTRONCORE_STATE/atelier_masques.json`, fichiers intacts, « remettre »), ou
  supprimer = DEPLACER spec, releve de prix, code du modele, son test et ses
  sorties dans `$NEUTRONCORE_STATE/atelier_corbeille/<nom>-<date>/`. L'API
  n'efface jamais rien : la corbeille se vide a la main. Jeton
  `modelisation_supprimer`, deux confirmations dans l'ecran. Ce routeur est
  inclus avant `modelisation` : son GET /modelisation remplace la liste brute.
- **Identites stables** : le releve periodique rend un objet neuf toutes les
  8 s ; `pieces` et les gestes ne sont recalcules que si leur contenu change,
  sinon l'animation repartirait de zero a chaque releve.

## Atelier 3d : essai de bout en bout sur un projet neuf (2026-10-12, soir)
Non commite. Essai reel : projet `boite_rangement_lego` cree depuis l'API, premiere
iteration lancee, puis tout l'ecran verifie sur ses sorties. Ce que l'essai a appris :
- **Plusieurs sessions** : `GET /modelisation/sessions` dit sur quel modele travaille
  chaque session de boucle (lu dans son premier message, `/boucle-3d <modele>`) et liste
  les sessions terminees a reprendre. `components/atelier/useBoucles.ts` le lit une fois
  pour l'ecran ; la bulle liste toutes les sessions, marque celles du projet affiche, et
  revient a la session du projet quand on en change (logique pure : `lib/atelierSessions.ts`).
- **Bandeau d'avancement** (`components/atelier/LoopStatus.tsx`) : visible des le lancement,
  une mascotte par etape, temps ecoule, derniere phrase de l'agent ; « n'a pas demarre »
  si aucune session n'apparait en 90 s.
- **Commande de boucle** : lancee avec la demande en message initial, le parametre
  positionnel de la commande prenait le premier mot de la demande pour le nom du modele.
  La commande lit maintenant le premier mot des arguments.
- **Messages de l'utilisateur** : `lib/sessions.userText` retire l'emballage des commandes
  (`<command-name>`, `<command-args>`) et les rappels systeme avant affichage.
- **Axe vertical** : un modele peut etre dessine Z vers le haut (pose sur le plateau).
  Reglage « vertical » par projet (`neutroncore_atelier_haut`), defaut pris dans
  `resume.json` (`haut`). La rotation est faite dans la geometrie au chargement : tout le
  reste (centres, boites, coupe, camera, films) parle un seul repere.
- **Eclate** : un ecart commun (un cinquieme de la plus grande dimension) s'ajoute au
  decalage proportionnel, sinon un bac et son couvercle ne se separent presque pas.
- **Montage** : une etape structuree qui renomme une piece deja posee la « reprend »
  (`reprises`) : elle est rejouee et citee, sans etre posee deux fois.
- **Materiaux** : `consommable: true` dans la nomenclature (filament, ruban) est affiche
  comme tel ; une designation identique au nom de recherche n'est plus ecrite deux fois.
- Pendant que le pipeline reecrit ses sorties, des fichiers manquent quelques secondes
  (404) : la vue se recharge seule au releve suivant ; un tournage lance a ce moment
  s'interrompt avec un message.
- Fin de boucle sur « arbitrage humain » (iteration 2, 155/161) : le bandeau passe a
  « attend ta reponse », la bulle s'ouvre seule. Repondre repasse a « au travail » en
  quelques secondes. `lireControle` cherche la famille aussi APRES le nom de la piece
  (`couvercle:jeu:pire_cas`) ; familles `regle` et `empilement` ajoutees. La phrase citee
  dans le bandeau est debarrassee de sa mise en forme Markdown.
- Fin de l'essai (verdict « escalader », 189/194) et relectures independantes :
  - une session se rattache a son modele par le DEBUT de son transcript
    (`claude_sessions.first_messages`) ; lire les derniers messages la perdait apres un
    redemarrage de l'API, et aucune session terminee n'etait proposee a la reprise ;
  - le registre de Claude Code ecrit `busy`, `idle` ou `shell` (il ne reste qu'une commande
    de fond) : seul `busy` veut dire « au travail ». Le bandeau a un etat « en pause », qui
    sert aussi quand l'API a redemarre et oublie qu'une session attendait ;
  - apres un lancement, la session d'une iteration precedente n'est pas prise pour la
    nouvelle (`sessionDuProjet`) ;
  - `userText` retire la balise de collage d'une longue reponse et masque le resume
    automatique de contexte ;
  - branches : nom de branche commencant par « - » ignore, git lance sans `core.fsmonitor`
    ni hooks du depot, « frais » au plus une fois toutes les 30 s.
  - Laisses tels quels (choix) : PUT /branches/reglages sans jeton X-Confirm, comme les
    autres reglages ; `cwd` absolu dans deux reponses (le lanceur s'en sert pour reconnaitre
    la session) ; une piece illisible au chargement de la vue n'est pas signalee.

## Atelier range, chat des sessions, atelier sur l'accueil (2026-10-13)
Non commite (branche `feat/atelier-3d`).
- **Outils de la vue 3D en sections repliables** (`components/atelier/ViewerTools.tsx`) :
  vue, eclate et coupe, selection et mesure, image et videos. Chaque en-tete dit l'etat
  du reglage ; les sections ouvertes sont retenues (`neutroncore_atelier_outils`). Les
  boutons d'export ne sont plus dans l'en-tete de l'ecran. Le bandeau d'avancement se
  replie aussi (`neutroncore_atelier_avance_plie`).
- **Lanceur et atelier distincts** : `GET /launcher/sessions` et `/recent` portent
  `atelier` (le modele sur lequel la session boucle, `""` sinon). Le lanceur, les
  sessions de l'accueil et le badge de navigation les ecartent (`horsAtelier`) ; le
  compteur `waiting` ne les compte pas. Une boucle tout juste lancee, sans transcript,
  peut apparaitre quelques secondes dans le lanceur.
- **Chat des sessions** (`SessionChat.tsx`, logique dans `lib/sessions.ts`) : les
  commandes d'un tour sont un bloc « execution » en tete de la reponse, replie en une
  ligne de resume, deplie d'office pendant le tour ; la plus recente est en haut. La
  ligne « claude » donne le temps de reflexion et la duree du tour. Les touches du
  terminal sont derriere un bouton « touches ».
  Cote API, `claude_sessions.parse_lines` ajoute `think_s` (ecart entre un bloc de
  reflexion et la ligne d'avant : le texte de la reflexion n'est pas dans le
  transcript), `from` (arrivee de la demande) et `tools_at`. La duree `turn_duration`
  ecrite par Claude Code n'est PAS reprise : elle couvre les commandes de fond et a
  donne 3 h pour un tour de 23 s.
- **Atelier sur l'accueil et en mode tele** (`components/HomeAtelier.tsx`, logique
  `bouclesEnCours` testee) : une ligne par projet qui a une boucle ouverte (etat,
  iteration, etape, mascotte de l'etape). `GET /modelisation/sessions` rend `courants`
  pour eviter de lire chaque modele. Reglage `homeAtelier` ; source tele `atelier`.
  Toucher une ligne ouvre l'atelier sur ce projet (`PROJET_ATELIER` en sessionStorage).
- **Questions illustrees** (`components/atelier/Questions.tsx`, logique `lireAttente`,
  `piecesCitees`, `piecesDuPoint` dans `lib/atelier.ts`) : un point de l'attente est une
  phrase, ou `{texte, pieces, image, recommande, options: [{nom, texte, image}]}` ecrit
  par la boucle (`instantane.py --points-json`, images png ou gif dans
  `sorties/<modele>/questions/`, validees a l'ecriture). L'ecran montre le mini-plan de
  la boucle ; a defaut, une vue 3D des pieces concernees (les autres en fantome),
  celles que le point designe ou, sinon, celles que son texte nomme (approximatif :
  « fiche fabricant » designe a tort la piece « fiche »). L'API sert les `.gif`.
- **Cartes du lanceur stables** (`lib/smoothOrder.ts`, `ordreStable` teste) : le serveur
  trie par activite, ce qui deplacait les cartes et la page a chaque message. L'ecran
  garde son propre ordre : seules remontent une session qui se met a attendre et une
  session nouvelle ; « attend » vers « en pause » ne deplace rien. La carte lue garde
  sa place a l'ecran (le defilement compense), les cartes deplacees glissent.
  `overflow-anchor:none` sur `.cs-list` : l'ancrage natif du navigateur se battait
  avec cette compensation et ramenait la page en haut.
- Suite du meme jour : la vignette 3D d'une question montre les pieces seules, sous
  l'angle isometrique d'ou elles se voient (`camIso`, teste : la camera se place du cote
  de l'objet ou elles sont) ; « avec le contexte » ajoute le reste en fantome. Un point
  peut porter `detail` (plan cote, ouvert a la demande) en plus de `image` (vue simple).
  Cartes du lanceur : elles gardent leur place dans la page et c'est la propriete CSS
  `order` qui les range — deplacer un element remet a zero le defilement de sa
  conversation. Vue 3D : si son code est introuvable (page ouverte avant un build),
  le message le dit et propose « recharger ».
- Images des questions : vignettes petites dans la carte (rendues en 1200 x 800 pour le zoom) ; ouvertes dans une fenetre moyenne (« agrandir » = plein ecran) par
  `components/ImageZoom.tsx` (molette, pincement, boutons, touches + - 0 ; glisser pour
  se deplacer ; double clic ; logique pure `lib/zoom.ts` testee). Pour une vue 3D, la
  barre de la fenetre porte « vue fantome » (reste de l objet en transparence, pieces en question mises en avant), proposee pour TOUTE image d une question qui nomme des pieces, celles de la boucle comprises ; le zoom est garde quand
  on le bascule.
- Fenetre d'une image de question (`ImageZoom` + `components/atelier/Mini3D.tsx`) : a
  cote de l'image, le texte de la question (et de l'option) tant qu'on n'est pas en
  plein ecran ; bascule « image / 3d » : la vue 3D est une vraie scene qu'on fait
  tourner (deuxieme `AtelierScene`, pieces rechargees a l'ouverture) ; « mode fantome »
  y met le reste de l'objet en transparence et les pieces en question en avant.
  `piecesEnAvant` (teste) : si la boucle designe aussi le corps qui porte les autres
  pieces, il passe en decor, sinon il les cacherait. La camera se place du cote de ces
  pieces (`camIso`, `AtelierScene.orbit(cam, cible)`).
