# Automatisations

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## Automatisations (2026-10-06, nuit) — remplacent la carte « routines »
- **Section dediee** (ecran `automatisations`, groupe pilotage) : `screens/Automations.tsx`,
  editeur par blocs `components/AutomationEditor.tsx`, champ generique
  `components/BlockParams.tsx`, mise en phrases `lib/automations.ts` (testee).
  Une automatisation = QUAND (un declencheur) + SI (conditions, facultatives)
  + ALORS (actions). Declencheur `manual` = une routine (bouton « lancer »,
  aussi dans la palette sous l'identifiant `routine:<id>`). Les routines du
  lot 3 sont reprises automatiquement au premier chargement.
- **Cote API** : `lib/automations.py` (catalogues fermes ACTIONS / TRIGGERS /
  CONDITIONS, logique pure testee) + `routers/automations.py` (moteur). Le
  moteur tourne dans l'API (tache du lifespan, 30 s) : alertes et sessions
  Claude EMETTENT des evenements (`automations.emit`), services, TV et
  telechargements sont SONDES toutes les 60 s seulement si une automatisation
  active s'en sert, avec anti-rebond (2 releves identiques).
- **Garde-fous** : aucune action ne peut arreter, supprimer ni executer du
  texte libre ; un etat d'appareil inconnu fait echouer la condition ; delai
  minimal par automatisation (`cooldown_min`) et plafond de 12 lancements par
  heure ; une seule automatisation a la fois ; revalidation a chaque lecture
  du fichier `$NEUTRONCORE_STATE/automations.json`.
- **Trace** : chaque passage automatique va dans l'historique de
  l'automatisation (reussi, en echec, ou « non lance » avec la raison) et dans
  le centre de notifications. Les automatisations horaires apparaissent dans
  l'agenda (categorie `automatisations`, statut a venir / fait / en echec /
  manque).
- **Ajouter un bloc** : une entree dans le catalogue concerne de
  `lib/automations.py`, une branche dans `_execute` / `matches` /
  `conditions_ok`, sa phrase dans `lib/automations.ts`, et le catalogue de
  demo (`src/mock/data/home.ts`).
- **Plan de piece** : dans la vue 3D, glisser une lampe de haut en bas regle
  sa hauteur (`heightDelta` dans `lib/plan3d.ts`) ; glisser le fond tourne.

## Automatisations v2 (2026-10-07) — plus de blocs, diagramme, Lyra
- **Catalogue** (`lib/automations.py` cote API) : 22 actions, 14 declencheurs
  (intervalle, seuil de ressource, demande, agenda, lumieres, evenement externe
  `POST /automations/event/{nom}`, demarrage...), 9 conditions. Conditions
  « toutes / au moins une », chacune inversable. Branche SINON. Par action :
  continuer ou arreter la suite, reessais (0 a 2). Plafond par jour, gabarits
  `{titre} {heure} {jour} {nom}...` dans les messages, compte rendu reglable
  (quand, ou, texte). Le catalogue de demo
  `src/mock/data/automationCatalogue.ts` est GENERE depuis `au.catalogue()` :
  le regenerer quand un bloc change, ne pas l'editer.
- **Deux vues, un brouillon** : `lib/useAutomationDraft.ts` porte l'etat ;
  `AutomationEditor.tsx` bascule entre « blocs » (`AutomationParts.tsx`,
  `AutomationOptions.tsx`) et « diagramme » gauche-droite (`FlowCanvas.tsx`,
  `AutomationDiagram.tsx`, disposition pure `layout()` testee). Sur la liste,
  le diagramme se colore d'apres le passage choisi (`nodeResult`,
  `RunDetail.tsx`).
- **Etat inconnu = aucune branche** : `conditions_ok` rend vrai, faux ou
  `None`. Un appareil injoignable ne lance ni « alors » ni « sinon » (sinon
  « si la tv est allumee... sinon l'allumer » agirait sur une TV muette).
- **Ne se rejouent pas** (`NO_RETRY`) : touche de telecommande, routine,
  attente, action Lyra. Un passage est abandonne apres `MAX_RUN_SECONDS`
  (10 min). L'intervalle n'est pas freine par le delai minimal. Une routine ne
  peut ni s'appeler elle-meme ni en appeler une en pause.
- **Action « demander a lyra »** (`lyra.tool`) : on n'envoie JAMAIS une phrase
  brute a executer sans humain. A l'edition, `POST /automations/analyze`
  interroge le demon (message `analyze`, regles seules, rien n'est execute) ;
  `lyra_verdict` n'accepte qu'un outil trouve, complet, des familles tv / hue /
  denon / catt, classe sans confirmation par Lyra, et une seule action par
  phrase. L'appel resolu (outil + arguments) est stocke ; a l'execution il est
  rejoue par la route `tool` avec `unattended` : le demon refuse lui-meme tout
  outil hors de `PERFORMANCE_TOOLS` et ne pose aucune question. Session du
  demon dediee `automation`. UI : `components/LyraPhrase.tsx` (modifier la
  phrase efface l'appel resolu : il faut la faire analyser de nouveau).
- **Cote Lyra** (`$DEV_ROOT/lyra`, non commite) : `lyra/daemon/analysis.py`,
  `handle_analyze` et l'option `unattended` dans `lyra/daemon/server.py`,
  `scripts/smoke_daemon.py` (`make smoke-daemon` : hello, ping, health,
  analyze, refus sans humain ; n'execute rien). Un demon pas encore redemarre
  repond « type de message inconnu: analyze » : l'UI l'affiche tel quel.
- **Plafonds d'un appel Lyra** (`lyra_call_error`, reverifie a chaque lecture du
  fichier) : volume <= `DENON_MAX`, `catt.cast_browser` / `cast_browser_dual` /
  `cast_url` refuses, seules les adresses https de YouTube en argument. Une
  phrase ne doit jamais permettre ce qu'un bloc natif interdit.
- **Historique** : les « non lance » identiques d'affilee sont regroupes
  (`times`) et partent les premiers quand la liste deborde — la cadence et le
  plafond du jour se comptent dans cet historique.
- Limite connue : `analyze` ne connait que les regles. Une phrase qui passerait
  par le modele dans le chat est « non reconnue » ici (ex. « monte le son a
  40 »). Un mode profond demanderait un pipeline sans effet de bord cote Lyra.

## Automatisations : blocs du 2026-10-13
Non commite. Cote API : `lib/automations.py`, `routers/automations.py`,
`lib/test_suites.py`, `lib/test_runner.py`.
- **Declencheur `atelier`** (une boucle de l'atelier 3d attend / rend un verdict, filtre
  sur le nom du projet) : sonde `_poll_atelier`, comparaison pure `atelier_changes` ; le
  premier releve ne declenche rien.
- **Declencheur `session_stuck`** (une session au travail ne bouge plus depuis N min) :
  registre a `busy`, pas en attente, et ni le transcript ni l'etat du registre n'ont
  bouge. Une alerte par arret (`stuck_sessions`). Une commande longue et silencieuse
  (tests de 30 min) y ressemble : regler le seuil au-dessus.
- **Condition `presence`** (je suis la / absent) : la = au moins un ecran du PC allume
  (DPMS Hyprland, `lib/ecrans_hypr.py`) ; etat illisible = inconnu, aucune branche.
- **`service.start` avec `trigger`** : relance le service que le declencheur vient de
  voir tomber (lu en tete du titre de l'evenement, verifie contre `SERVICES`).
- **Action `tests.run`** : batterie d'un projet, liste FERMEE `test_suites.SUITES` (la
  commande que le projet declare : cible make, script npm, commande de sa CI). Lancee en
  tache de fond, une a la fois par batterie, 50 min au plus ; fin = notification +
  evenement externe `tests_ok` / `tests_echec` pour enchainer. Exclus : ce qui deploie
  (`npm run build`) et la campagne Lyra (GPU). Les libelles sont recopies dans
  `SUITES` de `src/lib/automations.ts` : ajouter une batterie = les deux fichiers.
- Le filtre « contient » du declencheur session FONCTIONNE (applique en tete de
  `matches`, teste) : je l'avais cru absent en ne lisant que la branche `session`.
- **Afficher neutroncore sur la tele, puis remettre** (actions `tv.show` / `tv.restore`,
  routes POST /tv/afficher, /tv/remettre, GET /tv/affichage ; `routers/tv_display.py`,
  logique pure `lib/tv_display.py` testee). La tele est aussi un ecran du PC (moniteur
  dont la description contient `TV_MONITOR_MATCH`, defaut « Philips »). Afficher :
  memorise l'etat (allumee ou non, application en cours) dans
  `$NEUTRONCORE_STATE/tv_avant.json`, allume la tele, la passe sur l'entree HDMI du PC
  (parametre de l'action), ouvre l'app en plein ecran sur cet ecran (`?tele=1` : mode
  tele pour cette fenetre seulement, sans toucher au reglage ni jouer l'intro). Un second
  affichage n'ecrase pas le souvenir. Remettre : ferme la fenetre, relance l'application
  memorisee ; rien en memoire ou autre chose qu'une application = menu d'accueil ; tele
  eteinte avant = reeteinte ; elle etait deja sur une entree = on n'y touche pas (on ne
  sait pas lire laquelle).
  Cote pylips-mcp (non commite) : outils `current_app` et `set_source` (hdmi1 a hdmi4,
  home), appeles par le demon sous `tv.current_app` / `tv.set_source`. Ici : PC sur
  HDMI 1, ampli (ARC) sur HDMI 2, lu par `dumpsys hdmi_control`.
- « demarrer un service : celui qui vient de tomber » lancee A LA MAIN (aucun
  declencheur) relance ce qui est arrete a cet instant ; rien d'arrete = reussi. Un
  service non demarrable d'ici (`services_checker.demarrable` : pas d'unite utilisateur,
  ou service du systeme) est signale dans le centre de notifications sans faire echouer.
  Lyra, surveille par son processus, demarre par son unite `lyra-daemon`. Tracking est
  un service du SYSTEME : l'API ne peut pas le demarrer. n8n a ete retire de la
  surveillance, de l'API et du MCP le 2026-10-30 (jamais installe ici).

## Automatisations : blocs du 2026-10-19 (tirés de l'usage réel)
Non commite. Cote API : `lib/automations_sondes.py` (pur, teste), `routers/automations_sondes.py`
(sondes + actions + GET /automations/sources + POST /automations/ci/inspecter), `routers/disque.py`.
- **Inactivite** : declencheurs `idle` (une fois par absence, a N min) et `back` (premier mouvement apres
  N min), condition `idle`. L'API lance SON hypridle seulement si une automatisation s'en sert ; il pose
  `$XDG_RUNTIME_DIR/neutroncore-inactivite/inactif` apres 60 s sans clavier ni souris. PIEGE : hypridle
  0.1.7 ignore `-c` (plante « Could not find config ») : on lui donne HOME et XDG_CONFIG_HOME a lui.
  hypridle respecte les inhibiteurs (une video qui joue n'est pas de l'inactivite). Releve toutes les 30 s.
  `pc.screens` eteint par DPMS : bouger la souris ne rallume pas, d'ou « je reviens : rallumer les ecrans ».
- **CI GitHub** (`ci`) : `gh run list` dans chaque depot suivi du volet branches, 3 min au plus. Action
  `ci.inspect` = notification dont le clic propose d'ouvrir Claude Code dans le depot (jeton `ci_inspecter`,
  `launcher.ouvrir_claude` avec un fichier d'invite) ; l'invite ne contient que le depot et l'identifiant.
- **Docker** (`docker`) : arret (code 0 et 143 = arret propre, ignore par defaut) ou `unhealthy`.
  `docker.restart` ne fait jamais d'arret : arrete -> start, malade -> restart, sain -> rien.
- **Carte graphique** (`gpu_oom`) : lignes NVRM « Out of memory » du journal noyau, une par rafale, avec
  les plus gros consommateurs (nom du programme, jamais son chemin).
- **Actions** `vm.start` (nom sans le prefixe `vm_` de la liste des services) et `bt.connect` (appareils
  appaires). Parametres a liste lue sur la machine : types `container`, `vm`, `bluetooth` (BlockParams).
- `ref` d'un evenement (passage de CI, `docker:<nom>`) suit le declenchement jusqu'aux actions (`values["ref"]`).
- **Disques** : tous les vrais disques montes sont surveilles (`DISQUES_SURVEILLES` pour forcer une liste),
  alerte a 90 %, critique a 95 % ; les unites systemd du SYSTEME en echec sont aussi signalees. Une alerte
  disque a `action: "disque"` et `ref` = point de montage : le clic ouvre `components/DiskPanel.tsx`
  (aussi dans la palette). `du -x -d 3 --time=atime` en basse priorite, en tache de fond, resultat garde
  12 h dans `$NEUTRONCORE_STATE/disque_analyse.json` (date de modification si le montage est noatime).
  Lecture seule. Sur les instantanes timeshift l'analyse prend plus de 10 min.
