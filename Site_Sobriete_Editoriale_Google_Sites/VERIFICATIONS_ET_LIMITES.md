# Vérifications réalisées, adaptations Google Sites et limites assumées

## 1. Vérifications techniques et sobriété numérique
- **Autonomie totale des 6 pages HTML :** Chaque fichier du dossier `pages/` embarque ses propres styles CSS et scripts JavaScript en interne (`<style>` et `<script>`), sans chargement de bibliothèques tierces, sans polices web externes (utilisation de la pile typographique système native) et sans traceurs publicitaires.
- **Intégration sans rupture des schémas visuels :** Les schémas vectoriels (`maquette_module_temoin_s1.svg`, `schema_memoire_uclouvain_s3.svg`, `schema_procedure_disciplinaire_s5.svg`) sont à la fois intégrés directement dans le DOM HTML (garantissant un affichage immédiat dans l'iframe isolée de Google Sites sans dépendance à un chemin relatif externe) et fournis séparément dans le dossier `ressources/` (aux formats `.svg`, `.webp` et `.png`).
- **Protection de la vie privée sur les vidéos :** Toutes les vidéos intégrées utilisent exclusivement le domaine `https://www.youtube-nocookie.com/embed/...` accompagné d'un lien direct explicite et de la mention de licence.
- **Compatibilité avec le bac à sable (sandbox) de Google Sites :**
  - Les appels à `window.sessionStorage` sont encadrés par des blocs `try { ... } catch (e) {}` afin d'éviter toute erreur JavaScript si les cookies/stockages tiers sont bloqués par le navigateur.
  - Chaque atelier de production propose trois mécanismes complémentaires de sauvegarde locale : téléchargement d'un fichier `.doc` (généré côté client via Blob), copie complète dans le presse-papiers (avec repli `document.execCommand('copy')`) et impression directe (`@media print`).

## 2. Vérifications d'accessibilité éditoriale et technique (RGAA 4.1 / WCAG 2.1 AA)
- **Structure sémantique et navigation :** Attribut `lang="fr"` sur chaque page, lien d'évitement (« Aller directement au contenu principal »), repères HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`), hiérarchie cohérente des titres (`<h1>` à `<h4>`).
- **Navigation clavier et composants ARIA :**
  - Onglets interactifs dotés des rôles `tablist`, `tab`, `tabpanel` et navigation au clavier (`Flèche gauche`, `Flèche droite`, `Début`, `Fin`).
  - Accordéons dotés des attributs `aria-expanded` et `aria-controls`, complétés par des boutons « Tout déplier / Tout replier ».
  - Maquette interactive de la Séance 1 accessible à la fois par clic sur les 6 repères visuels et par une barre de boutons dédiée avec zone d'annonce dynamique `aria-live="polite"`.
- **Contrastes et lisibilité :** Palette à contraste élevé (texte principal `#1e293b` sur `#fafcfb` : ratio > 14:1 ; accents `#1f4e43` et `#1e3a5f` sur fond blanc : ratio > 9:1), largeur de lecture maîtrisée (`76ch`), tableaux encapsulés dans des conteneurs défilants horizontalement sur mobile (`overflow-x: auto`) avec en-têtes `scope="col"` et `scope="row"`.
- **Précaution méthodologique :** Conformément aux bonnes pratiques d'accessibilité, aucune certification formelle RGAA n'est revendiquée sans audit technique complet de l'environnement hôte Google Sites.

## 3. Vérifications épistémologiques et limites documentaires
- **Fidélité à Tony Bates (2022) :** Toutes les références théoriques renvoient aux chapitres 8 et 11 de *Teaching in a Digital Age: Third Edition – General* (BCcampus, licence CC BY-NC 4.0) vérifiés dans le fichier source `Chapter 8 et 11.docx`.
- **Distinction des statuts de savoir :** Les notions issues de Bates (5 questions préalables de la sect. 8.1.2, affordances de la sect. 8.2 à 8.6, 6 critères vidéo de la sect. 8.4.4, loi de substitution égale de la sect. 11.2.2, méthode en 5 étapes de la sect. 11.4.1 et 10 questions de la sect. 11.4.4) sont explicitement distinguées des citations secondaires (Salomon, 1979 ; Schramm, 1977 ; Marton & Säljö, 1976 ; Durbridge, 1984 ; Krathwohl, 2002 ; Means et al., 2010 ; Tamim et al., 2011) et des dispositifs créés spécifiquement pour ce cours.
- **Limites documentaires assumées :**
  1. Les chapitres absents de l'extrait source de Bates (modèle SECTIONS au chapitre 10, tendances REL au chapitre 12, assurance qualité au chapitre 13) ne sont pas mobilisés comme contenus établis par l'ouvrage.
  2. Aucune statistique environnementale chiffrée non sourcée (gCO₂e, kWh, analyse de cycle de vie) n'est introduite dans l'argumentation.
  3. Dans Google Sites, l'attribution automatique d'une hauteur d'iframe dépend de l'utilisateur lors de l'insertion : un ajustement manuel des poignées verticales du bloc intégré est nécessaire lors de la mise en page initiale (décrit dans `README.md`).
