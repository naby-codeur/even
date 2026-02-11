# 🎉 EventPro - Site Web Événementiel Premium

Site web professionnel pour une startup événementielle sénégalaise. Design moderne, premium et immersif avec toutes les fonctionnalités avancées demandées.

## ✨ Fonctionnalités

### Pages disponibles
- ✅ **Accueil** - Hero section animée, services, statistiques, témoignages
- ✅ **À propos** - Histoire, équipe, valeurs, timeline
- ✅ **Services** - Corporate, Mariages, Culturel avec détails
- ✅ **Événements** - Portfolio avec filtres dynamiques
- ✅ **Galerie** - Lightbox photos avec filtres
- ✅ **Témoignages** - Slider animé avec avis clients
- ✅ **Blog** - Articles avec pagination
- ✅ **Contact** - Formulaire EmailJS + Google Maps

### Fonctionnalités avancées
- 🌓 **Dark/Light Mode** - Toggle avec sauvegarde préférence
- 🎬 **Animations AOS** - Animations au scroll
- 🎨 **Sliders Swiper** - Carrousels fluides
- 📸 **Lightbox** - Galerie photos immersive
- 📧 **EmailJS** - Envoi de formulaires par email
- 🗺️ **Google Maps** - Carte interactive
- 📱 **Responsive** - Design mobile-first
- ⚡ **Performance** - Lazy loading, optimisations
- ♿ **Accessibilité** - ARIA labels, navigation clavier

## 🛠️ Technologies

### Front-end
- HTML5
- CSS3 (Variables CSS, Flexbox, Grid)
- JavaScript ES6+

### Bibliothèques
- **AOS.js** - Animations au scroll
- **Swiper.js** - Sliders et carrousels
- **GSAP** - Animations avancées
- **Font Awesome** - Icônes
- **EmailJS** - Envoi d'emails
- **Lightbox2** - Galerie photos
- **Google Maps API** - Cartes interactives

## 📁 Structure du projet

```
even/
├── index.html          # Page d'accueil
├── about.html          # À propos
├── services.html       # Services
├── events.html         # Événements/Réalisations
├── gallery.html        # Galerie photos
├── testimonials.html   # Témoignages
├── blog.html           # Blog/Actualités
├── contact.html        # Contact/Devis
├── css/
│   └── style.css       # Styles principaux
├── js/
│   └── main.js         # JavaScript principal
└── README.md           # Documentation
```

## 🚀 Installation

1. **Cloner ou télécharger le projet**
   ```bash
   git clone [url-du-repo]
   cd even
   ```

2. **Ouvrir dans un navigateur**
   - Ouvrir `index.html` directement dans un navigateur
   - Ou utiliser un serveur local (VS Code Live Server, etc.)

3. **Configuration EmailJS** (optionnel)
   - Créer un compte sur [EmailJS](https://www.emailjs.com/)
   - Remplacer `YOUR_PUBLIC_KEY`, `YOUR_SERVICE_ID`, `YOUR_TEMPLATE_ID` dans `contact.html` et `js/main.js`

4. **Configuration Google Maps** (optionnel)
   - Obtenir une clé API Google Maps
   - Remplacer `YOUR_API_KEY` dans `contact.html`

## 🎨 Personnalisation

### Couleurs
Les couleurs sont définies dans `css/style.css` via les variables CSS :
```css
:root {
    --color-primary: #e63946;
    --color-secondary: #ff6b35;
    --color-accent: #ffb703;
    /* ... */
}
```

### Typographie
- Titres : **Poppins**
- Texte : **Inter**

### Contenu
- Modifier les textes directement dans les fichiers HTML
- Remplacer les images par vos propres photos
- Adapter les informations de contact

## 📱 Responsive Design

Le site est entièrement responsive avec breakpoints :
- Mobile : < 480px
- Tablet : 480px - 768px
- Desktop : > 768px

## ⚡ Performance

- Images avec lazy loading
- Animations optimisées
- Code minifié (à faire en production)
- Score Lighthouse cible : > 90

## 🔧 Configuration requise

- Navigateur moderne (Chrome, Firefox, Safari, Edge)
- Connexion internet pour les CDN (fonts, bibliothèques)
- Serveur web pour EmailJS et Google Maps (ou utilisation locale)

## 📝 Notes importantes

1. **EmailJS** : Nécessite une configuration pour fonctionner
2. **Google Maps** : Nécessite une clé API valide
3. **Images** : Les images utilisent des URLs Unsplash en exemple - remplacer par vos propres images
4. **Vidéo Hero** : Remplacer l'URL de la vidéo dans `index.html` par votre propre vidéo

## 🎯 SEO

- Meta tags optimisés sur chaque page
- Structure HTML sémantique
- Alt text sur toutes les images
- URLs propres et descriptives

## 📄 Licence

Ce projet est créé pour une startup événementielle sénégalaise. Tous droits réservés.

## 👨‍💻 Support

Pour toute question ou assistance, contactez l'équipe de développement.

---

**Créé avec ❤️ pour EventPro - Sénégal**

