# 🎨 Portfolio — Laurie Fuoco

Site portfolio freelance — Community Management · Vidéo · Design Graphique

---

## 🚀 Mise en ligne sur GitHub Pages (gratuit)

### 1. Créer le dépôt GitHub
1. Va sur [github.com](https://github.com) → **New repository**
2. Nomme-le exactement : `lauriefuoco.github.io`
3. Coche **"Add a README file"**
4. Clique **Create repository**

### 2. Uploader les fichiers
1. Dans ton dépôt, clique **"Add file" → "Upload files"**
2. Glisse-dépose le fichier `index.html`
3. Glisse-dépose le dossier `img/` (une fois que tu as tes photos)
4. Clique **"Commit changes"**

### 3. Activer GitHub Pages
1. Va dans **Settings** (onglet en haut)
2. Clique sur **Pages** dans le menu gauche
3. Sous "Source", sélectionne **"Deploy from a branch"**
4. Choisis **main** / **root**
5. Clique **Save**

✅ Ton site sera en ligne à : `https://lauriefuoco.github.io`  
_(peut prendre 2-5 minutes la première fois)_

---

## ✏️ Comment modifier le site

### Sur GitHub directement (le plus simple)
1. Ouvre `index.html` dans ton dépôt
2. Clique sur l'**icône crayon** ✏️ en haut à droite
3. Fais tes modifications
4. Clique **"Commit changes"** en bas
5. Le site se met à jour automatiquement en 1-2 minutes

### Les zones à modifier sont indiquées par des commentaires comme :
```
<!-- ← Modifie ton email ici -->
<!-- ← Ton nom -->
<!-- ← Modifie le prix -->
```

---

## 🖼️ Ajouter tes vraies photos

### Structure des fichiers
```
ton-depot/
├── index.html
└── img/
    ├── laurie.jpg          ← ta photo de profil
    ├── silence-club.jpg    ← projet 1
    ├── monoprix.jpg        ← projet 2
    ├── coaching-byo.jpg    ← projet 3
    ├── coach-du-sud.jpg    ← projet 4
    ├── concours-goat.jpg   ← projet 5
    └── moustaches.jpg      ← projet 6
```

### Dans index.html, remplace les placeholders par de vraies images

**Avant (placeholder) :**
```html
<span class="projet-placeholder">SCS</span>
```

**Après (vraie image) :**
```html
<img src="img/silence-club.jpg" alt="Silence Club Studio"/>
```

**Pour ta photo de profil**, trouve cette ligne et décommente-la :
```html
<!-- <img class="photo-profil" src="img/laurie.jpg" alt="Laurie Fuoco"/> -->
```
→ Retire les `<!--` et `-->` autour de la ligne.

### Formats recommandés
- Photos projets : **1200×900px** minimum, format `.jpg` ou `.webp`
- Photo profil : **800×1000px** minimum, format `.jpg`
- Poids max conseillé : **300 Ko** par image (utilise [squoosh.app](https://squoosh.app) pour compresser)

---

## ➕ Ajouter un nouveau projet

Trouve la section `<!-- ← AJOUTER UN PROJET -->` dans `index.html` et copie ce bloc :

```html
<div class="projet-carte apparaitre" data-cat="CATÉGORIE">
  <div class="projet-img">
    <img src="img/MON-IMAGE.jpg" alt="NOM DU PROJET"/>
    <div class="projet-overlay"><span class="projet-overlay-texte">Voir le projet</span></div>
  </div>
  <div class="projet-info">
    <p class="projet-categorie">CATÉGORIE AFFICHÉE</p>
    <h3 class="projet-titre">NOM DU PROJET</h3>
    <p class="projet-client">ANNÉE · Description courte</p>
  </div>
</div>
```

**Catégories disponibles pour `data-cat` :**  
`rs` · `video` · `photo` · `design`  
_(un projet peut avoir plusieurs catégories : `data-cat="video photo"`)_

---

## ➕ Ajouter une expérience

Trouve la section `<!-- ← AJOUTER UNE EXPÉRIENCE -->` et copie :

```html
<div class="exp-item apparaitre">
  <div class="exp-annee">2026</div>
  <div class="exp-contenu">
    <h3 class="exp-client">NOM DU CLIENT</h3>
    <p class="exp-role">TON RÔLE</p>
    <ul class="exp-taches">
      <li>Tâche 1</li>
      <li>Tâche 2</li>
    </ul>
  </div>
</div>
```

---

## 🎨 Changer les couleurs

En haut du fichier `index.html`, dans la section `:root { }` :

```css
:root {
  --bleu:        #0500ff;   /* couleur principale — change ici */
  --bleu-sombre: #2520cc;   /* bleu au survol */
  --sombre:      #3c3333;   /* fond sombre */
  --fond:        #fefbff;   /* fond blanc */
  --creme:       #f0ecf7;   /* fond sections */
}
```

---

## 🌐 Ajouter un vrai nom de domaine (optionnel)

1. Achète ton domaine sur [OVH](https://www.ovh.com/fr/domaines/) (~7-12€/an)
2. Dans GitHub → Settings → Pages → **Custom domain** → entre ton domaine
3. Chez OVH, crée 4 enregistrements DNS de type **A** pointant vers :
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
4. Attends 24-48h → ton site sera accessible sur `lauriefuoco.fr`

---

## 📞 Contact

Pour toute question sur le code : lauriefuoco@gmail.com
