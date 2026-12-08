# Site web — mode d'emploi

## Les fichiers

| Fichier | Contenu |
|---|---|
| `index.qmd` | Page d'accueil (photo, présentation, méthodes) |
| `research.qmd` | Recherche : thèse, mémoire DST, projet de Licence |
| `cv.qmd` | CV |
| `_quarto.yml` | Réglages du site (titre, menu, liens) |
| `styles.scss` | Couleurs et mise en forme (bleu marine + doré, comme la bannière LinkedIn) |
| `images/profile.png` | Photo de profil |
| `docs/` | Le site généré, prêt à mettre en ligne (créé par `quarto render`) |

Pour modifier un texte : ouvrir le fichier `.qmd`, changer le texte, puis relancer `quarto render`.

## 1. Installer les outils (une seule fois)

Dans PowerShell :

```powershell
winget install --id Posit.Quarto -e
winget install --id GitHub.GitHubDesktop -e
```

Fermer puis rouvrir PowerShell après l'installation.

## 2. Voir le site sur ton ordinateur

```powershell
cd "$HOME\OneDrive\Desktop\Reach\site-web"
quarto preview
```

Le site s'ouvre dans le navigateur et se met à jour à chaque modification.

## 3. Générer le site

```powershell
quarto render
```

Le résultat est dans le dossier `docs/`.

## 4. Mettre en ligne sur GitHub Pages (gratuit)

1. Créer un compte sur github.com. Ton nom d'utilisateur fera partie de l'adresse : `https://NOMUTILISATEUR.github.io`.
2. Dans `_quarto.yml`, remplacer `USERNAME` par ton nom d'utilisateur GitHub, puis relancer `quarto render`.
3. Ouvrir **GitHub Desktop**, se connecter avec le compte GitHub.
4. **File → Add local repository…** → choisir le dossier `site-web` → accepter « create a repository ».
5. Cliquer **Publish repository**. Nom du dépôt : `NOMUTILISATEUR.github.io` (exactement ton nom d'utilisateur suivi de `.github.io`). **Décocher « Keep this code private »**.
6. Sur github.com, ouvrir le dépôt → **Settings → Pages** → *Source* : **Deploy from a branch** → *Branch* : `main`, dossier **`/docs`** → **Save**.
7. Après une ou deux minutes, le site est en ligne à `https://NOMUTILISATEUR.github.io`.

## 5. Mettre à jour le site plus tard

1. Modifier les fichiers `.qmd`.
2. `quarto render`
3. Dans GitHub Desktop : écrire un court résumé (ex. « Ajout d'un projet »), cliquer **Commit to main**, puis **Push origin**.

Le site en ligne se met à jour en une ou deux minutes.

## Optionnel : nom de domaine

Pour avoir `yassinemoussi.com` : acheter le domaine (environ 10–15 €/an), puis dans **Settings → Pages → Custom domain**, entrer le domaine et suivre les instructions DNS de GitHub.
