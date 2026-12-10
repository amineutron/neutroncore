# Téléphone et application Android

Notes de conception sorties de `CLAUDE.md` le 2026-12-09, dans l'ordre chronologique.
Elles décrivent ce qui a été décidé à chaque date : vérifier dans le code avant de s'y fier.

## Adaptation téléphone (2026-08-18)
- **Mode télé** : `zoom: 1.35` ne s'applique plus qu'au-dessus de 980px. Sur un
  écran de 390px il ne laissait que 289px utiles : topbar et cartes débordaient,
  et le bouton de sortie pouvait devenir inatteignable alors que la navigation
  est masquée dans ce mode.
- **Tours sur téléphone** : carte ancrée en bas (ou en haut si la cible est dans
  la moitié basse, classe `at-top`) ; l'étape paramètres ouvre le tiroir et vise
  `.rail.open .nav a.on` (la rail est cachée sous 980px) ; la cible est amenée
  dans l'écran par `scrollIntoView` (`block: 'start'` pour les cibles hautes,
  sinon `'center'`) avec `scroll-margin-top` pour ne pas coller à la topbar.
- **Sonde services** : le check `lyra` cherchait le processus `lyra.pipeline`
  (architecture pré-démon) — fausse alerte rouge permanente sur l'accueil alors
  que le daemon tournait. Corrigé en `lyra.daemon` (repli sur l'ancien motif).

## Application Android (Capacitor, 2026-08-22)
- Coque native dans `android/`, config dans `capacitor.config.ts`.
  `appId: app.neutroncore.hub`, nom affiche « neutroncore ».
- **Elle ne embarque pas le frontend** : `server.url` pointe vers
  `http://<IP_TAILSCALE>:9876/app/` (tailnet). Un `npm run build` suffit donc a
  mettre a jour ce que le telephone affiche, sans reconstruire d'APK.
- Deux pieges rencontres, a connaitre si on refait la manip :
  - `colors.xml` n'est pas genere par Capacitor 8 alors que `styles.xml` y fait
    reference (`@color/colorPrimary`) -> a creer, sinon le build casse.
  - Android 9+ bloque le HTTP en clair : sans `network_security_config.xml`,
    ecran blanc. Le cleartext n'est autorise QUE pour l'hote du tailnet et le
    LAN, pas globalement (le tunnel Tailscale chiffre deja le trafic).
  - Ne PAS creer `drawable/splash.xml` : Capacitor fournit deja `splash.png`
    dans chaque densite, et les deux entrent en conflit (Duplicate resources).
    Remplacer les PNG.
- Reconstruire : `./build-apk.sh` (ajouter `--install` avec le telephone
  branche en USB et le debogage actif). Le script n'installe QUE sur un
  appareil USB : la TV Philips est appairee en ADB reseau et serait sinon une
  cible possible.

### Adaptation telephone (2026-08-22, teste sur Pixel 9 Pro / Android 17)
- **Cibles tactiles** : media query `(max-width:980px) and (pointer:coarse)`.
  Le viewport fait ~500px pour 2856px physiques : les tailles pensees pour la
  souris donnaient des boutons de moins de 4mm. Minimum 44px desormais.
- **Plein ecran** : barres systeme masquees en mode immersif (MainActivity,
  WindowInsetsControllerCompat + BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE),
  remasquees a chaque retour de focus. Marges de securite en CSS via
  `env(safe-area-inset-*)` (index.html a deja `viewport-fit=cover`).
- **Bouton retour** : ferme d'abord la surcouche ouverte (modale, tutoriel,
  tiroir, chat, mode tele), puis revient a l'accueil, et ne quitte qu'ensuite.
  Deux pieges enchaines :
  1. `enableOnBackInvokedCallback="false"` est IGNORE a partir d'API 36 : le
     retour predictif est impose et fermait l'activite sans passer par
     Capacitor (le listener `backButton` n'etait jamais appele).
  2. `getOnBackInvokedDispatcher()` en direct ne marche pas non plus :
     AppCompat y enregistre deja son rappel, qui gagne. Il faut passer par
     `getOnBackPressedDispatcher().addCallback(...)` (androidx.activity).
  Cote web, l'interface empile une entree d'historique par surcouche ouverte
  et ferme sur `popstate` — ce qui profite aussi au geste retour du navigateur.

## Regles d'affichage telephone : plein ecran et encoche (2026-11-07, valide sur Pixel 9 Pro)
Non commite. Regle de conception a appliquer a TOUT ecran qui passe en plein ecran sur telephone.
- **Probleme** : en plein ecran la barre du haut (filtres, boutons) se retrouvait sous l'encoche de la
  camera et sous la barre d'etat, donc inatteignable ou masquee.
- **Regle** : tout element colle au bord haut d'un calque plein ecran est decale par
  `env(safe-area-inset-top)` AVEC UN MINIMUM de 30 px sur ecran tactile (`pointer: coarse`) :
  `max(env(safe-area-inset-top), 30px)`. Le minimum sert de filet : en mode
  immersif (Capacitor) `env()` peut renvoyer 0 alors que l'encoche est bien la. Meme principe pour les bords
  bas, gauche et droite (`env(safe-area-inset-*)`), sans minimum.
- **Ou** : bloc plein ecran de `src/components/godeye/stage.css` (valeur ajustable a un seul endroit).
  Un nouvel ecran plein ecran reprend ce bloc, il n'invente pas son propre decalage.
- **Verification** : a 390 px de large en mode demo, puis sur le vrai telephone ; l'emulation du
  navigateur ne reproduit pas l'encoche.
