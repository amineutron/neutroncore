# Sessions Claude Code dans le lanceur

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## Sessions Claude Code dans le lanceur (2026-08-24)
- Bloc « sessions » en tête de l'écran lanceur (`components/Sessions.tsx`,
  `SessionChat.tsx`, `SessionMeta.tsx`, helpers `lib/sessions.ts`). Sessions
  vivantes dont le cwd est SOUS un favori du lanceur (case « hors favoris
  aussi » pour tout voir). Carte dépliable (conversation + réponse), « plein
  écran » (`.sess.max`, fixed), « fenêtre » (focus kitty via hyprctl),
  « fiche » (nom, commentaire en bandeau, couleur `--sc`, épingle ; option
  `/rename` propagé au terminal). Puce « N sessions » sur les favoris.
  Récentes (7 j, dossiers du lanceur, sans les runs `claude -p`) avec
  « reprendre » = kitty + `claude --resume`.
- Backend `routers/claude_sessions.py` + `lib/claude_sessions.py` (logique pure,
  testée `tests/test_claude_sessions.py`) + `lib/kitty_rc.py`. Sources : registre
  `~/.claude/sessions/<pid>.json` (status idle/running), transcripts JSONL
  (lecture incrémentale par offset d'octets), fiches `$NEUTRONCORE_STATE/sessions_meta.json`.
- Répondre = kitty remote control (`allow_remote_control socket-only` +
  `listen_on unix:/tmp/kitty-nc-{kitty_pid}` dans dotfiles/kitty.conf) : la
  fenêtre est retrouvée par le pid `claude` dans foreground_processes. Une
  kitty lancée AVANT cette config n'a pas de socket -> session « lecture
  seule ». Action `launcher_reply` (token X-Confirm), touches limitées
  (`kitty_rc.ALLOWED_KEYS`).
- Notifs : hooks Claude Code `Notification` + `Stop` (`~/.claude/scripts/hooks/
  neutroncore-session-event.sh`, curl 1 s non bloquant) -> POST /launcher/
  sessions/hook -> SSE /launcher/sessions/events (lecture fetch streaming,
  reconnexion 4 s). Carte en attente : pastille rose + animation `lyraAnim`
  (pulse/shake/ring, toast inline) + Notification bureau ; fin de réponse :
  halo or 2 cycles. Poll 5 s en filet.
- 2026-08-24 (soir) : classes CSS des sessions prefixees `cs-` (l'ecran taches
  utilisait deja `.sess`/`.sess-detail` -> collision qui cassait « taches de
  fond » sur telephone). En-tete de carte : nom 14px, dossier en pilule
  couleur, etat en mot colore, boutons en grille 3 colonnes sous 560px.
  Rendu des reponses `components/Markdown.tsx` (fences ``` en blocs separes
  avec bouton copier, titres, listes, code inline) ; outils "nom + argument".
  Nom synchronise dans les deux sens : `lib/claude_sessions.sync_names`
  adopte le nom `/rename` du terminal (registre `nameSource != derived`,
  memo `synced_name` dans la fiche) ; renommer dans l'app envoie `/rename`
  (PUT meta, propagate par defaut). Le terminal gagne en cas de conflit.
- Tour multi-formats 2026-08-24 (390 / 820 / 1366 / 1920 / 3840 TV) : `.grid>*{min-width:0}`
  (un titre nowrap ne force plus une colonne plus large que l'ecran — cause du
  debordement de « taches de fond ») ; `.sess .head` en wrap sous 980px ;
  `.scroll-x` avec fondu a droite + table min-width sur telephone ; vignettes
  de theme en auto-fill sous 560px ; mode tele zoom 2.4 au-dela de 3000px.
  Harnais de test : scratchpad `_viewport.html` (a copier dans dist/ apres
  build, meme origine => force startScreen/intro off et `document.hidden=false`
  dans l'iframe, sinon usePoll ne demarre pas quand l'onglet est en fond).
- Capsule bureau (2026-08-24) : quand Claude attend une réponse, l'API envoie
  `notify-send` avec les hints du template Quickshell `Capsule`
  (`routers/claude_sessions.py: _send_capsule`, hints construits par
  `lib/claude_sessions.capsule_hints`, testés). Réglages persistants
  `$NEUTRONCORE_STATE/notif_capsule.json` (GET/PUT /launcher/sessions/notif-settings,
  POST /launcher/sessions/notif-test) : enabled, accent (session|#hex), label
  ({repo} {name} {message}), position, style, open_ms, duration_ms, on_stop.
  UI : `components/SessionNotifSettings.tsx` dans paramètres (5 exemples par
  entrée + valeur libre) + réglage local `sessionBrowserNotif` (notif
  navigateur des sessions, à couper sur le PC). Le clic sur la capsule fait
  le focus de la kitty (`focus-pid:<kitty_pid>` calculé côté API).
- Correctifs 2026-08-24 (soir 2) : `kitty_rc.send_text` envoie le texte PUIS
  la touche `enter` en deux appels (150 ms) — `texte\r` en un bloc est pris
  pour un collage par Claude Code (texte inséré, jamais soumis). Brouillon de
  réponse persisté par session (`localStorage cs-draft:<id>`) : survit au
  changement d'écran / repli de carte. Tracking `[DEV]` : hook SessionEnd
  rendu synchrone (async = jamais exécuté à la sortie) + reconciliation dans
  `stop-tracking-session.py` (tmp `/tmp/claude-dev-tracking-*` d'une session
  dont le pid est mort -> `done`).
- Etats de session + fermeture (2026-08-25) : fiche `state` = `parked` (en
  veille, groupe replie « en veille », bouton veille/réveiller) ou `closing`
  (en fermeture). POST /launcher/sessions/{id}/state (réversible, sans
  confirmation) ; POST .../close {mode: clean|now, steps} (token
  `launcher_close`). `clean` = envoi du prompt de clôture
  (`lib/claude_sessions.closing_prompt`, étapes CLOSING_STEPS : summary
  docs/SESSIONS.md, readme, git, memory) et carte « en fermeture » avec chat ;
  Claude termine par `SESSION PRETE A FERMER` -> `close_ready` (détecté dans le
  transcript) -> carte verte « prête à fermer ». `now` = `/exit` dans la kitty
  (SIGTERM si injoignable). UI `components/SessionClose.tsx` : fermer ? ->
  clôturer proprement ? (cases) -> fermeture sans clôture = 2e confirmation.
  Accueil : `components/HomeSessions.tsx` (réglage « sessions claude code sur
  l'accueil ») — glyphes/mascottes réagissant à `lib/sessions.glyphState`
  (attend=err, travaille=busy, veille=sleep, fermeture=work, prête=ok).
- Lancement « en route » (2026-08-25) : store `lib/launches.ts` (Lanceur ->
  Sessions). Après `POST /launcher/claude` ou `/resume`, une carte fantôme
  `.cs-launch` pulse en tête des sessions (poll accéléré 1,5 s) jusqu'à ce
  qu'une session corresponde (`matchLaunch` : même sessionId pour une reprise,
  sinon même cwd et startedAt >= clic − 5 s) ; la vraie carte arrive avec
  `.anim-arrive` (glissement + halo or 4,5 s) et se déplie. Au-delà de 60 s :
  carte ambre « aucune session détectée ». Bouton du favori : « en route… ».
  Mesuré : enregistrement de la session ~2 s après le lancement.
- Choix affichés quand Claude attend (2026-08-25) : hook `PermissionRequest`
  (settings.json, synchrone 3 s, même script que Notification/Stop ; il n'écrit
  rien -> le dialogue du terminal s'ouvre normalement) -> POST /hook stocke
  {tool, input, suggestions} ; sinon repli sur le dernier `tool_use` sans
  `tool_result` du transcript (`lib/claude_sessions.pending_tool` :
  AskUserQuestion, ExitPlanMode). `describe_pending` -> {kind permission|plan|
  question, detail (diff Edit, commande Bash, plan markdown, questions+options),
  options[{label, keys}]} rendu par `PendingPanel` dans SessionChat ; chaque
  bouton envoie la séquence de touches du dialogue (POST /reply {keys}) :
  Entrée = oui, flèche bas+Entrée = 2e choix (seulement si `permission_
  suggestions`), Échap = non. Testé en réel (`--permission-mode default`) :
  Write refusé par Échap, fichier non créé. Faux « attend ta réponse » corrigé :
  le registre écrit `busy`/`waiting`, jamais `running` ; on lève l'attente si
  status busy/running après la notif OU si le transcript a bougé
  (`activity_after`). Fermeture : Ctrl+C avant `/exit` (saisie en cours).
  PIEGE test : une kitty lancée depuis une session Claude hérite de
  CLAUDE_CODE_CHILD_SESSION (pas de transcript) -> `systemd-run --user`.
- Sessions sur l'accueil / télé (2026-08-25, 2e passe) : exclues si `state=parked`
  ou fiche `home_hidden` (bouton « accueil : oui/non » sur chaque carte du
  lanceur, PUT meta). `components/HomeSessions.tsx` (`visibleOnHome`) sert
  l'accueil et la source télé `sessions` (TvDashboard) ; pour cette source
  les tailles s/m/l sont des FORMATS : court = glyphes, moyen = glyphe + nom +
  état en colonne, long = bande `.tv-wide` pleine largeur au-dessus des
  colonnes CSS avec le dernier échange (pas de zoom sur cette section).
- Mode télé responsive (2026-08-24) : zoom par paliers selon la largeur réelle
  (<1200 : 1, 1200 : 1.1, 1700 : 1.35, 2400 : 1.8, 3000 : 2.4) et colonnes
  `.tv-cols` 3/2/1 ; avant, 1.35 fixe faisait déborder la barre du haut à 1366.
- Notifications téléphone (2026-08-24) : serveur **ntfy** auto-hébergé
  (`neutroncore/ntfy/docker-compose.yml`, écoute sur l'IP Tailscale uniquement,
  port 8377, `auth-default-access: deny-all`, utilisateur `neutroncore`). L'API
  publie (`routers/claude_sessions._push_phone`, payload `lib/claude_sessions.
  ntfy_payload` testé) quand Claude attend / a fini ; jeton `NTFY_TOKEN` +
  `NTFY_PHONE_PASSWORD` dans `~/.lyra-control.env` (jamais en dur). Réglages
  `phone_enabled/priority/on_stop/quiet` dans notif_capsule.json (heures de
  silence, testées). Le clic ouvre `APP_PUBLIC_URL?screen=lanceur&session=ID` :
  intent-filter VIEW dans AndroidManifest (rebuild APK requis) + `appUrlOpen`
  (@capacitor/app) dans App.tsx + dépliage auto dans Sessions.tsx
  (`sessionStorage.deepLinkTarget`). Badge nav « lanceur » = sessions en
  attente (rose) ou actives (gris), poll 10 s.
- Glyphe de session personnalisable (2026-08-24) : fiche > glyphe = lettres |
  mascotte (30, `mascots.json`, état suit la session) | icône (35 SVG inline
  `lib/icons.tsx`) + fond (palette ou libre). Meta `icon` ("mascot:kind:name"
  / "icon:id", validé `ICON_RE`) et `icon_bg`. Rendu `components/SessionGlyph.tsx`.
  Réglages repliables : composant `Fold` (chevron CSS + catégorie, contenu
  décalé) dans SessionNotifSettings.
- Deep link Android VALIDÉ 2026-08-24 (Pixel 9 Pro) : push ntfy -> tap -> app
  ouverte sur lanceur, session dépliée. Deux réglages faits par adb, à refaire
  sur un autre téléphone : `pm set-app-links-user-selection --user 0 --package
  app.neutroncore.hub true <IP_TAILSCALE>` (sinon le lien http ouvre Chrome) et
  abonnement ntfy par intent `ntfy://<IP_TAILSCALE>:8377/<topic>?secure=false`
  (topic `NTFY_TOPIC`, aléatoire, lecture anonyme autorisée par ACL ntfy —
  `ntfy access everyone <topic> read-only` — l'écriture reste sur jeton ; le
  serveur n'est joignable que via le tailnet). Piège : après un `npm run build`,
  l'app ouverte garde l'ancien bundle jusqu'au bandeau « recharger ».

## Plans, noms en clair, branches par session (2026-10-12, suite)
Non commite (branche `feat/atelier-3d`).
- **Onglet « plans »** (`components/atelier/Plans.tsx`) : les planches PNG du
  pipeline (plans cotes, coupes, vues d'usage) chargees par l'API authentifiee,
  agrandissables et telechargeables ; la fiche de fabrication rendue en
  Markdown ; l'archive des fichiers a imprimer.
- **Materiaux en clair** : `nature` dans `specs/<modele>.prix.yaml` dit ce qu'est
  la piece (« batterie (cellule lithium-polymere) ») et devient le titre de la
  ligne ; la reference passe en dessous. Consigne de l'utilisateur : toujours
  dire ce qu'est une piece avant sa reference.
- **Une branche par session** : a la racine d'un projet suivi, POST
  /launcher/claude lance `claude --worktree <sAAMM-HHMMSS>` ; la session vit
  dans `<projet>/.claude/worktrees/<nom>` sur la branche `worktree-<nom>`
  (partie de la branche par defaut distante). La reponse donne `cwd` : le
  lanceur l'attend la (`Launch.expect`). `.claude/worktrees/` est ajoute a
  `.git/info/exclude` (local). Claude Code REFUSE `--worktree` dans un dossier
  jamais approuve : l'API lit `hasTrustDialogAccepted` et, sinon, lance une
  session normale avec une note. Dans un dossier de session il n'y a ni
  `node_modules` ni `.venv` : `npm ci` une fois ; et le build qui deploie reste
  celui du dossier principal, apres fusion.
- **Branches & PR** (ecran projets, `components/Branches.tsx`, `lib/branches.ts`
  teste ; API `routers/git_branches.py` + `lib/git_branches.py`) : par depot
  suivi, branches sans PR, en PR, deja contenues dans une PR, deja fusionnees,
  conflits (`git merge-tree`, calcul en memoire : rien n'est ecrit), PR ouvertes
  (`gh pr list`). Lecture seule. Depots suivis et reglage dans
  `$NEUTRONCORE_STATE/branches.json` (chemins relatifs a `DEV_ROOT`). Rappel :
  chaque lundi a partir de 9 h, un resume dans le centre de notifications.
