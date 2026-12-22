### MyTube TV (v2026.12.22-08h15)
- **Correction du son en arrière-plan à la sortie de l'application** :
  - Mise en pause immédiate de la lecture (`ExoPlayer`) dès que vous quittez MyTube TV (`onPause`, `onStop`, `onUserLeaveHint` — bouton Home, changement d'application ou mise en veille de la télé)
  - Activation de l'`AudioFocus` Android (`USAGE_MEDIA` / `CONTENT_TYPE_MOVIE`) et de l'arrêt automatique en cas de changement de sortie audio (`handleAudioBecomingNoisy`) pour couper le son dès qu'une autre application TV prend la main
- **Toujours inclus** :
  - Navigation fluide au D-pad Android TV et pré-résolution silencieuse des vidéos
  - Lecteur vidéo plein écran compact façon YouTube TV (barre de lecture en bas, disparition automatique en 3 s)
  - Icône adaptative sans cercle blanc, flux YouTube officiels récents (Tubes du moment, Tendances, Actualités, Directs, Podcasts) et **0 tracker**
