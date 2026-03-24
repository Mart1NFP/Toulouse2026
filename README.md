# Toulouse Municipales 2026 — Analyse électorale

Application web interactive d'analyse des élections municipales de Toulouse 2026,
bureau de vote par bureau de vote (284 BVs), sans dépendance serveur.

## Fichiers

- **toulouse-analyse-defaite-t2.html** — Application complète : carte choroplèthe
  multi-panneaux, 9 visualisations statistiques (scatter plots, histogrammes),
  tableau de données trié, et article d'analyse scientifique T1+T2.

- **toulouse-carte-mobile.html** — Version allégée mobile-first : carte multi-vue
  + tableau uniquement. Pinch-to-zoom, glisser, tooltip au tap.

## Fonctionnalités

- Carte canvas pure (sans Leaflet) avec projection équirectangulaire corrigée
- Multi-panneaux comparatifs (jusqu'à 4 vues simultanées, grille 2×2)
- 13 variables cartographiables : résultats T1/T2, deltas, participation
- Détection de survol par canvas offscreen (color-picking O(1))
- Rendu Retina (device pixel ratio)
- Test des 4 hypothèses de défaite : H3 confirmée r = −0.609 (fuite PS),
  H4 confirmée r = +0.411 (vote blanc), H1/H2 infirmées

## Données

T1 : 15 mars 2026 · T2 : 22 mars 2026 · Source : résultats officiels
