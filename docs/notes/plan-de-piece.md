# Plan de pièce

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## Plan de piece : vue 3D et ruban deplacable (2026-10-06, soir)
- **Vue 3D** (`components/RoomPlan3D.tsx`, projection pure `lib/plan3d.ts`
  testee) : projection orthographique
  yaw + inclinaison. Lecture seule : on tourne autour (glisser de cote,
  fleches, curseur d'inclinaison), on selectionne en touchant ; le deplacement
  se fait dans la vue de dessus. Un appui ne selectionne qu'au relachement et
  s'il n'a pas tourne la vue. TV, ruban et lampes sont tries par profondeur.
- **Ruban LED** : chaque segment = centre, angle (degres, sens horaire vu de
  dessus, 0 = le long de la largeur) et longueur. Glisser deplace tout le
  ruban d'un bloc (case a decocher pour un
  segment seul). Pas de hauteur stockee : dessine a min(180 cm, plafond - 20).
- **Ne pas s'ecraser entre clients** : GET /plan renvoie `rev` (empreinte du plan),
  PUT la verifie et refuse si le plan a change entre-temps (`stale`). Le ruban
  et la TV ne sont envoyes que s'ils ont ete modifies ici (`toPayload(draft, saved)`).
- Piege de hauteur : `tv.pos.z` est une hauteur depuis le SOL, alors que le
  `pos.z` des lampes est centre sur la mi-hauteur.

## Plan de piece : ruban reglable comme les lampes (2026-10-13)
Non commite.
- Le ruban Hue (gradient lightstrip) a 7 segments pilotables, de tailles inegales (1, 1, 3,
  3, 3, 1, 1 pixels sur 13) : GET /plan/ruban-hue le lit sur le pont (API v2, ressource
  `entertainment` ; `lib/hue_strip.py` pur, teste).
- PUT /plan accepte, par segment : position, angle, LONGUEUR et HAUTEUR (`z`, cm ; `None` =
  jamais reglee), et un NOMBRE de segments de 1 a 40 (voir `lib/plan_store.py`).
- Ecran : `lib/plan.ts` (`segHeight`, `setSegHeight`, `setSegLength`, `addSeg`,
  `removeSeg`, `resampleStrip`, testes). `resampleStrip` redecoupe en gardant le trace.
  Vue 3d : glisser un segment regle sa hauteur (tout le ruban si la case est cochee).
- Applique le 2026-10-13 sur le plan reel : 7 segments. Le plan est aujourd'hui stocke par
  l'API (voir la section suivante).

## Plan de piece : propriete de neutroncore (2026-11-08)
- HALO n'est plus une application a part : l'ambiance, le plan et la lumiere vivent dans
  neutroncore. Le plan est enregistre par l'API dans `$NEUTRONCORE_STATE/plan.json`, au format
  de GET /plan (cm, centre de la piece, identifiants Hue reels, `lib/plan_store.py`), sans
  adaptateur de format. Sans plan enregistre, GET /plan renvoie une piece vide. L'ancien fichier
  `~/.config/halo_plan.json` n'est lu par rien (la migration, faite le 2026-11-08, a ete retiree
  du depot de l'API : elle reste dans l'historique git) ; il peut etre archive ou supprime.
- La TV se deplace dans la vue de dessus (`moveTv`, `TV_ID`) et est envoyee par PUT /plan
  (`tv: { pos }`) ; sa hauteur reste celle du plan.
- Fait cote API (2026-11-09) : plus de `/launcher/halo` ni de jeton `launcher_halo`. La TV, le
  pont Hue (Ambilight, Ambilight+Hue, couleurs LED) et les ecrans du PC sont pilotes par
  `lib/tv_ambilight.py` et `lib/ecrans_hypr.py` (routes `/screens`), plus par un script externe.
  La barre Quickshell appelle le meme code par `lib/tv_cli.py` (adaptateur dans le depot `ricing`).
  Le MCP `halo-light` (Hue, installeur de Lyra) est independant de tout cela.
