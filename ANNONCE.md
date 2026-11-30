# Popup d'annonce de 13080.fr

La page d'accueil lit `annonce.json` à chaque visite. Pour publier une annonce, modifier ce fichier sur GitHub et passer `actif` à `true`. Pour la retirer, repasser `actif` à `false`.

| Champ | Rôle |
|---|---|
| `actif` | `true` affiche la popup, `false` la masque |
| `id` | Identifiant de l'annonce. **Le changer à chaque nouvelle annonce** : un visiteur qui a fermé l'annonce `x` ne la revoit plus, mais verra l'annonce `y` |
| `type` | `info` (bandeau bleu) ou `important` (bandeau jaune) |
| `titre` | Titre (140 caractères max) |
| `message` | Un texte, ou une liste de paragraphes (6 max) |
| `bouton` | Facultatif : `texte` et `lien` (obligatoirement en `https://`). Supprimer le bloc ou laisser `lien` vide pour n'avoir que « Fermer » |
| `debut` / `fin` | Facultatif, format `AAAA-MM-JJ`. La date de fin est incluse. Vide = pas de limite |
| `une_seule_fois` | `true` : affichée une fois par visiteur. `false` : à chaque visite |

Sécurité : le contenu est affiché en texte brut. Une balise HTML ou un script écrit dans le fichier apparaît tel quel à l'écran, sans être exécuté. Seul un lien `https://` est accepté pour le bouton.

Matomo enregistre les événements « Annonce › Affichage » et « Annonce › Clic » avec l'`id`.
