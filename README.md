# Quiz Management – révisions TD

Site statique (un seul fichier `index.html`, aucune dépendance).

## Mise en ligne sur GitHub Pages
1. Crée un dépôt (ex. `quiz-management`) et dépose `index.html` à la racine.
2. Settings → Pages → Source : `Deploy from a branch`, branche `main`, dossier `/ (root)`.
3. Le site est disponible sur `https://julien-dubuc.github.io/quiz-management/`.

## Modifier les questions
Les questions sont dans le `<script>` de `index.html` :
- `U("question","bonne réponse",["faux1","faux2","faux3"],"explication")` : réponse unique
- `M("question",["bonne1","bonne2"],["faux1","faux2"],"explication")` : réponses multiples (4 choix au total)
- ajouter `,true` en dernier argument pour l’étiquette « Jeu de rôle ».
