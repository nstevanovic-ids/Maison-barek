# Plom Bryce

Site vitrine de Plom Bryce (anciennement B Plomberie & Chauffage ; Bryce Barek, artisan plombier depuis 2016) : plomberie, chauffage et rénovation de salle de bain, de Gagny à Val d'Europe.

## Contenu

- `index.html` : la page complète (styles, scripts, carte vectorielle du secteur et données structurées pour Google sont intégrés).
- `jeu.html` : le mini-jeu, autonome (aucune dépendance).
- `img/` : photos des prestations (bandeaux) et de la rénovation avant/après (`reno-1` à `reno-4`), sprite animé du mini-jeu (`jeu-bryce-run.png`).

Aucune dépendance à installer : le site s'ouvre tel quel dans un navigateur. Seule la police Bricolage Grotesque est chargée depuis Google Fonts.

## Fonctions

- En-tête fixe avec menu, numéro de téléphone et engagements (Réactivité, Fiabilité, Transparence).
- Diagnostic guidé : le visiteur choisit son problème et obtient la prestation, le prix tout compris et un message prêt à envoyer (appel, WhatsApp, SMS ou e-mail).
- Carte des prix avec photos ; tous les prix comprennent main d'œuvre, déplacement et fournitures (la recherche de fuite n'en demande pas).
- Carrousel avant/après d'une salle de bain sous combles, 4 points de vue.
- Vérificateur de commune avec suggestions dès la première lettre, et carte interactive des 76 communes desservies.
- Bons gestes, questions fréquentes, contact, liste des communes en bas de page pour le référencement.
- Mini-jeu « La tournée de Bryce » (`jeu.html`, page à part) : course en pixel art de Gagny à Val d'Europe, puis casse-briques en trois tableaux dans le siphon. Bouton d'accès en bas de la page d'accueil.

## Mise en ligne (GitHub Pages)

1. Settings › Pages › Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
2. Pour un domaine personnalisé (à choisir avec le nouveau nom) : renseigner le domaine dans Settings › Pages, puis créer chez le bureau d'enregistrement les enregistrements DNS indiqués par GitHub.

## À compléter avant la mise en ligne définitive

- Balise `canonical` et balises `og:url` / `og:image` (emplacement commenté dans l'en-tête de `index.html`).
- Mentions légales : adresse de l'entreprise, hébergeur, et mention de la source des contours de communes (IGN, Licence Ouverte).
- Nom commercial « Plom Bryce » à déclarer pour l'entreprise individuelle (SIRET 822 767 554 00014).
