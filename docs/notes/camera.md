# Caméra avec détourage

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## Camera avec detourage (2026-10-13) — reprise d'obs-virtual-bg, sans OBS
Non commite. Pas encore essayee avec la vraie webcam.
- **Moteur** : `camera/moteur.py` dans lyra-control-api, lance par l'API avec le Python
  qui porte torch et OpenCV (`CAMERA_PYTHON`, par defaut l'environnement d'obs-virtual-bg).
  Webcam (`CAMERA_SOURCE`) -> detourage sur la carte graphique -> camera virtuelle
  v4l2loopback (`CAMERA_SORTIE`, `/dev/video10`, vue par les applications sous le nom
  « OBS Virtual Camera » tant que le module n'est pas recharge avec un autre libelle).
  Il relit `$NEUTRONCORE_STATE/camera.json` deux fois par seconde, publie apercu et etat
  dans `$XDG_RUNTIME_DIR/neutroncore-camera/`, s'arrete sur SIGTERM (jamais de pkill :
  l'API verifie que le pid est bien le moteur). Essai sans webcam : `--source mire
  --sortie aucune --images 90`.
- **Modeles** : `rvm` (Robust Video Matting, fait pour la visio, charge par torch.hub au
  premier lancement, licence GPL-3 : charge a l'execution, pas livre dans le depot) ;
  `deeplab` en repli ; `auto` essaie le premier. Sans fond de remplacement ou en veille,
  aucun modele ne tourne.
- **Reglages** (`lib/camera.py`, pur, teste, lu par l'API ET le moteur) : fond `aucun`,
  `flou` (intensite), `prefait` (degrades dessines par le moteur et par l'ecran) ou
  `fichier` (image ou video importee dans `$NEUTRONCORE_STATE/camera_fonds/`) ; detourage
  `durete`, `marge`, `stabilite`, traduits en grandeurs par `parametres()` ; `veille`.
  Le flou ignore la personne (sinon ses couleurs bavent en halo).
- **API** `routers/camera.py` : GET /camera, POST /camera/demarrer|arreter, PUT
  /camera/reglages (fusion), GET /camera/apercu (JPEG, 204 sans image), POST /camera/fonds
  (formulaire), DELETE /camera/fonds/{nom} (jeton `camera_fond_supprimer`).
- **Ecran** `screens/Camera.tsx` (groupe maison), logique `lib/camera.ts` testee.
  Automatisations : `camera.power`, `camera.standby`, `camera.background`.
- Reste de l'ancien : routes `/media/obs/start|stop` de l'API (lancent l'ancien pipeline,
  avec `pkill`) et le dossier `obs-virtual-bg` (mot de passe OBS en clair dans
  `scripts/obs_control.py`) : a retirer une fois la nouvelle camera validee.
- Camera, apres le premier essai reel (2026-10-13) : l'image saccadait parce que la
  webcam (Elgato Facecam) ne donne que 20 images/s en mode 30, et 60 en mode 60 (mesure
  dans tous les formats). Capture en mode 60 (`CAMERA_FPS_CAPTURE`), sortie a 30 : le
  moteur attend une image NEUVE au lieu de retraiter la derniere (l'ancien compteur
  affichait 29,9 en repetant des images). `etat.json` donne `fps_webcam` et `ms_tour`.
  Apercu : demandes enchainees (une quinzaine d'images/s en local) au lieu d'une toutes
  les 250 ms. Boutons : anneau d'attente (`.tourne`) sur allumer/eteindre jusqu'a l'etat
  reel, sur le fond et la veille le temps que le moteur relise ses reglages.
- Camera, deuxieme passe du meme jour : pyfakewebcam convertissait chaque image ligne par
  ligne en Python (boucle sur 720 lignes) ; `SortieVirtuelle` fait la conversion YUYV sur
  la carte graphique et ecrit d'un bloc (cout d'un tour : 13 ms -> 8 ms, 60 images/s
  tenables avec detourage, ecart maximal entre deux images publie dans `ecart_max_ms`).
  Reglages `virtuelle` (publier ou non comme camera de l'ordinateur, a chaud) et
  `cadence` (30 ou 60). Apercu : GET /camera/flux (MJPEG, 30 images/s), lisible par une
  balise image grace a un jeton court `camera_flux` passe dans l'adresse (le filtre
  d'adresses s'applique aussi). Le nom « OBS Virtual Camera » vient de
  `/etc/modprobe.d` : le changer demande les droits administrateur.
- Camera, troisieme passe : la camera virtuelle etait BLOQUEE pour les applications
  (« Device or resource busy ») : pyfakewebcam laisse son descripteur ouvert quand son
  reglage de format echoue, et le moteur reessayait a chaque image ; dix descripteurs
  ouverts atteignent `max_openers` de v4l2loopback. `SortieVirtuelle` ouvre et regle le
  peripherique elle-meme, referme TOUJOURS en cas d'echec, ne reessaie que toutes les 2 s,
  et annonce la cadence (VIDIOC_S_PARM). Verifie avec ffmpeg : 60 images distinctes/s.
  Diagnostic : compter les descripteurs du moteur sur le peripherique dans /proc/<pid>/fd.
- L'apercu n'est fabrique que si un ecran le regarde : le flux tient a jour le fichier
  `spectateur` du dossier d'execution, le moteur le consulte deux fois par seconde.
