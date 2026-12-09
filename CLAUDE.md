# CLAUDE.md — neutroncore

Hub central de l'ecosysteme amineutron : films/series, demandes, telechargements,
sous-titres, taches de fond (tracking + Lyra), projets & mises a jour, ambiance
(TV/Hue/scenes), lanceur local (dossiers + terminaux Claude Code), chat Lyra.

## Chemins et adresses

Aucun chemin ni IP de machine en dur dans ce depot. Les chemins s'ecrivent
avec les variables que lit l'API (`config.py` de lyra-control-api), a
surcharger dans son fichier d'env :

| Variable | Defaut | Role |
|---|---|---|
| `DEV_ROOT` | `~/dev` | racine des projets (lyra, hue-mcp, lyra-control-api...) |
| `LYRA_SOCKET` | `~/.lyra/lyra.sock` | socket UNIX du daemon Lyra |
| `NEUTRONCORE_STATE` | `~/.neutroncore` | etat persistant (watchlist, fiches, reglages notif) |

Les IP vont dans `.env.local` (modele `.env.example`, valeurs de
documentation) ; on ecrit `<IP_TAILSCALE>` dans la doc.

## Architecture

- **Frontend** (ce depot) : Vite + React 19 + TypeScript, PWA. Aucune lib UI —
  design system maison dans `src/styles.css` (tokens issus du branding
  amineutron : or #f6c177, rose #eb6f92, aubergine #0e0a10 ; polices JetBrains
  Mono + Cantarell auto-hebergees dans `public/fonts/`).
- **Backend** : `$DEV_ROOT/mobile/lyra-control-api` (FastAPI :9876) — un router par
  domaine dans `routers/` (media, lanceur, chat Lyra, tv, hue, automatisations,
  God Eye, VMs...).
- **Serving** : `npm run build` -> `dist/`, monte par FastAPI sur
  `http://<host>:9876/app/` (StaticFiles). Pas de deploiement separe.
- **Auth** : cle Bearer (LYRA_CONTROL_API_KEY de `~/.lyra-control.env`), saisie
  au premier lancement, stockee en localStorage. Actions destructives : token
  HMAC 30 s via `GET /auth/token` renvoye en header `X-Confirm`.
- **Chat Lyra** : POST /lyra/chat en SSE (pont vers le socket UNIX du daemon
  `$LYRA_SOCKET`, protocole JSON-lines) ; reponses aux confirmations via
  POST /lyra/answer.
- **TV / Denon / Hue** (roadmap #73, 2026-09-24) : les routers `tv` et `hue`
  ne parlent plus aux appareils. Chaque route nomme un outil MCP (`tv.*`,
  `denon.*`, `hue.*`) et l'envoie au daemon par le message `{"type": "tool"}`
  (`lib/lyra_tools.py`), sans passer par le modele : ~10-40 ms a chaud.
  Seules les lectures sans equivalent MCP (couleurs, apercus de scene,
  positions Entertainment) lisent encore le pont Hue (`lib/hue_client.py`).
  neutroncore regroupe donc les MCP, il ne les reimplemente pas.
- **VMs** (2026-09-24) : `GET /services/vms` (outil `fedora.vm_status`, a la
  demande, cache 10 s, dernier etat connu si le demon tombe) et
  `POST /services/vms/{vm}/{start|stop|force_stop}` (jeton `vm_<action>_<vm>`).
  Jamais de `virsh` direct depuis l'API : sans `LIBVIRT_DEFAULT_URI`, il lit
  `qemu:///session`, vide.

## Commandes

```bash
npm run dev      # dev server Vite (proxy API vers :9876)
npm run build    # tsc + vite build -> dist/ (c'est le deploiement)
```

Apres un build, l'app est immediatement servie par le service
`lyra-control-api.service` (pas de restart necessaire pour le statique ;
restart requis si le backend change) :

```bash
systemctl --user restart lyra-control-api.service
```

L'API tourne dans son propre environnement `.venv` (depuis le 2026-10-15, `requirements.txt` +
`requirements-dev.txt` pour les tests) : le Python du systeme epinglait `cryptography` 44 (failles
connues) et `pyOpenSSL` de Fedora interdit de le monter au-dela de 45. Ses tests se lancent avec
`.venv/bin/python -m pytest -q`.

Un restart ne tue plus les kitty ouvertes par le lanceur (elles tournent dans
leur propre scope via `systemd-run --scope`) ; l'arret prend 5 s maximum
(`timeout_graceful_shutdown`).

## Conventions

- Polling differencie gate par visibilite : hook `usePoll` (src/lib/poll.ts) —
  5 s pour l'actif (torrents, sessions), 30-60 s pour le reste. Pas de
  WebSocket (sauf SSE du chat Lyra).
- Chaque ecran = un fichier dans `src/screens/`, primitives partagees dans
  `src/components/ui.tsx`. Garder les ecrans sous ~200 lignes.
- Jamais de secret dans le code : les cles API du stack media sont lues cote
  backend depuis les configs des conteneurs (lib/media_keys.py).
- Texte UI en francais, minuscules pour le chrome (identite wordmark).

## Etat connu / dettes

- qBittorrent (regle le 2026-10-06) : le 502 sur /qbit/torrents venait d'un
  credential perime en memoire. La rotation mensuelle reecrit le blob
  `~/.config/lyra-control/qbt-password.cred` sans redemarrer l'API, et
  `LoadCredentialEncrypted` ne se relit qu'au demarrage. `lib/creds.py` relit
  donc le blob a chaque login (env > blob > credential charge). Ne pas revenir
  a une lecture seule de `$CREDENTIALS_DIRECTORY`.
- Valeurs privees : `tests/test_config_secrets.py` (lyra-control-api) echoue si
  une IP tailnet ou un chemin `/home/...` reapparait dans un fichier suivi.
  Les adresses de machine n'ont plus de defaut reel dans `config.py`.
- La maquette design de reference est publiee en artifact Claude
  (« neutroncore — maquette ») ; source dans le scratchpad de session.

## Notes par sujet

Le détail de chaque chantier est dans `docs/notes/`, par ordre chronologique. Lire le
fichier du sujet avant d'y travailler ; ces notes datent les décisions, le code fait foi.

| Tu travailles sur | Lire |
|---|---|
| Lanceur, sessions Claude Code, branches par session | `docs/notes/sessions-claude-code.md`, `docs/SESSIONS.md` |
| Automatisations (blocs, diagramme, Lyra) | `docs/notes/automatisations.md` |
| Rappels de l'agenda, réveil | `docs/notes/agenda-reveil.md` |
| Atelier 3d (modelisation-3d dans neutroncore) | `docs/notes/atelier-3d.md` |
| Lumière 3d, pad, sets, mix de scènes | `docs/notes/lumiere-3d.md`, `docs/djlight-lampes.md`, `docs/djlight-banc-essai.md` |
| Plan de pièce | `docs/notes/plan-de-piece.md` |
| Caméra avec détourage | `docs/notes/camera.md` |
| God Eye | `docs/notes/god-eye.md` |
| Hub des VMs | `docs/notes/hub-vms.md`, `docs/vms-hub.md` |
| Affichage téléphone, application Android (Capacitor) | `docs/notes/telephone-android.md` |
| Installation, éléments facultatifs | `docs/notes/installation.md` |
| Historique : app bureau, v3 à v5, tour, lots de volets | `docs/notes/historique-versions.md` |
