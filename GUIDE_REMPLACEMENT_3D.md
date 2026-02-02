# 🎯 GUIDE : Remplacer le Modèle 3D de la Bouteille

## ✅ Ce qui a été fait

J'ai **déjà modifié** ton site pour utiliser ton fichier `bouteille_FINAL.glb` ! Voici ce que j'ai changé :

### 📝 Fichiers modifiés :

1. **index.html** - Ajout du chargeur GLTFLoader
2. **script.js** - Remplacement du code de création de bouteille
3. **bouteille.glb** - Ton nouveau modèle 3D ajouté

---

## 📦 ÉTAPE 1 : Télécharger les fichiers

1. Télécharge **TOUS les fichiers** que je t'ai mis dans le dossier outputs
2. Ils contiennent déjà toutes les modifications

---

## 🚀 ÉTAPE 2 : Tester en local

### Option A - Avec Python (RECOMMANDÉ) :

1. Ouvre un terminal/invite de commandes
2. Va dans le dossier de ton site :
   ```
   cd chemin/vers/ton/dossier
   ```
3. Lance un serveur local :
   ```
   python -m http.server 8000
   ```
4. Ouvre ton navigateur et va sur : `http://localhost:8000`

### Option B - Avec VS Code Live Server :

1. Ouvre le dossier dans VS Code
2. Clique droit sur `index.html`
3. Sélectionne "Open with Live Server"

---

## 📤 ÉTAPE 3 : Publier sur GitHub Pages

1. Va sur GitHub.com
2. Ouvre ton repository
3. Va dans **Settings** (Paramètres)
4. Dans le menu de gauche, clique sur **Pages**
5. Dans "Source", sélectionne **main** ou **master**
6. Clique sur **Save**
7. Attends 2-3 minutes
8. Ton site sera disponible à : `https://ton-username.github.io/nom-du-repo`

---

## ⚙️ ÉTAPE 4 : Ajuster la taille du modèle (si nécessaire)

Si ton modèle 3D est trop grand ou trop petit, tu peux ajuster sa taille :

1. Ouvre le fichier **script.js**
2. Trouve cette ligne (vers la ligne 195) :
   ```javascript
   bottle.scale.set(2, 2, 2);
   ```
3. Change les valeurs :
   - `(1, 1, 1)` = taille normale
   - `(2, 2, 2)` = 2x plus grand
   - `(0.5, 0.5, 0.5)` = 2x plus petit
   - Tu peux aussi ajuster chaque axe séparément : `(2, 1, 2)` par exemple

---

## 🔧 DÉPANNAGE

### ❌ Le modèle ne s'affiche pas

**Vérifications :**

1. ✅ Le fichier `bouteille.glb` est bien dans le même dossier que `index.html` ?
2. ✅ Tu as bien lancé un serveur local (pas juste ouvert le fichier HTML) ?
3. ✅ Ouvre la console du navigateur (F12) et regarde s'il y a des erreurs

### ❌ Le modèle est tout noir

- Ton modèle n'a peut-être pas de matériaux/textures intégrés
- Solution : Ajoute ce code dans script.js après `bottle.scale.set(2, 2, 2);` :

```javascript
// Ajouter un matériau de base si nécessaire
bottle.traverse(function (child) {
    if (child.isMesh && !child.material) {
        child.material = new THREE.MeshPhongMaterial({
            color: 0x8B4513
        });
    }
});
```

### ❌ Le modèle est mal orienté

Ajoute cette ligne après `bottle.scale.set(2, 2, 2);` :

```javascript
bottle.rotation.y = Math.PI; // Rotation de 180°
// ou
bottle.rotation.x = Math.PI / 2; // Rotation de 90° sur l'axe X
```

---

## 📖 Ce qui a changé dans le code

### Avant (ancien code) :
Le site créait une bouteille avec des formes géométriques simples (cylindres).

### Maintenant (nouveau code) :
Le site charge ton vrai modèle 3D depuis le fichier `bouteille.glb` !

### Le nouveau code dans script.js :
```javascript
// CHARGER LE MODÈLE GLB
const loader = new THREE.GLTFLoader();
loader.load(
    'bouteille.glb', // Ton fichier
    function (gltf) {
        const bottle = gltf.scene;
        bottle.scale.set(2, 2, 2); // Taille
        
        // Activer les ombres
        bottle.traverse(function (child) {
            if (child.isMesh) {
                child.castShadow = true;
                child.receiveShadow = true;
            }
        });
        
        bottleGroup.add(bottle);
    }
);
```

---

## 🎨 PERSONNALISATION AVANCÉE

### Changer la position du modèle :
```javascript
bottle.position.y = 1; // Monte la bouteille
bottle.position.x = -0.5; // Déplace à gauche
```

### Changer la couleur (si pas de texture) :
```javascript
bottle.traverse(function (child) {
    if (child.isMesh) {
        child.material.color.set(0xff0000); // Rouge
    }
});
```

---

## ✨ RÉSUMÉ RAPIDE

1. ✅ Télécharge tous les fichiers
2. ✅ Lance un serveur local pour tester
3. ✅ Publie sur GitHub Pages
4. ✅ Ajuste la taille si besoin dans `script.js`

**Tout est prêt ! Il ne te reste qu'à tester !** 🚀

---

💡 **ASTUCE** : Garde toujours une sauvegarde de ton site avant de faire des modifications !
