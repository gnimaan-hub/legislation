# legislation

L'univers de la législation djiboutienne, en 3D : un univers interactif de tous les textes réglementaires
du Journal officiel de Djibouti (journalofficiel.dj).

- Chaque étoile est un texte (32 691), chaque galaxie un domaine du droit (19).
- Au cœur des galaxies, les textes anciens ; au bord, les récents. Les ponts entre galaxies sont
  les textes qui touchent plusieurs domaines.
- Les liens tracés : abrogations, modifications, textes d'application, citations, et les tensions
  relevées par l'audit (contradictions, modifications non reportées dans un code, textes anciens
  jamais abrogés).
- Couleurs par domaine, état, nature, époque, type ou note ; filtres, recherche, et l'animation
  « Voir l'univers naître » (1880 → 2026).

Les actes individuels (nominations, agréments…) ne figurent pas sur la carte, ni les textes dont
le titre nomme une personne. Les liens sont déduits automatiquement des titres et du corps des
textes (environ 80 % de justesse pour les abrogations, relue sur 30 cas) : c'est une carte d'aide,
pas une consolidation officielle.

## Fichiers

- `index.html` : la page. Bouton « Visite guidée » : une présentation animée de deux minutes, scène par scène.
- `vendor/` : three.js r128 et OrbitControls (licence MIT), servis avec la page ; le CDN ne sert que de secours.
- `donnees.json` : les textes, leur position, leurs liens (audit du 14-15 décembre 2026).

Site statique : à ouvrir via un serveur (`python -m http.server`), pas en `file://`,
car la page charge `donnees.json`. Sur Vercel, aucun réglage : framework « Other », pas de build.
