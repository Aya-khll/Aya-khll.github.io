# CV en ligne - Aya Khellas

CV en ligne moderne et animé développé avec HTML, CSS et JavaScript.

## 🚀 Déploiement sur GitHub Pages

### Étape 1 : Créer un repository GitHub

1. Allez sur [GitHub](https://github.com) et connectez-vous
2. Cliquez sur le bouton **"New"** (ou le **"+"** en haut à droite puis **"New repository"**)
3. Nommez votre repository : `votre-username.github.io` (par exemple : `aya-khll.github.io`)
   - **Important** : Ce nom spécial permet d'avoir votre site directement à l'adresse `https://votre-username.github.io`
4. Cochez **"Public"**
5. Cliquez sur **"Create repository"**

### Étape 2 : Uploader vos fichiers

Vous avez deux options :

#### Option A : Via l'interface web GitHub (plus simple)

1. Dans votre nouveau repository, cliquez sur **"Add file"** puis **"Upload files"**
2. Glissez-déposez ces 3 fichiers :
   - `index.html`
   - `style.css`
   - `script.js`
3. Ajoutez un message de commit (par exemple : "Initial commit - CV en ligne")
4. Cliquez sur **"Commit changes"**

#### Option B : Via Git (ligne de commande)

```bash
# Dans le dossier contenant vos fichiers
git init
git add index.html style.css script.js README.md
git commit -m "Initial commit - CV en ligne"
git branch -M main
git remote add origin https://github.com/votre-username/votre-username.github.io.git
git push -u origin main
```

### Étape 3 : Activer GitHub Pages

1. Dans votre repository, allez dans **Settings** (Paramètres)
2. Dans le menu de gauche, cliquez sur **Pages**
3. Sous **"Source"**, sélectionnez **"main"** (ou **"master"**) comme branche
4. Laissez **"/ (root)"** comme dossier
5. Cliquez sur **"Save"**

### Étape 4 : Accéder à votre site

Votre site sera disponible à l'adresse : `https://votre-username.github.io`

⏱️ **Note** : Le déploiement peut prendre 1-2 minutes. Rafraîchissez la page si nécessaire.

## 📁 Structure du projet

```
├── index.html    # Structure HTML du CV
├── style.css     # Styles et animations
├── script.js     # Interactions et animations JavaScript
└── README.md     # Ce fichier
```

## 🎨 Fonctionnalités

- ✨ Design moderne avec animations fluides
- 📱 Responsive (mobile, tablette, desktop)
- 🎯 Navigation smooth scroll
- 🌈 Dégradés et effets visuels
- ⚡ Animations au scroll
- 🎭 Effets de parallaxe
- 💫 Compteurs animés
- 🖱️ Effets hover interactifs

## 🛠️ Personnalisation

### Modifier les couleurs

Dans `style.css`, modifiez les variables CSS au début du fichier :

```css
:root {
    --color-primary: #1a1a2e;      /* Couleur principale */
    --color-accent: #e94560;        /* Couleur d'accent */
    --color-bg: #fafafa;            /* Couleur de fond */
    /* ... */
}
```

### Modifier le contenu

Éditez directement le fichier `index.html` pour mettre à jour :
- Vos informations personnelles
- Vos expériences
- Vos formations
- Vos compétences

### Modifier les animations

Dans `script.js`, vous pouvez ajuster :
- La vitesse des animations
- Les effets de parallaxe
- Les interactions au scroll

## 📧 Contact

Pour toute question : Khellasayaa@gmail.com

## 📝 Licence

Ce projet est libre d'utilisation pour votre CV personnel.

---

Créé avec ❤️ par Aya Khellas
