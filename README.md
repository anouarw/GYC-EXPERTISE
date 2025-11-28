# GYC-EXPERTISE - Site Web

## 📋 Description

Site web professionnel pour **GYC-EXPERTISE**, bureau d'études et conseil en ingénierie BTP basé à Casablanca, Maroc. Créé en 2015, le cabinet accompagne les maîtres d'ouvrage, promoteurs et entreprises dans leurs projets de construction.

---

## 📁 Fichiers du projet

```
gyc-expertise/
├── gyc-expertise-v2.html    # Fichier principal du site
├── Logo_or.webp             # Logo version or (mode sombre)
├── Logo_couleur.webp        # Logo version couleur (mode clair)
├── Logo_blanc.webp          # Logo version blanc
├── Logo_noir.webp           # Logo version noir
├── fondateur.webp           # Photo de M. El Mostafa El Mouzani
└── README.md                # Ce fichier
```

**⚠️ Important** : Tous les fichiers doivent être dans le même dossier pour que le site fonctionne correctement.

---

## ✨ Fonctionnalités

### 🌓 Mode Sombre / Clair
- Toggle accessible dans la navigation
- Le choix est sauvegardé dans le navigateur (localStorage)
- Les logos changent automatiquement selon le thème

### 🌍 Bilingue FR / EN
- Boutons FR/EN dans la navigation
- Tout le contenu est traduit
- Changement instantané sans rechargement

### 📱 Responsive Design
- Desktop, tablette et mobile
- Menu hamburger sur mobile
- Images et grilles adaptatives

### 🎨 Design Premium
- Palette bleu marine / or
- Typographies élégantes (Cormorant Garamond + Montserrat)
- Animations au scroll
- Effets hover sophistiqués

---

## 📄 Sections du site

1. **Hero** - Accroche principale avec CTA
2. **À Propos** - Présentation du fondateur M. El Mouzani
3. **Services** - 3 domaines d'expertise :
   - Études d'Ingénierie
   - Métrés & Budgétisation
   - Conseil & Stratégie
4. **Expertise** - Chiffres clés (10+ ans, 150+ projets, etc.)
5. **Références** - Partenaires et témoignage client
6. **Contact** - Formulaire + coordonnées complètes
7. **Footer** - Navigation et réseaux sociaux

---

## 📍 Coordonnées intégrées

```
GYC-EXPERTISE
106, Boulevard Moulay Rachid (Ex. Bd Franklin Roosevelt)
Espace Porte d'Anfa, Rdc n°8
Casablanca, Maroc

Email : contact@gyc-expertise.com
Site  : www.gyc-expertise.com
```

---

## 🚀 Déploiement

### Option 1 : Hébergement simple
1. Uploader tous les fichiers sur votre serveur web
2. Renommer `gyc-expertise-v2.html` en `index.html`
3. Vérifier que les images sont dans le même dossier

### Option 2 : Remplacer le site actuel
1. Sauvegarder le site actuel (backup)
2. Remplacer les fichiers sur le serveur
3. Tester toutes les fonctionnalités

### Option 3 : GitHub Pages (gratuit)
1. Créer un repository GitHub
2. Uploader tous les fichiers
3. Activer GitHub Pages dans les settings
4. Renommer le HTML en `index.html`

---

## 🔧 Personnalisation

### Modifier les couleurs
Les couleurs sont définies dans les variables CSS au début du fichier :

```css
:root {
    --gold: #c9a227;           /* Couleur principale (or) */
    --bg-deepest: #0a0e14;     /* Fond le plus sombre */
    --text-primary: #f4f6f8;   /* Texte principal */
    /* ... */
}
```

### Modifier le contenu
Chercher les balises avec `data-lang="fr"` ou `data-lang="en"` pour modifier le texte dans les deux langues.

### Modifier les images
Remplacer les fichiers `.webp` par vos propres images en gardant les mêmes noms.

### Ajouter le vrai numéro de téléphone
Chercher `+212 5 22 00 00 00` dans le fichier et remplacer par le vrai numéro.

---

## 📧 Formulaire de contact

Le formulaire affiche actuellement une alerte de confirmation. Pour le rendre fonctionnel :

### Option 1 : Formspree (gratuit, sans code)
Remplacer la balise `<form>` par :
```html
<form action="https://formspree.io/f/VOTRE_ID" method="POST">
```

### Option 2 : EmailJS (gratuit, JavaScript)
Ajouter le script EmailJS et configurer l'envoi.

### Option 3 : Backend PHP
Créer un fichier `contact.php` et modifier l'action du formulaire.

---

## 🌐 SEO

Pour améliorer le référencement, ajouter dans le `<head>` :

```html
<!-- Open Graph (Facebook, LinkedIn) -->
<meta property="og:title" content="GYC-EXPERTISE | Bureau d'Études BTP">
<meta property="og:description" content="Études d'ingénierie, métrés et conseil stratégique à Casablanca">
<meta property="og:image" content="Logo_couleur.webp">
<meta property="og:url" content="https://www.gyc-expertise.com">

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image">
```

---

## 📊 Analytics

Pour suivre les visites, ajouter avant `</head>` :

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

---

## 🛠 Technologies utilisées

- **HTML5** - Structure sémantique
- **CSS3** - Variables CSS, Flexbox, Grid, animations
- **JavaScript** - Vanilla JS (aucune dépendance)
- **Google Fonts** - Cormorant Garamond, Montserrat

---

## 📝 Changelog

### Version 2.0 (Novembre 2025)
- Nouveau design mode sombre/clair
- Intégration du vrai logo GYC-EXPERTISE
- Photo du fondateur M. El Mouzani
- Adresse physique complète
- Positionnement BTP/Ingénierie (vs maritime)
- Bilingue FR/EN
- Section chiffres clés
- Responsive complet

### Version 1.0
- Version initiale (positionnement maritime)

---

## 👤 Crédits

- **Design & Développement** : Claude AI
- **Client** : GYC-EXPERTISE
- **Fondateur** : El Mostafa El Mouzani

---

## 📞 Support

Pour toute question ou modification :
- Email : contact@gyc-expertise.com
- Site : www.gyc-expertise.com
