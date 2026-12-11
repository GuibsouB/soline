# Site de l'association Soline

Site statique (HTML/CSS/JS, aucune dépendance à installer), compatible GitHub Pages.

## Structure
- `index.html` : tout le site. Les pages sont des vues routées par ancre : `#nous`, `#actions`, `#soutenir`, `#contact`.
- `img/` : logos, motif de l'asso, « Si » du chapitre 3
- `ph/` : photos
- `p/` : logos des partenaires
- `far/` : soutiens-gorge de la farandole

## À faire avant la mise en ligne
- Brancher le formulaire de contact (actuellement il n'envoie rien) : Formspree, script PHP existant, etc.
- Polices chargées depuis Google Fonts (Anton, Caveat, Karla) : à auto-héberger si besoin RGPD.

## Test en local
    python3 -m http.server 8000
puis http://localhost:8000
