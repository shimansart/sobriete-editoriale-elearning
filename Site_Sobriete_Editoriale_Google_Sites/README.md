# Guide d'intégration dans Google Sites — Parcours « Sobriété éditoriale et éco-conception des dispositifs e-learning »

## 1. Contenu de l'archive

- **`pages/`** : les six pages HTML autonomes et accessibles (RGAA / WCAG 2.1 AA), sans dépendance externe :
  1. `index.html` — Accueil et présentation générale du parcours (10 heures / 5 séances).
  2. `seance-1.html` — Séance 1 : Diagnostiquer les surcharges médiatiques et les obstacles techniques (120 min).
  3. `seance-2.html` — Séance 2 : Appliquer les principes de sobriété éditoriale (120 min).
  4. `seance-3.html` — Séance 3 : Arbitrer le choix des formats médias (120 min).
  5. `seance-4.html` — Séance 4 : Réutiliser et encadrer pédagogiquement des ressources ouvertes (120 min).
  6. `seance-5.html` — Séance 5 : Remédier et alléger une séquence pédagogique réelle (120 min).
- **`ressources/`** :
  - `maquette_module_temoin_s1.svg` (14 Ko), `maquette_module_temoin_s1.webp` (95 Ko), `maquette_module_temoin_s1.png` (144 Ko) — Maquette visuelle du module témoin surchargé (Séance 1).
  - `schema_memoire_uclouvain_s3.svg` — Schéma fixe modèle de reconception d'après Damien Vellut / Louvain Learning Lab (CC BY-NC-SA, Séance 3).
  - `schema_procedure_disciplinaire_s5.svg` — Schéma fixe modèle des 4 étapes disciplinaires du cas témoin *Droit du travail* (Séance 5).
  - `Modele_Prediagnostic_Seance1.rtf` et `Modele_Condensation_Seance2.rtf` — Gabarits hors ligne de secours pour les Livrables 1 et 2.
- **`LIENS_EXTERNES.md`** : inventaire complet et vérifié de toutes les URL et licences utilisées.
- **`VERIFICATIONS_ET_LIMITES.md`** : bilan des vérifications techniques/accessibilité et des limites documentaires.

---

## 2. Procédure pas à pas pour intégrer chaque page dans Google Sites

Chaque fichier HTML du dossier `pages/` est **100 % autonome** (CSS et JavaScript intégrés en interne, illustrations SVG intégrées directement dans le code HTML afin qu'aucune image ne soit cassée dans le bac à sable Google Sites).

### Étape A — Créer l'arborescence des 6 pages dans Google Sites
1. Ouvrez votre site dans **Google Sites** (`https://sites.google.com/`).
2. Dans le panneau latéral droit, ouvrez l'onglet **Pages**.
3. Renommez la page d'accueil initiale en **`Accueil`** (correspond à `index.html`).
4. Cliquez sur le bouton **`+` (Nouvelle page)** en bas du panneau *Pages* et créez successivement les cinq pages suivantes :
   - `Séance 1 — Diagnostic`
   - `Séance 2 — Sobriété éditoriale`
   - `Séance 3 — Arbitrage médias`
   - `Séance 4 — Réutilisation REL`
   - `Séance 5 — Atelier final`
5. Dans les paramètres de navigation de Google Sites (icône engrenage **Paramètres > Navigation**), choisissez le mode **Haut** ou **Latéral** afin que l'apprenant puisse basculer librement d'une séance à l'autre.

### Étape B — Intégrer le code HTML de chaque page
Pour chacune des 6 pages créées dans Google Sites :
1. Sélectionnez la page cible dans l'onglet **Pages**.
2. Ouvrez le fichier HTML correspondant (`pages/index.html`, `pages/seance-1.html`, etc.) dans un éditeur de texte (Bloc-notes, VS Code, TextEdit) et copiez **l'intégralité du code** (`Ctrl+A` puis `Ctrl+C`).
3. Dans Google Sites, ouvrez l'onglet **Insérer** (panneau droit) et cliquez sur **Intégrer** (`<>`).
4. Basculez sur l'onglet **Intégrer le code**, collez l'intégralité du code HTML (`Ctrl+V`), puis cliquez sur **Suivant** et **Insérer**.
5. **Ajustement de la hauteur du bloc intégré :** Étirez les poignées latérales du bloc jusqu'à la largeur complète de la zone de contenu (12 colonnes) et étirez la poignée inférieure vers le bas afin de limiter le double défilement vertical.

### Étape C — (Optionnel) Relier directement les boutons internes entre pages Google Sites
- Dans Google Sites, la barre de navigation native (en haut ou à gauche) assure déjà la navigation entre les 6 pages.
- Si vous souhaitez également que les liens internes (`Accueil`, `Séance 1`…`Séance 5` et les boutons `← Précédent / Suivant →` situés en bas de chaque page HTML) ouvrent directement les URL de vos pages publiées dans Google Sites :
  1. Publiez une première fois votre Google Site (**Publier**) et relevez l'URL publique de chacune des 6 pages.
  2. Dans le bloc `<script>` situé tout en bas de chaque fichier HTML, renseignez l'objet `GSITES_URLS` :
     ```javascript
     var GSITES_URLS = {
       "index": "https://sites.google.com/view/votre-site/accueil",
       "seance-1": "https://sites.google.com/view/votre-site/seance-1",
       "seance-2": "https://sites.google.com/view/votre-site/seance-2",
       "seance-3": "https://sites.google.com/view/votre-site/seance-3",
       "seance-4": "https://sites.google.com/view/votre-site/seance-4",
       "seance-5": "https://sites.google.com/view/votre-site/seance-5"
     };
     ```

### Étape D — Hébergement optionnel des fichiers `.rtf` de secours
- Les 5 outils de production intégrés dans les pages HTML permettent déjà de télécharger directement un fichier `.doc`, de copier tout le contenu dans le presse-papiers ou d'imprimer en PDF.
- Si vous souhaitez également proposer les gabarits vierges `Modele_Prediagnostic_Seance1.rtf` et `Modele_Condensation_Seance2.rtf` en téléchargement direct, déposez-les dans un dossier **Google Drive** partagé en *« Tous les utilisateurs disposant du lien (Lecteur) »* et ajoutez un bouton **Google Drive** dans Google Sites sous les activités 1.2 et 2.2.

---

## 3. Recette avant diffusion aux apprenants
1. Ouvrez l'URL publique du Google Site dans une **fenêtre de navigation privée** (sans compte Google connecté) pour vérifier l'accès ouvert.
2. Vérifiez l'affichage des 3 lecteurs vidéo `youtube-nocookie.com` (Séances 3 et 4).
3. Testez les boutons **« Tout copier dans le presse-papiers »**, **« Télécharger (.doc) »** et **« Imprimer / PDF »** dans les ateliers des Séances 1 à 5.
4. Activez l'aperçu **Mobile / Tablette** dans Google Sites pour contrôler l'absence de débordement horizontal.
