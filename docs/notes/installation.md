# Installation : éléments facultatifs

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## Installation : elements facultatifs (verifie le 2026-10-14)
Non commite.
- Essai : l'API lancee dans un dossier vide (aucun projet, aucun reglage, aucun appareil) repond sur ses
  74 routes de lecture sans une seule erreur 500 ; les actions des elements absents echouent avec une
  phrase (« environnement Python de la camera introuvable », « pont Hue injoignable »...). Le tableau des
  elements facultatifs est dans le README.
- Deux retouches : au depart, « branches & PR » ne suit que les depots presents sous `DEV_ROOT`
  (`lire_reglages(etat, racine)`) ; GET /camera rend `installee` et l'ecran le dit.
- PIEGE : une copie de test de l'API n'est pas isolee de huebeat. `routers/spatial.py` lit et ecrit les
  fichiers communs `/tmp/lyra_hue_beat.*` : y appeler /spatial/arret ou /spatial/reel agit sur les vraies
  lampes. N'y faire que des lectures.
- Installeur de Lyra (`lyra/installer/core/catalog.yaml`) : chaque MCP est une case a cocher ; neutroncore
  et lyra-control-api n'y figurent pas (installation a la main, voir README).
- **Ce que huebeat entend** (2026-10-14) : `components/lumiere/Ecoute.tsx` sous la sensibilite, dans le bloc
  « musique ». huebeat publie six fois par seconde `/tmp/lyra_hue_beat.ecoute.json` (niveaux du son, seuil
  a depasser, temps pris, sur 3,6 s) tant qu'une scene de neutroncore joue ; GET /spatial/ecoute le valide
  (`sp.lire_ecoute`, teste) ; l'ecran le releve toutes les 180 ms (`echelleEcoute`, teste). Une barre rose
  passe le seuil mais est ecartee : huebeat ne prend pas deux temps a moins de 500 ms.
  Verifie sur des donnees simulees seulement, pas encore sur de la vraie musique.
- PIEGE corrige (2026-10-14) : `test_hue_beat_ctrl.py` (ironman-hue) effacait le VRAI fichier pid et le vrai
  fichier d'etat de huebeat pour simuler son absence. Lance pendant que huebeat tourne, hue-mcp le croyait
  arrete : plus moyen de l'arreter depuis l'app, et risque de seconde instance. Le test travaille maintenant
  sur des chemins a part. Si le fichier pid manque alors que le processus vit, le reecrire avec son pid.
- **Rien de pris = rien d'allume** (2026-10-14) : l'horloge au tempo comblait les temps manques sans limite,
  donc les lampes pulsaient encore avec la sensibilite a 0. `gain_sans_temps` (huebeat, teste) : quatre temps
  combles au plus, puis extinction en un temps ; jamais rien pris = eteint. Le drapeau `silence` de l'etat
  couvre maintenant les deux cas (aucun son, ou aucun temps pris).
- **Sensibilite automatique** (2026-10-14) : bouton « auto » a cote du curseur (`commun.auto`, PUT /spatial/commun).
  huebeat recalcule alors son multiplicateur quatre fois par seconde, d'un coup, d'apres ce qu'il vient
  d'entendre (`sensibilite_auto`, teste) : seuil a 40 % du chemin entre le niveau courant de la musique
  (mediane des sons audibles) et ses coups (ses 4 % les plus forts), donc independant du volume. Trop peu de
  son pour juger (silence, debut de piste) = reglage tres ouvert, pour prendre les premiers coups. Il le
  rejoint vite vers le bas, doucement vers le haut. Une premiere version par tatonnement (6 % par demi-seconde)
  mettait dix secondes a converger, oscillait et ratait les debuts : ne pas y revenir.
  Le releve d'ecoute porte `multiplicateur`, rendu par l'API en position de curseur (`sensibilite`) : le
  curseur, grise, montre ou le reglage s'est pose. Mesure sur de la musique : premier temps pris apres 2 s
  d'ecoute, curseur entre 68 et 74, 6 a 9 temps pris par fenetre de 3,6 s.
- **Horloge des effets refaite** (2026-10-14, nuit) : symptome « micro-eclairs, noir puis reprise ». Chaque coup
  detecte remettait la phase a zero ; avec l'horloge en avance de 120 ms, le flash etait deja parti et repartait.
  Desormais c'est l'horloge qui porte la lumiere (`avancer`), un coup la corrige sans la relancer (`recaler` :
  demi-correction s'il est sur la grille, ignore s'il est a contretemps, grille refaite au troisieme d'affilee).
  Son tempo est a part (`tempo_stable` : ecarts ramenes dans l'octave 80-160, mediane, un quart du chemin par
  coup) : `current_bpm` de huebeat sautait entre un tempo et son double. L'etat publie `spatial_pos`,
  `spatial_ts`, `spatial_bpm`, que GET /spatial rend sous `beat_count` (decimal), `beat_ts`, `bpm`.
  Mesure : 1 correction de plus d'un huitieme de temps sur 26 coups, contre une remise a zero a chaque coup.
- **Moins de clignotement quand peu de temps sont pris** : l'horloge comble 8 temps (au lieu de 4), l'extinction
  prend deux temps, et la lumiere revient en fondu d'une demi-seconde (`_presence` dans huebeat).
- `temps_ecoules` et `position_dans_le_temps` restent dans `spatial_fx.py` mais huebeat ne s'en sert plus.
- **Duree de vie d'une pulsation** (2026-10-14) : reglage commun `vie` (curseur 0-100 -> 1, 2, 4 ou 8 temps,
  `tempsDeVie` / `temps_de_vie`). Avant, une pulsation tenait dans UN temps (environ 0,55 s a 108 par minute) :
  meme « arrive » et « repart » au maximum ne donnaient que des flashs. `phaseDeVie` / `phase_de_vie` rendent le
  numero de la pulsation et sa phase ; arrive et repart se partagent cette duree. En 2d, le groupe allume (alterne)
  et la couleur changent a chaque pulsation, plus a chaque temps ; le stroboscope reste sur le temps. Un ancien
  fichier sans `vie` vaut un temps (comportement d'avant).
- **Aperçu et pause** (2026-10-14) : barre `.lu-transport` au-dessus de la pièce 3d. Hors direct, « aperçu de
  l'animation » joue la scène depuis le début au tempo réglé ici (l'aperçu est à l'arrêt au départ ; lancer un set
  ou un enregistrement le démarre). « pause » fige l'aperçu ; en direct elle fige AUSSI les lampes : POST
  /spatial/pause {pause} écrit `pause` dans le fichier lu par huebeat (`sp.avec_pause`), qui garde la position de
  l'horloge du moment (`_pause_beat`). L'horloge continue de suivre la musique : à la reprise, les lampes retombent
  sur le temps. Une retouche pendant la pause reste figée (`sp.garder_pause`) ; un nouveau lancement (/direct) non.
  GET /spatial rend `reel.pause`.
- **Pièce 3d et lampes mieux reliées** : l'aperçu en direct calcule l'heure exactement comme huebeat. Deux écarts
  corrigés : l'avance des lampes (`spatial_avance`, rendue `huebeat.avance`) n'était pas ajoutée, et sans tempo
  l'écran repartait en roue libre à 120 alors que huebeat attend le coup suivant (`positionDansLeTemps` = `avancer`).
  Restent non montrés dans l'aperçu : le fondu de retour de huebeat (`_presence`) et ses corrections entre deux
  relevés de l'API (toutes les 1,5 s).
- **Reglages propres a chaque effet** (2026-10-14) : une scene peut porter `reglages: {<effet>: {palette, couleurs,
  intensite, source, axe, depart, respiration: {attaque, retombee, profondeur, plancher, vie}, tempo}}` ; ce qui manque
  suit la scene (couleurs, intensite, point source) ou les reglages communs (respiration). `tempo` multiplie celui de
  la musique pour cet effet (`TEMPOS` : 0,25 0,5 1 2). Valide par `sp.valider_scene` (`_valider_surcharge`), envoye a
  huebeat en `couches` (`_couche_huebeat`, cm et 0..1). La respiration y reste PARTIELLE : huebeat la complete avec
  les reglages communs du moment (`couche_de`), sinon changer un reglage commun en jouant laisserait l'effet sur
  l'ancienne base. Calcul (`evaluer` TS et Python, memes tests) : la lumiere = somme des apports plafonnee x moyenne
  des forces (intensite x respiration) ponderee par les apports ; sans reglage propre on retrouve EXACTEMENT
  l'ancien calcul. Ecran : `components/lumiere/ReglagesEffet.tsx`, un panneau par effet actif dans « reglages de la
  scene » (3d seulement : en 2d il n'y a pas d'effets). Point source propose pour onde, source mobile, raz, phare.
