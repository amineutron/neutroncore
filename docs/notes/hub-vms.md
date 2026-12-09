# Hub des VMs

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## Hub des VMs (2026-11-08)
Non commite. Detail et commandes de verification : `docs/vms-hub.md`.
- **Ecran `vms`** refait en six onglets (accueil, machines, bibliotheque, modeles, archives, taches) :
  `screens/Vms.tsx` + `components/vmhub/*` + `vmhub.css`. Logique pure testee dans `lib/vmHub*.ts`,
  `vmSnapTree.ts`, `vmLibrary.ts`, `vmEnv.ts`, `vmTasks.ts`, `vmHelp.ts`.
- **Quatre types de machines**, couleur ET forme : modele (losange violet), clone lie COW (rond turquoise),
  copie integrale (carre or), autonome (anneau vert). La provenance (`meta.lineage`) est conservee meme si un
  ancetre est supprime. Un modele ne se supprime ni ne redevient machine tant que des clones lies en dependent.
- **Passage en modele** : dialogue qui explique ou la machine va et pourquoi elle quitte « machines » ; l'onglet
  « modeles » pulse et la carte arrive en surbrillance.
- **Taches** : chaque travail (`/vms-console/jobs`) a un titre lisible (`title`), un type, des etapes et un journal.
  La pastille « tache en cours » d'une machine ouvre sa tache.
- **Bibliotheque** : recherche cote client a chaque lettre (sans accents, tous les mots), filtres, plusieurs
  editions par distribution (avec ou sans interface). « Mon environnement » (barre, raccourcis, lanceur, terminal,
  outils) ; les trois premiers demandent une interface graphique. Le bouton « deployer » reste grise tant que l'outil
  MCP de creation n'existe pas (`deployable:false` + `reason` renvoyes par l'API).
- **Backend** (`lyra-control-api`, branche `feat/vms-hub`) : `lib/vm_meta.py` (fiches dans `vm_meta.json`),
  `vm_overview.py`, `vm_library.py`, `vm_jobs.py`, `vm_snapshots.py`, `routers/vms_hub.py` inclus AVANT
  `vms_console` dans `main.py` (sinon `/vms-console/overview` est pris pour une VM).
- **Contrat** : `src/lib/__fixtures__/vmhub.backend.json` = reponse reelle du backend (demon simule), verifiee par
  `vmHubContract.test.ts`. Regenerer si l'API change.
- **Tests** : `npm run bench:vms` (budgets), `npm run build:demo && npm run e2e:vms` (16 scenarios dans Chrome via
  `scripts/e2e/cdp.mjs`, sans dependance ni backend).
- Piege trouve par le benchmark : une detection de cycle en O(n^2) dans `treeOf` ; un `Math.max(...tableau)` sur
  20000 noeuds depasse la pile. Garder ces calculs iteratifs.
- **Lot 2 (2026-11-08, branche `feat/vms-hub-2`)** : alimentation complete (`lib/vmPower.ts` + `VmRow.tsx` : en
  marche = pause, redemarrer, arreter, forcer ; en pause = reprendre, forcer ; eteinte = demarrer ; meme jeton
  `vm_<action>_<vm>`), onglet materiel (`components/vmhub/Hardware.tsx`, logique pure `lib/vmHardware.ts` :
  `diffHardware` n'envoie que les champs modifies et ajoute `firmware: uefi` avec `secure_boot: true`,
  `validateHardware` applique les regles du contrat et `needs_stop` de l'API, `moveBoot`), aide `hw-*`, `pause`,
  `needs-stop`, snapshot `current` de l'API marque dans l'arbre, deploiement actif quand `deployable: true`. La
  demo simule tout (`mock/data/vms.ts` : materiel par machine, edition des 14 champs ; `vmHub.ts` : `powerDemo`).
  PIEGE : un effet React qui change `phase` et pose son minuteur de retour dans le MEME effet voit ce minuteur
  annule par son propre nettoyage (la rangee restait « fait ») : le retour au repos est un effet a part.
  20 scenarios e2e.
- **Lot 3 (2026-11-08, branche `feat/vm-view`) : onglet « écran » et terminal serie.** `components/vmhub/Screen.tsx`
  (entre snapshots et materiel) : GET `/vms-console/{vm}/view` puis verdict pur (`lib/vmView.ts` : eteinte « démarre-la
  pour la voir », SPICE ou sans affichage -> bouton « passer en VNC » / « ajouter un affichage VNC » = `/edit
  {display:'vnc'}`, grise avec la raison si la machine tourne, VNC -> « se connecter »). On ne se connecte JAMAIS tout
  seul : jeton `vm_view_<vm>` de 30 s (`vmHubApi.viewToken`, la chaine va dans l'adresse du WebSocket, jamais la cle
  API) et vue exclusive. `Serial.tsx` = sous-onglet « terminal » de la console (l'ancien ExecPanel est « commandes ») :
  xterm.js, flux binaire, `{"resize":[cols,rows]}` en texte. Les composants ne connaissent qu'une interface de source
  (`lib/vmViewSources.ts`) : `vmViewVnc.ts` / `vmViewSerial.ts` en vrai, `mock/vmViewDemo.ts` en demo (faux ecran
  anime, faux terminal a echo) ; la condition lit `import.meta.env` DANS ce module, sinon le bundler ne replie pas la
  branche morte et noVNC entre dans la demo.
  **Dependances de production** `@novnc/novnc` 1.7.0, `@xterm/xterm` 6.0.0, `@xterm/addon-fit` 0.11.0 (versions
  exactes) : des clients de protocole, pas des bibliotheques d'interface — la regle « aucune lib UI » tient. Chargees
  par `import()` : blocs a part `rfb` 187 Ko (56 Ko gzip) et `vmTerminal` 333 Ko (84 Ko gzip). noVNC n'a pas de types :
  `src/novnc.d.ts`.
  **Plein ecran** : classe `.vh-plein` (vmhub.css) qui reprend la regle de l'encoche de god eye (`stage.css`) :
  haut decale de `max(env(safe-area-inset-top), 30px)` sur tactile, autres bords par `env()`. PIEGE : l'animation
  d'entree `.vh-enter>*` (transform, fill-mode both) fait de chaque bloc un contenant pour `position:fixed`, meme finie ;
  `.vh-enter>*:has(.vh-plein){animation:none}` la retire. Codes de fermeture du pont traduits (`closeReason`) : 4401
  arrive comme une poignee de main echouee (jamais ouvert -> « jeton refusé ou expiré »), 4404, 4409, 4503, 1009, 1000.
  Aide : `screen-vnc`, `serial`, `cad`, `fullscreen-kbd`, `hw-display` complete. 22 scenarios e2e. Essai reel passe
  (console du noyau en noVNC, `cirros login:` en serie).
  Apres revue : clavier tactile = `<textarea class="vh-kbd">` cache + `lib/vmKeys.ts` (keysyms X11, pur, teste) ->
  `rfb.sendKey` ; `rfb.focus()` sur le canvas ne fait PAS monter le clavier Android. Sources avec `AbortSignal` +
  compteur de generation : quitter pendant l'ouverture ne laisse aucun flux (la vue VNC est exclusive, 4409 pendant 10
  min sinon). Plein ecran et bouton retour : `lib/useFullscreenOverlay.ts` passe par la garde `lib/navGuard` (fermer
  et refuser la sortie, App rend l'entree d'historique) — ne pas ajouter de `pushState` a soi, il se disputerait le
  `popstate` avec App. `credentialsrequired` -> refus explicite ; proxy Vite `ws: true` pour les flux en dev.
