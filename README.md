# Prix et concours de mode pour Eva Percy

Site personnel qui liste les prix et concours de mode qui valent une candidature (argent à gagner ou vrai tremplin), en français et en anglais. Il est hébergé gratuitement par GitHub Pages et se met à jour seul chaque matin (robot GitHub Actions).

## Contenu

- `index.html` : le site.
- `curated.json` : la liste de référence, vérifiée à la main, avec un niveau pour chaque prix (`reference`, `solid`).
- `update.py` : le robot. Chaque jour, il relit la page officielle de chaque prix de référence (date repérée, page modifiée) et consulte les « Open calls » de Wallonie-Bruxelles Design Mode pour signaler d'autres concours de mode.
- `data.json` et `data.js` : les données produites par le robot (ne pas modifier à la main).
- `.github/workflows/update.yml` : le passage quotidien du robot (vers 6 h 15, heure de Bruxelles).

## Ajouter ou corriger un prix de référence

Ouvrir `curated.json` sur GitHub, cliquer sur le crayon, copier un bloc existant et l'adapter : titre, lien, source, date limite au format `AAAA-MM-JJ` (ou `null` si elle n'est pas annoncée), type (`prize`, `exhibition`, `residency`), niveau, notes en français et en anglais, date de vérification. `flags` peut contenir `age`, `local` ou `brand` (prix pensé pour des marques déjà lancées). Enregistrer avec « Commit changes ». Le changement apparaît au passage suivant du robot, ou tout de suite via l'onglet « Actions », « Mise à jour quotidienne des prix », « Run workflow ».

## Le suivi d'Eva

Statuts, notes et prix ajoutés sont enregistrés dans son navigateur, jamais sur GitHub. Pour les sauvegarder ou les passer sur un autre appareil : onglet « Mon suivi », « Exporter mon suivi », puis « Importer un suivi ».

## Si quelque chose ne va pas

- Une source marquée en rouge dans « À propos » : le site en question a changé ou était hors ligne ce jour-là. Les autres sources continuent de fonctionner.
- Le robot ne tourne plus : GitHub suspend les tâches planifiées d'un dépôt resté inactif 60 jours. En cas de suspension, un bandeau apparaît dans l'onglet « Actions » : cliquer sur « Enable workflow ».
