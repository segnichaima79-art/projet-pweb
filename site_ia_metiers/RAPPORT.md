# Rapport – Mini-projet Programmation Web 1 (2026-2027)

**Sujet :** Site web statique sur l'impact de l'IA sur les métiers
**Étudiant(s) :** Nom Prénom – email  (à compléter)
**Lien du site hébergé (GitHub Pages) :** (à compléter)

## 1. Pages du site
| Page | Rôle |
|---|---|
| index.html | Accueil : header + nav, présentation (article + 2 aside), tableau des 3 catégories (mis en forme en tuiles par CSS), footer |
| disparition.html | Métiers en voie de disparition (Présentation, Liste des métiers) |
| transformation.html | Métiers en transformation (+ Compétences) |
| emergence.html | Métiers émergents (+ Compétences) |

Les 3 pages de catégories ont le même plan : header, nav (menu latéral avec retour à l'accueil), main avec sections, aside (vidéo YouTube dans un iframe), footer.

## 2. Démarche
1. Lecture du sujet et choix des deux modèles de mise en page (nav horizontal pour l'accueil, nav latéral pour les catégories).
2. Écriture du HTML avec les balises structurantes.
3. Création des images en SVG (logo, bannière, illustrations).
4. Écriture de 2 feuilles de style : `style_index.css` et `style_metiers.css`.
5. Ajout du responsive (media queries) et des animations.
6. Tests sur grand et petit écran.

## 3. Balises HTML utilisées
header, nav, main, section, article, aside, footer, h1–h3, p, ul, ol, li, dl, dt, dd, table, caption, thead, tbody, tr, th, td, figure, figcaption, img, iframe, blockquote, a, strong, em, mark, small.

## 4. Sélecteurs CSS utilisés
- Éléments : `body`, `header`, `nav`, `table`…
- Classes : `.hero`, `.contenu`, `.lateral`, `.liste-metiers`, `.techno`, `.cles`, `.barres`
- Identifiants : `#presentation`
- Descendant : `nav li a`, `figure img`
- Enfant : `section > h2`, `.liste-metiers > li`
- Frère adjacent : `.lateral aside + aside`
- Attribut : `nav a[href^="disp"]`, `footer a[target="_blank"]`
- Pseudo-classes : `:hover`, `:first-child`, `:nth-child(odd/even)`
- Pseudo-éléments : `::after`, `::marker`
- Groupement : `th, td`

## 5. Propriétés CSS utilisées
- Flexbox : `display:flex`, `flex-direction`, `flex-wrap`, `justify-content`, `align-items`, `gap`, `flex`, `align-self`
- Texte et couleur : `color`, `background`, `linear-gradient`, `font-family`, `font-size`, `line-height`, `border-radius`, `box-shadow`
- Boîtes : `margin`, `padding`, `border`, `max-width`, `box-sizing`
- Images : `aspect-ratio`, `object-fit`, `object-position`
- Position : `position: sticky`
- Interactions : `transition`, `transform` (`scale`, `translateY`)
- Responsive : `@media (max-width)`, `@media (min-width)`
- Variables : `--accent`, `--pale`, `--sombre`

## 6. Utilisation de Flexbox
- **header (.hero)** : texte à gauche, image à droite.
- **nav (accueil)** : menu horizontal ; **nav (catégories)** : menu vertical.
- **.conteneur** : menu à gauche, contenu à droite.
- **section** : contenu à gauche, aside à droite.
- **.cles** : cartes de chiffres ; **.sources** : liste de sites.
- **footer** : colonnes de liens.

## 7. Sources et prompts
- Forum économique mondial, *Future of Jobs Report 2025* (22 % d'emplois bouleversés, 170 M créés, 92 M supprimés, 39 % de compétences modifiées).
- FMI, 2024 (40 % de l'emploi mondial exposé à l'IA) ; Goldman Sachs, 2023 (300 M d'emplois exposés).
- Futura-Sciences, HEC Paris, Tunisie Numérique, RSNA (C. Langlotz), The Medical Futurist, Workable, Salesforce.
- Vidéos YouTube : « Will AI Replace All of Us ? » (disparition), « Geoff Hinton : On Radiology » (transformation), résumé du rapport WEF Future of Jobs 2025 (émergence et accueil).
- Images : 4 images fournies par l'étudiant (illustrations générées par IA ou issues du web) : `humain-ia.jpg`, `travail-ia.jpg`, `ia-cerveau.jpg`, `ia-puce.png`. **À compléter : source exacte de chaque image.**
- Contenu textuel rédigé avec l'aide d'une IA générative (Claude, Anthropic). Prompt : « faire un site professionnel et créatif, avec des images, des statistiques, un style d'articles, des liens, des vidéos YouTube sur le sujet et des sites professionnels internationaux ».


## 8. Refonte graphique (v2)
- Palette : bleu Klein, encre violet-noir, lilas, rose, soleil, menthe (une couleur par catégorie).
- Typographies Google Fonts : Bricolage Grotesque (titres) et Hanken Grotesk (texte).
- Images passées en duotone par CSS (`filter: grayscale` + `mix-blend-mode: multiply`), couleur au survol.
- Section « Choisis ta porte d'entrée » : le tableau HTML est conservé, mais `display: grid/flex` le transforme en tuiles.
