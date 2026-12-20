# Portfolio — file d'attente (crédits OpenArt à recharger)

*20/12/2026 — balance 17 cr. Ces 8 concepts sont prêts à générer dès recharge.*

## Vidéos (fal-h3-max-turbo, 5s, 9:16, 1080P — 200 cr chacune, ~180 avec remise MCP)

1. **video-sport** — Bouteille sport qui traverse un splash avec traînées d'énergie néon-orange. Texte : « L'énergie qui se voit. »
2. **video-parfum** — Flacon de parfum qui tourne sous rayons dorés + volutes de fumée. Texte : « L'inoubliable. »
3. **video-montre** — Macro d'une montre automatique de luxe, reflets sur pierre sombre. Texte : « Chaque seconde compte. »
4. **video-fashion** — Silhouette streetwear dans une lumière éditoriale dramatique. Texte : « Votre style. En mouvement. »

## Images (gpt-image-2-5-sunburst, 4:5, ~10 cr chacune)

5. **img-watch** — Montre automatique macro, or et acier, lumière latérale drame.
6. **img-headphones** — Casque premium flottant, halo néon orange.
7. **img-dessert** — Dessert chocolat coulant, ardoise sombre, vapeur.
8. **img-cocktail** — Cocktail cristal avec splash glacé figé en l'air.
9. **img-fashion** — Tenue streetwear premium, fond éditorial sombre.
10. **img-pizza** — Pizza au feu de bois, fromage filant, croûte charbonnée.

## Budget estimé pour finir

- 4 vidéos × 180 = 720 cr · 6 images × 9 = 54 cr → **~774 cr**

## Rappels techniques (vérifiés aujourd'hui)

- Prix vidéo RÉEL : 480P ~75 cr · **1080P = 200 cr** (toujours vérifier avec `openart_model_cost` AVANT un batch).
- Une « réponse vide » d'un appel generate = PAS soumis, PAS débité — vérifier par `creation_find` avant de resoumettre.
- `creation_find` retourne les URLs directes (utiliser ça plutôt que `creation_get`, instable).
- Anti rate-limit : espacer les appels de ~8 s ; les soumissions en rafale >6 finissent en réponses vides.
- Le conteneur a une limite de 512 threads — tuer les processus chrome orphelins si saturation (« can't start new thread »).
