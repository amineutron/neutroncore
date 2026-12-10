# Rappels de l'agenda et réveil

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## Rappels de l'agenda : le reveil (2026-10-17)
Non commite.
- Un evenement manuel porte `rappel` : `{minutes_avant, moyens: [app, telephone, tele, sonnerie], sonnerie,
  sortie, duree_min, progressif}` (`null` = aucun). Formulaire `components/RappelForm.tsx`, logique pure
  `lib/rappels.ts` (testee). La case « a traiter » (`notify`) reste a part.
- API : `lib/rappels.py` (pur, teste) + `routers/rappels.py`. Le planificateur ne sonde rien en boucle : il
  dort jusqu'au prochain rappel ou a sa verification une heure avant, relit l'horloge au plus tous les quarts
  d'heure, et est reveille par toute creation, modification ou suppression d'evenement. Un rappel est note
  « donne » AVANT d'etre execute (jamais deux fois) ; rate de moins de 10 min (API arretee) il est donne
  quand meme, au-dela il est signale « manque ». Etat dans `$NEUTRONCORE_STATE/rappels.json`.
- Tele : allumage, 8 s d'attente, entree du PC (`TV_PC_SOURCE`, defaut hdmi1), ecran du PC reveille.
  Sonnerie : `pw-play --target` sur la sortie choisie, en boucle jusqu'a « arreter » ou `duree_min`, volume
  qui monte sur la premiere minute. Sortie `tele` = la sortie son dont le port HDMI actif porte l'appareil
  `TV_MONITOR_MATCH` (lu par `pactl -f json`, avec `LC_ALL=C` sinon le JSON est casse).
- Banque de sonneries (`components/SonnerieBank.tsx`) : 22 fabriquees par l'API (`lib/sonneries.py`,
  partiels additionnes : marimba, cloche, boite a musique, harpe, orgue... et melodies originales), rangees
  en douces / melodies / classiques / energiques, plus les sons freedesktop presents et « mes sons »
  (import wav, ogg, flac, mp3 de 10 Mo au plus dans `$NEUTRONCORE_STATE/sonneries/`, retrait par jeton
  `sonnerie_supprimer`). WAV ecrits une fois dans `$NEUTRONCORE_STATE/sonneries_generees/<id>-v<VERSION>.wav` :
  changer un son = monter `sonneries.VERSION`. La demo recopie la banque (`src/mock/data/system.ts`).
  Chaque son s'ecoute sur cet appareil (fichier charge avec la cle) ou sur une sortie du PC.
- PIEGE son muet (2026-10-17) : `pw-play` joue par defaut en role « Music », dont WirePlumber restaure le
  volume memorise (ici 0,3 % : sonnerie inaudible). Toujours `--media-role Alarm -P '{ state.restore-props = false }'`.
  `volume_sortie` (5-100 %) regle la sortie son du PC pendant la sonnerie (et la sort de la sourdine),
  remis ensuite ; POST /agenda/rappels/sortie-volume regle une sortie tout de suite (curseur de la banque).
- Arreter : grand bouton « arreter le reveil » en tete de l'accueil et de l'agenda, bandeau sur les autres
  ecrans (`components/RappelEnCours.tsx`, releve 10 s).
- Volume du reveil (`volume`, 0 a `DENON_MAX`) : le son de la tele sort par l'ampli en ARC, c'est donc le
  volume de l'ampli qui est regle, seulement si la sonnerie sort par la tele ; l'ampli s'allume avec la tele
  (CEC), on l'attend 20 s. Le volume d'avant est remis a l'arret, arrondi a l'entier (l'outil
  `denon.volume_set` ne prend pas les demi-pas : 31,5 revient a 32).
- Le souvenir de « remettre la tele comme avant » expire au bout de 6 h (`tv_display.MEMOIRE_MAX_S`).
