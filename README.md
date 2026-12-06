# Maison Barek, plombier de parole

Site vitrine de Maison Barek (Bryce Barek, artisan plombier depuis 2016) : plomberie, chauffage et rénovation de salle de bain, de Gagny à Val d'Europe.

## Contenu

- `index.html` : la page complète (styles, scripts, carte vectorielle du secteur et données structurées pour Google sont intégrés).
- `img/` : photos des prestations et de la rénovation avant/après.

Aucune dépendance à installer : le site s'ouvre tel quel dans un navigateur. Seule la police Bricolage Grotesque est chargée depuis Google Fonts.

## Fonctions

- Diagnostic guidé : le visiteur choisit son problème et obtient la prestation, le prix et un message prêt à envoyer.
- Carte des prix avec photos.
- Vérificateur de commune et carte interactive des 67 communes desservies.
- Gestes d'urgence, questions fréquentes, contact par appel, SMS, WhatsApp ou e-mail.

## Mise en ligne (GitHub Pages)

1. Settings › Pages › Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
2. Pour le domaine `maisonbarek.fr` : renseigner le domaine dans Settings › Pages, puis créer chez le bureau d'enregistrement les enregistrements DNS indiqués par GitHub.

## À compléter avant la mise en ligne définitive

- Balise `canonical` et balises `og:url` / `og:image` (emplacement commenté dans l'en-tête de `index.html`).
- Mentions légales : adresse de l'entreprise, hébergeur, et mention de la source des contours de communes (IGN, Licence Ouverte).
- Nom commercial « Maison Barek » à déclarer pour l'entreprise individuelle (SIRET 822 767 554 00014).
