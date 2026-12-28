# MélinaFun — Le menu des jeux

Le site est **100 % statique** : il ne modifie jamais aucun fichier, n'utilise aucun serveur et aucun script. La page d'accueil lit simplement le fichier **`jeux.json`** et affiche une carte par jeu (image, nom, description). Un clic sur une carte lance le jeu en plein écran, avec un bouton **Menu** pour revenir.

Pour ajouter un jeu : tu déposes son dossier dans **`jeux/`**, tu ajoutes une entrée dans **`jeux.json`**, tu pousses sur GitHub. C'est tout.

---

## Structure

```
melinafun/
├── index.html              la page d'accueil (tout est dedans : HTML + CSS + JS)
├── jeux.json               la liste des jeux (le seul fichier à modifier)
├── jeux/                   un dossier par jeu
│   └── meli-memory/
│       ├── index.html      la page du jeu (celle qui se lance)
│       ├── logo.svg
│       └── presentation.svg
└── README.md
```

---

## `jeux.json`

```json
{
  "jeux": [
    {
      "nom": "Méli Memory",
      "image": "jeux/meli-memory/presentation.svg",
      "lien": "jeux/meli-memory/index.html",
      "description": "Retrouve toutes les paires de cartes cachées et bats ton record de coups !"
    }
  ]
}
```

| Champ | Rôle |
| --- | --- |
| `nom` | Nom du jeu affiché sur la carte |
| `image` | Chemin vers l'image du jeu (png, jpg, svg, webp…) ou adresse `https://…` |
| `lien` | Chemin vers le fichier HTML à lancer (ou adresse `https://…` pour un jeu en ligne) |
| `description` | Courte description affichée sous le nom |

**Les chemins sont relatifs à `index.html`.** Si tu écris simplement `meli-memory/index.html`, le dossier `jeux/` est ajouté automatiquement (`jeux/meli-memory/index.html`). Les chemins complets `jeux/…` fonctionnent aussi, ainsi que les adresses `https://…` pour l'image comme pour le lien (un lien externe s'ouvre dans un nouvel onglet).

**Champs facultatifs :**

| Champ | Rôle | Par défaut |
| --- | --- | --- |
| `couleur` | Couleur d'accent (badge, bouton, lueur), ex. `"#ff5fa2"` | attribuée automatiquement |
| `categorie` | Catégorie (filtres en haut de la liste) | `Jeux` |
| `logo` | Logo affiché par-dessus l'image (facultatif) | — |
| `age`, `joueurs`, `auteur` | Affichés dans la fenêtre de présentation (bouton **i**) | — |
| `ordre` | Plus petit = affiché en premier | `100` |
| `masquer` | `true` pour cacher le jeu sans supprimer son entrée | `false` |
| `tags` | Mots-clés pour la recherche | — |

Une liste directe `[ { … }, { … } ]` (sans `"jeux":`) est aussi acceptée. En cas d'oubli, la page affiche un message clair : fichier introuvable, erreur de syntaxe JSON (virgule en trop, guillemet manquant…), ou format inattendu.

---

## Ajouter un jeu

1. Crée un dossier dans `jeux/`, par exemple `jeux/mon-super-jeu/`, et mets-y tout ce qu'il faut pour le lancer : sa page `index.html` et son image (et tous les fichiers dont le jeu a besoin).
2. Ajoute son entrée dans `jeux.json` :

```json
{
  "nom": "Mon super jeu",
  "image": "jeux/mon-super-jeu/image.png",
  "lien": "jeux/mon-super-jeu/index.html",
  "description": "Une courte phrase pour donner envie de jouer."
}
```

3. Pousse sur GitHub (ou modifie `jeux.json` directement sur le site GitHub : ouvrir le fichier → icône crayon → **Commit changes**).
4. Recharge la page : le jeu apparaît.

**Retirer un jeu** : supprime son entrée dans `jeux.json` (et son dossier dans `jeux/` si tu veux faire de la place).
**Le mettre en pause** : ajoute `"masquer": true` dans son entrée.

### Bon à savoir

- Le site **ne modifie jamais** `jeux.json` ni aucun autre fichier : tout ce qui s'affiche vient de ce que tu écris dans le JSON et du contenu de `jeux/`.
- **Casse des noms de fichiers** : GitHub Pages distingue `Image.PNG` et `image.png` — écris les noms exacts dans `jeux.json`.
- **Noms commençant par `_`** : sans fichier `.nojekyll`, GitHub Pages ignore les fichiers et dossiers qui commencent par `_`. Évite simplement ce préfixe (ou recrée un fichier vide `.nojekyll` à la racine si tu en as besoin).
- **Image absente** : une pastille avec l'initiale du nom s'affiche à la place. **Image introuvable** : un dégradé aux couleurs du jeu.
- **Lien absent** : l'entrée est ignorée.
- Le jeu s'affiche dans une iframe plein écran : n'importe quelle page HTML autonome fonctionne (canvas, WebGL, sons, clavier…), avec ses chemins relatifs habituels.
- Après un push, GitHub Pages met en général une à deux minutes à publier ; si tu vois encore l'ancienne version, recharge la page.

---

## Mettre en ligne sur GitHub Pages

1. Crée un dépôt **public** sur GitHub (par exemple `melinafun`).
2. Dépose à la racine : `index.html`, `jeux.json` et le dossier `jeux/`.
3. Dans le dépôt : **Settings → Pages → Build and deployment** → Source : **Deploy from a branch** → Branch : `main` → dossier `/ (root)` → **Save**.
4. Le site est en ligne sur `https://pseudo.github.io/nom-du-depot/` (fonctionne aussi à la racine d'un dépôt `pseudo.github.io`).

---

## Tester sur ton ordinateur

La page a besoin de lire `jeux.json` par le réseau : ouvrir `index.html` en double-clic ne suffit pas (le navigateur bloque cette lecture en `file://`). Deux solutions :

- regarder directement le site en ligne sur GitHub Pages ;
- ou lancer un petit serveur local dans le dossier `melinafun`, par exemple avec Python : `python -m http.server 3000` puis ouvrir `http://localhost:3000/`.

---

## Fonctionnalités de la page d'accueil

- Une carte par jeu : image, nom, description, catégorie, âge, bouton « Jouer ».
- Recherche instantanée (insensible aux accents) et filtres par catégorie (masqués s'il n'y a qu'une seule catégorie).
- Bouton **i** sur chaque carte : fenêtre de présentation avec grande image, description et détails.
- Clic sur une carte : lancement du jeu dans un lecteur plein écran (bouton **Menu**, plein écran, ouverture dans un nouvel onglet). L'adresse se met à jour (`#jeu/…`) pour que le bouton Précédent du navigateur referme le jeu.
- Ctrl + clic (ou clic molette) : ouvre le jeu dans un nouvel onglet.
- Raccourci `/` : place le curseur dans la recherche. `Échap` : ferme la présentation ou le jeu.
- Messages clairs si `jeux.json` est absent, mal formé ou vide (avec un exemple à recopier).
