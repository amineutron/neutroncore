# Lumière 3d et mix de scènes

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## Lumiere 3d (2026-10-13) — effets dans l'espace, pad, sets, vraies lampes par huebeat
Non commite. Ecran dedie `lumiere` (groupe maison) ; le plan de piece y renvoie par un bouton.
- **Moteur pur** `lib/spatialFx.ts` (teste) : un effet est une forme dans la piece ; chaque
  appareil prend ce qui passe a sa position. `apport` puis `evaluer` (effets superposes).
  Effets : onde de choc, mur de lumiere (3 sens), source mobile, maree, phare. Le temps est en
  PULSATIONS (float). Repere : cm, x/y centres, z depuis le sol.
- **Le meme calcul en Python** dans huebeat : `~/dev/ironman-hue/spatial_fx.py` (memes cas de
  test). Changer un effet = les DEUX fichiers, sinon le banc d'essai ment.
- **Lieux** `lib/spatialVenues.ts` : `pieceReelle(plan)` (vraies lampes), et deux scenes
  simulees FIXES (`salonEquipe`, `club`). Rendu `lib/spatialScene.ts` (three.js, sans decision).
- **Vraies lampes** : c'est huebeat qui les pilote (flux temps reel vers le pont, detection
  des temps). L'API ecrit `/tmp/lyra_hue_beat.spatial.json` (scene + position de chaque canal
  dans la piece) ; huebeat le relit 5 fois par seconde et, tant qu'il est actif, remplace ses
  layouts band/full par l'effet spatial. `{"actif": false}` lui rend la main.
  Position des canaux : `lib/spatial.positions_canaux` (zone Entertainment la plus fournie du
  pont, API v2) ; une lampe prend sa place du plan par son nom (`associer` : noms identiques
  d'abord), un canal du ruban le milieu de ses segments. Ici : 7 canaux, zone « Coin tele ».
- **Horloge** : `positionDansLeTemps` (TS) = `position_dans_le_temps` (Python). Chaque temps
  detecte repart d'un entier ; sans musique, l'effet tourne librement a 120. L'etat de huebeat
  donne `beat_count`, `beat_ts`, `bpm` ; l'ecran mesure le decalage d'horloge avec l'API.
- **Pad et sets** : `$NEUTRONCORE_STATE/spatial.json`, `lib/spatial.py` (valide, teste),
  `routers/spatial.py` (GET /spatial, PUT /spatial/scenes|sets/{id|new}, DELETE avec jeton
  `spatial_supprimer`, POST /spatial/reel). Scene : source en POURCENTAGE de la piece. Set :
  etapes `{scene, mesures}`. Scenes de depart a identifiants FIXES (`depart01`...).
  C'est l'ECRAN qui fait avancer un set (`etapeDuSet`) : ecran ferme, le set s'arrete sur sa
  scene. Enregistrer un set = `frappesEnSet` (frappes du pad arrondies a la mesure).
- **Trois pannes de huebeat trouvees en route** (aucune liee a ce volet) : hue-mcp le lancait
  avec son propre Python, sans numpy (-> `HUE_BEAT_PYTHON`, non commite dans hue-mcp) ;
  hue-mcp n'avait pas PyYAML, donc ne lisait pas `secrets.yaml` (-> dependance ajoutee) ;
  dans la config locale de Lyra, adresse du pont perimee et `beat_username` qui n'etait pas
  l'identifiant appaire avec `clientkey` (DTLS refuse : « bad record mac »).
- PIEGE : ne jamais retirer `/tmp/ironman_hue.pid` a la main. Je l'ai fait pendant le
  diagnostic : hue-mcp a cru huebeat arrete et en a lance un second ; deux instances sur la
  meme zone se marchent dessus, et arreter l'une coupe le flux de l'autre.
- Ajouts du soir : effet `raz` (raz de maree : le front s'eloigne du point source en plan,
  et derriere lui la lumiere remplit la hauteur depuis `depart` = bas, centre — la hauteur
  du point, vers le haut et le bas — ou haut ; une vague par mesure). Palette `arcenciel` :
  la couleur ne vient plus de l'effet mais de l'endroit (`arcEnCiel` : teinte selon la
  distance au point source, qui defile) ; huebeat recoit le drapeau `arc_en_ciel`. Le point
  source se pose aussi au double-clic sur le sol de la scene (`SpatialScene.onPlace`).
  Les trois existent en TS, en Python (huebeat) et dans la validation de l'API.
- Lumiere 3d, reglages communs et boule a la main : `commun` dans `spatial.json` (PUT
  /spatial/commun) = intensite generale, sensibilite, et forme de la pulsation (attaque,
  retombee, profondeur, plancher), appliques a TOUTES les scenes par `gainPulsation` /
  `gain_pulsation` (TS et Python, memes tests). Profondeur 0 par defaut : rien ne change
  tant qu'on n'y touche pas. La sensibilite regle la detection des temps de huebeat
  (curseur 0-100 -> multiplicateur 3,0-0,5 ; 68 = son reglage d'origine) et ne sert donc
  que sur les vraies lampes. Changer un reglage commun rejoue la scene en cours sur les lampes.
  Le point source se glisse a la souris dans la scene (boule : a sa hauteur ; fleche
  au-dessus : hauteur ; double clic : pose au sol) et se saisit en centimetres (mur gauche,
  mur de la tv, hauteur), stocke au dixieme de pour-cent de la piece. Les erreurs de console
  vues en test viennent d'evenements de pointeur fabriques (OrbitControls), pas d'un vrai usage.

## Lumiere 3d : lancement en un geste, peripherique du tempo (2026-10-13, nuit)
Non commite.
- **Grand bouton** `.lu-direct` (ecran lumiere) : POST /spatial/direct {scene} lance huebeat s'il ne
  tourne pas puis joue la scene en cours ; POST /spatial/arret arrete tout. L'ancien bouton
  « piloter les vraies lampes » restait grise tant que huebeat n'etait pas lance a part : c'est ce
  qui donnait l'impression qu'il ne marchait pas. L'ecran rouvert pendant que les lampes jouent
  reprend l'etat « en direct » (`reel` + `huebeat.actif`).
- **Peripherique du tempo** : GET /spatial renvoie `peripheriques` (sorties d'abord, puis micros ;
  `actif` = du son en ce moment) et `peripherique` ('' = reglage d'origine de huebeat). PUT
  /spatial/peripherique {nom} ecrit le choix (lu par `hue_beat.py` au demarrage) et relance huebeat
  s'il tourne. Un nom sans marque lisible est affiche « carte son interne ».
- **Scene « neutron »** : palette `neutron` (bleu reacteur, rouge armure, blanc), onde + phare, source
  a la position de la tele. Meme palette en Python et en TS.

## Lumiere 3d : silence, legendes animees, pad personnalisable (2026-10-14)
Non commite.
- **Rien ne joue = rien ne s'allume** : huebeat faisait tourner l'effet en roue libre a 120 sans son.
  `spatial_fx.gain_silence` (teste) : plein tant qu'il y a du son, fondu vers 0 apres 1,2 s de silence
  sur le peripherique ecoute, rallumage au premier son. L'etat de huebeat publie `silence`, relaye par
  GET /spatial ; l'ecran eteint alors aussi le banc d'essai et le dit. Ne vaut que pour les effets dans
  l'espace, pas pour les layouts habituels de huebeat.
- **Legende + apercu anime** de chaque reglage commun : `lib/spatialApercu.ts` (pur, teste : balayage
  mini -> maxi, lampe temoin calculee par le vrai `gainPulsation`, textes `LEGENDES`, bornes `BORNES`)
  et `components/lumiere/ApercuReglage.tsx` (bulle au survol ou au focus de « voir l'effet » ; la toile
  ne tourne que bulle ouverte). Ajouter un reglage commun = une entree dans `BORNES` et `LEGENDES`.
- **Pad** : « renommer » (nom du champ), fleches pour deplacer la touche (PUT /spatial/scenes/ordre
  {ordre}, `sp.ranger` : memes scenes exactement), palette `libre` = 1 a 6 couleurs `#rrggbb` portees
  par la scene (`couleurs`, `couleursDe` / `couleurs_de`). huebeat recevait deja des couleurs, pas un nom.
- Test fragile vu au passage (lyra-control-api) : `test_plafond_par_jour_applique` echouait juste apres
  minuit (son passage « il y a 10 min » tombait la veille, puis le delai minimal bloquait en silence).
  Corrige (API #20) : l'horloge du routeur est figee a midi, le test ne depend plus de l'heure.

## Lumiere 3d : mode 2d, blocs repliables, reglages communs fiables (2026-10-14, suite)
Non commite.
- **2d ou 3d** (champ `mode` d'une scene, `3d` par defaut) : en 3d la lumiere voyage depuis le point
  source, donc une lampe eloignee s'allume APRES le temps — c'est ce qui donnait l'impression d'un
  tempo decale par rapport au huebeat d'origine. En 2d (`evaluer2d` / `evaluer_2d`, memes tests) il
  n'y a pas de trajet : sur chaque temps les lampes s'allument d'un coup puis retombent selon la
  pulsation (attaque, retombee, plancher ; la « force » ne sert pas en 2d). `groupe` = `tous` ou
  `alterne` (une lampe sur deux, l'autre moitie au temps suivant : la scene Iron Man). Les voisins
  sont definis par `rangs` (appareils ranges de gauche a droite), calcule par huebeat a la lecture
  de la config et par `SceneView` pour le banc d'essai. La scene de depart « neutron » est en 2d alterne.
- **Reglages communs qui n'arrivaient plus aux lampes** : PUT /spatial/commun rejouait un souvenir en
  memoire (`_derniere`), perdu a chaque redemarrage de l'API. Il repart maintenant du fichier que
  huebeat lit (`sp.avec_commun`, teste). Sous un curseur, une ligne rose dit quand il est sans effet
  (attaque, retombee, plancher tant que la force de la pulsation est a 0, en 3d).
- **Blocs repliables** (`components/lumiere/Bloc.tsx`) : pad, sets, musique, pulsation, reglages de la
  scene ; etat retenu dans `neutroncore_lumiere_blocs`. Replies au depart : sets, musique, pulsation.
- huebeat ne relit pas son code a chaud : apres une modification de `spatial_fx.py`, il faut
  l'arreter et le relancer (grand bouton), sinon il joue l'ancienne version.

## Lumiere 3d : horloge au tempo, bloc « respiration » simplifie (2026-10-14, nuit)
Non commite.
- **Les lampes reagissaient a un temps sur trois** (mesure : 8 temps comptes en 18 s a 94 par minute).
  Deux causes. (1) `beat_count` de huebeat ne compte pas un temps plus faible que le fade en cours, et
  ce fade ne redescend jamais pendant que les effets dans l'espace jouent : compteur propre
  `spatial_count` (chaque detection, plus les temps qu'elle a manques : `temps_ecoules`). (2) Entre deux
  detections l'horloge attendait au bord du temps suivant : `position_dans_le_temps` continue maintenant
  au tempo mesure des qu'il est connu, et chaque detection la recale. Le banc d'essai faisait deja le
  metronome, d'ou l'ecart avec les lampes. Memes regles en TS ; GET /spatial rend `spatial_count` sous
  le nom `beat_count`.
- **Avance** : l'horloge des lampes est en avance de `HUE_BEAT_AVANCE_MS` (120 par defaut, 0 a 400) pour
  compenser capture, analyse, pont et ampoules. N'agit qu'une fois le tempo trouve.
- **2d sans gamma** : le niveau y est deja une enveloppe au carre ; le carre de plus retardait la montee.
- **Bloc « respiration et intensite »** : intensite, « la lumiere arrive », « la lumiere repart » ; en 3d
  s'ajoute la force de la respiration (toucher arrive ou repart quand elle est a 0 la met a 70, avec un
  message). Plancher et sensibilite sont dans « reglages fins ».

## Mix de scenes : 2d et 3d ensemble, par priorite (2026-10-20)
Non commite. Ecran lumiere, bloc avance « mixer des scenes » (`components/lumiere/MixEditeur.tsx`) ; une touche « mix » au pad.
- **Modele** : un mix = une liste ORDONNEE de couches `{scene: <id du pad>, canaux?: ["3","4"]}` (1 a 6). La premiere est la
  plus prioritaire. `canaux` absent = toutes les lampes ; sinon la couche ne joue que sur ces canaux de huebeat (le
  ruban a plusieurs canaux, regroupes par lampe dans l'editeur : `groupesDeLampes`). Stocke dans `spatial.json` (`mixes`),
  revalide a chaque lecture : une scene retiree du pad emporte sa couche, un mix sans couche disparait (`nettoyer_mixes`).
- **Regle de calcul** : la lumiere EMISE de chaque couche (gamma applique avant : 3d au carre, 2d lineaire) se superpose du
  bas vers le haut ; la couche du dessus MASQUE les dessous la ou elle eclaire (couverture = son canal le plus fort), les laisse
  voir la ou elle est faible ou eteinte. Jamais au-dela de 1. Une couche ne compte que pour les canaux qu'elle vise ; un canal que
  personne ne vise reste eteint. Scene seule : resultat identique a avant (le gamma est le meme, applique dans `sortie_lampe`).
  L'alternance 2d (`groupe: alterne`) se compte DANS le groupe vise (rangs recalcules sur les canaux de la couche).
- **Deux implementations, memes cas de test** : `spatial_fx.py` de huebeat (`sortie_lampe`, `superposer`, `sortie_mix`, test
  `test_spatial_mix.py`) et `src/lib/spatialMix.ts` (`sortieMix`, `superposer`, `spatialMix.test.ts`). Changer la regle = les DEUX.
  Preview : un appareil du banc d'essai se rattache au canal le plus proche dans le plan (`canalLePlusProche`, hauteur ignoree) ;
  le ciblage n'a de sens que dans « ma piece » (autres lieux : la couche joue partout). L'apercu superpose SANS le gamma des
  lampes (`lumiereMontree`) : une couche seule se voit exactement comme la meme scene seule (pas de saut de luminosite), mais dans
  un mix 2d + 3d la 3d parait un peu plus forte qu'en vrai (limite listee dans `LIMITES_APERCU`).
- **API** : `PUT /spatial/mixes/{id|new}` (couches = ids de scenes), `DELETE /spatial/mixes/{id}` (meme jeton que scenes et sets),
  `POST /spatial/reel` et `/spatial/direct` acceptent `{mix: {nom, couches: [{scene: <scene entiere>, canaux?}]}}` au lieu de
  `{scene}` (on joue aussi ce qui n'est pas enregistre). `lib/spatial.config_huebeat_mix` ecrit pour huebeat la config de la
  couche du dessus (reglages communs, `canaux` reduit a ceux qu'elle vise) + `mix: [config de chaque couche]` ; une couche dont
  aucune lampe n'est au plan est ecartee, s'il n'en reste qu'une c'est une scene seule. `avec_commun` met a jour TOUTES les couches.
- **huebeat** (`spatial_fx.lire_config`) : lit `mix` (6 couches au plus, une couche abimee est ecartee, pas le mix ; pas de mix
  imbrique). Ne relit pas son code a chaud : le relancer apres un changement de `spatial_fx.py`.
- **Lampes et ecran restent d'accord** : tant qu'un mix joue en direct, tout changement de son contenu (mix enregistre, scene
  retouchee ou supprimee) est renvoye aux lampes 400 ms apres (`mixEnvoye`) ; un mix retire du pad rend les lampes a la scene en
  cours ; l'ecran rouvert retrouve le mix par `reel.mix` + son nom (`est_mix` dans la config de huebeat). `_derniere` (API) retient
  le genre (scene ou mix) pour rejouer apres un changement de peripherique audio. `/spatial/direct` valide AVANT de lancer huebeat.
- **Ecran** : jouer un mix = `mixActif` ; retoucher une scene (`regler`) ou en activer une autre quitte le mix. Le brouillon en
  cours d'edition est montre dans la piece 3d sans rien envoyer aux lampes ; pour les lampes : enregistrer puis « jouer ».
  Les mix ne sont pas (encore) retenus dans un set enregistre, ni jouables depuis un set ou un moment.
- Mode demo : `src/mock/data/lumiere.ts` retient les mix en memoire (PUT/DELETE, nettoyage a la suppression d'une scene).
