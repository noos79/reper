# RepeR (suivi de chantier) — consignes pour Claude Code

## Le projet

Application web de suivi de chantier pour un usage personnel en bureau d'architecture (AASA, Belgique).
Elle sert à pointer des remarques sur un plan PDF, à y joindre des photos annotées et à produire un rapport PDF.

**Nom de l'application : RepeR** (décision du 26/10/2026) : nom et nom court du manifeste, titre de la
page. **Noms techniques : `reper`** (minuscules, décision du 29/10/2026, faute de données réelles à
garder) : dépôt GitHub et adresse GitHub Pages, base IndexedDB `reper`, format d'export `reper`,
préfixe des caches de `sw.js`. Ils ne doivent plus changer : l'application installée et ses données
sont liées à l'adresse, les données des appareils au nom de la base, les fichiers .zip au format, et le
nettoyage des anciens caches au préfixe. Les anciens noms (`suivi-chantier`, `suiviChantier`) ne sont
plus reconnus, sauf pour effacer les anciens caches.

Le propriétaire du projet (Niko) a des bases très légères en programmation. L'objectif de ce dépôt est
d'obtenir rapidement une application qui fonctionne ; l'apprentissage se fait ailleurs. Mais chaque
modification doit rester compréhensible et maintenable par lui.

**Principe directeur : une application la plus simple possible, pour aller vite sur le chantier.**
Poser une remarque ne doit pas obliger à parcourir une foule de choix avant de valider. Toute nouvelle
fonction qui ajoute des champs, des listes ou des étapes à la saisie doit être pesée à cette aune, et
signalée si elle alourdit la saisie.

## Règles de travail

- **Langue** : tout en français — échanges, commentaires dans le code, noms de variables et de fonctions,
  messages affichés, messages de validation Git. Éviter les anglicismes (« valider » et non « commiter »,
  « hors ligne » et non « offline », etc.).
- **Expliquer** chaque modification : ce qui change, dans quels fichiers, et pourquoi. Introduire les notions
  nouvelles en quelques phrases simples.
- **Faire exactement ce qui est demandé.** Si une amélioration supplémentaire semble utile, la proposer
  d'abord au lieu de la faire.
- **Signaler** les incohérences, les risques (perte de données, sécurité, lisibilité sur le terrain) et les
  limites d'une solution, même si elles n'ont pas été demandées.
- **Demander avant de valider et d'envoyer** sur GitHub. Messages de validation courts et descriptifs.
- Ne jamais ajouter de PDF de plans ni de données réelles de chantier au dépôt : il est **public**.

## Choix techniques (ne pas en changer sans le proposer)

- HTML, CSS et JavaScript simples, **sans cadriciel ni étape de compilation**. Modules ES (`type="module"`).
- Bibliothèques chargées depuis un CDN, **versions figées** :
  - pdf.js `pdfjs-dist@4.10.38` (affichage des plans)
  - Panzoom `@panzoom/panzoom@4.5.1` (zoom et déplacement)
  - Dexie `dexie@4.0.10` (base IndexedDB)
  - JSZip `jszip@3.10.1` (export et import)
  - pdf-lib `pdf-lib@1.17.1` (`dist/pdf-lib.esm.min.js` : plan annoté et rapport en PDF)
  - fontkit `@pdf-lib/fontkit@1.1.1` (polices de la charte dans le rapport ; gros fichier, chargé
    seulement au premier rapport par `import()`)
- Hébergement : GitHub Pages (`https://<compte>.github.io/reper/`).
- Tests en local avec l'extension VS Code Live Server.
- Structure : `index.html`, `css/charte.css`, `css/style.css`, `js/app.js`, `polices/`,
  `manifest.webmanifest`, `sw.js` (service worker, à la racine pour couvrir tout le site), `icones/`.
- **Contournement du cache** : `index.html` charge `css/charte.css?v=N`, `css/style.css?v=N` et
  `js/app.js?v=N`. Augmenter `N` à chaque modification du CSS ou du JS (un seul numéro commun),
  **et le même numéro dans `const VERSION` de `sw.js`** : sinon le service worker continue de servir
  l'ancienne copie. Tout nouveau fichier de l'application doit être ajouté à la liste `FICHIERS` de `sw.js`.
- **Hors ligne** (`sw.js`) : la page passe par le réseau d'abord (3 s au plus, puis copie en cache) ;
  tous les autres fichiers sont servis depuis le cache. Une mise à jour apparaît donc au plus tard
  à la deuxième ouverture. Quand un nouveau service worker prend la main, il envoie sa `VERSION` aux
  pages ouvertes ; si elle diffère du `?v=N` de `app.js`, un bandeau « nouvelle version disponible »
  propose de recharger. Chrome ne cherchant une nouvelle version qu'à l'ouverture d'une page,
  `app.js` lui demande aussi de vérifier quand l'application revient au premier plan (`visibilitychange`).
- **Installation** : bouton « installer » sur l'écran Projets, caché par défaut, affiché seulement quand
  Chrome envoie `beforeinstallprompt` (application installable et pas encore installée).
- Appareils cibles : **Android (Chrome) et PC Windows (Chrome)**. iPhone et iPad non testés en V1.

## Données

Base IndexedDB `reper`, via Dexie :

```
projets:   "id, nom"            // id, nom, creeLe, dernierNumero, dernierRapport (n° du dernier rapport produit),
                                // image (Blob JPEG, 1600 px au plus), imageLargeur, imageHauteur (facultatifs)
plans:     "id, projetId, nom"  // id, projetId, nom, fichier (Blob PDF), page, niveauId, lotId (facultatifs),
                                // nombreVersions (anciennes versions déjà créées, compteur des indices)
remarques: "id, planId, projetId"
           // id, projetId, planId, numero, x, y, texte, statut, date,
           // niveauId, localId, lotId, ceId (facultatifs : null = non renseigné)
photos:    "id, remarqueId, planId, projetId"          (depuis la version 2 du schéma)
           // id, projetId, planId, remarqueId, image (Blob JPEG), largeur, hauteur, traits, ajouteeLe
niveaux:   "id, projetId"                              (depuis la version 3 du schéma)
           // id, projetId, nom, ordre
locaux:    "id, projetId, niveauId"                    (depuis la version 3 du schéma)
           // id, projetId, niveauId, numero, nom, ordre
lots:      "id, projetId"                              (depuis la version 4 du schéma)
           // id, projetId, numero, nom, entreprise, courriel
ce:        "id, projetId, lotId"                       (depuis la version 4 du schéma)
           // id, projetId, lotId, nom, ordre, entreprise, courriel
contours:  "id, projetId, planId, localId"            (depuis la version 6 du schéma)
           // id, projetId, planId, localId, points (liste de coins [x, y] en proportion du plan)
versionsPlan: "id, projetId, planId"                   (depuis la version 7 du schéma)
           // id, projetId, planId, rang (1, 2…), indice ("A", "B"…), fichier (Blob PDF), page,
           // remplaceLe (AAAA-MM-JJ), pastilles (liste de { numero, statut, x, y } au remplacement)
rapports:  "id, projetId"                              (depuis la version 8 du schéma)
           // id, projetId, numero (1, 2… par projet), date, type ("general" / "local"),
           // remarques (identifiants des remarques que le rapport contenait)
```

Décisions à respecter :
- Toute modification de schéma passe par une **nouvelle version** (`db.version(3)`…), jamais en modifiant
  une version existante : des appareils ont déjà des données. Version actuelle : **8** (la version 5 a
  retiré le champ `entreprise` des remarques).
- **Anciennes versions d'un plan** (indices) : « mettre à jour le PDF » garde le PDF actuel dans
  `versionsPlan`, avec l'indice suivant (`lettreIndice` : 1 → A… 26 → Z, 27 → AA) et une **copie des
  pastilles** (numéro, statut, position) ; le nouveau PDF le remplace dans le plan, dont les remarques ne
  bougent pas, sauf recalage. Le plan actuel porte la lettre qui suit (`nombreVersions` + 1).
- **Recalage** (12c) : fenêtre `ficheCadrage` à chaque remplacement : « même cadrage » (rien ne bouge),
  « recaler par deux points » ou croix (rien n'est remplacé). Recalage : deux repères touchés sur
  l'ancien plan (indice), puis les mêmes sur le nouveau (touche brève, glisser déplace le plan ; repères
  à au moins `ECART_MIN_REPERES` pixels l'un de l'autre). Le passage est calculé **en points PDF** (pas en
  proportion, pour ne pas déformer si les PDF n'ont pas les mêmes proportions) : z' = a·z + b en nombres
  complexes (agrandissement, rotation, décalage ; `calculerPassage`). Échelle hors de 0,1 à 10 : refusé.
  Pastilles et **contours** du plan sont recalés ; une position hors du nouveau plan est ramenée au bord.
  Aperçu, puis « Garder ce recalage ? » : non, croix ou retour = rien n'est enregistré (le nouveau PDF
  reste, pastilles à leur ancienne place). La copie des pastilles de l'ancienne version ne change pas.
  Les indices ne sont **jamais réutilisés**, même après suppression. Le nouveau PDF est vérifié (lisible
  par pdf.js) avant toute question. Supprimer un plan supprime ses anciennes versions.
- **Locaux** importés depuis un CSV : colonnes `niveau ; n° ; nom`, séparateur « ; », 1re ligne = titres
  (ignorée), encodage UTF-8 (« CSV UTF-8 » d'Excel) ou Windows-1252 (« CSV séparateur point-virgule »),
  reconnu automatiquement. Lignes sans niveau ou sans n°, et doublons (même niveau et même n°), ignorés et
  signalés. Les niveaux sont créés dans l'ordre d'apparition (`ordre`). Un nouvel import **remplace** la
  liste après confirmation, mais un niveau (même nom) ou un local (même niveau, même n°) déjà connu
  **garde son `id`** : les liens des remarques vers les locaux survivent à un réimport.
- **Lots et CE** saisis dans l'application (écran « Lots »). Lots triés par n° (comparaison numérique :
  2 avant 10) ; n° unique dans le projet. Un lot compte **au moins un CE** : le premier est demandé à la
  création du lot, et le dernier CE d'un lot ne peut pas être supprimé (supprimer le lot). Deux CE d'un
  même lot ne portent pas le même nom. Supprimer un lot supprime ses CE (transaction).
- **Intervenants** : `entreprise` et `courriel` (facultatifs) sur le lot = l'adjudicataire ; sur le CE =
  le sous-traitant éventuel. Un nom vide retire l'entreprise et son adresse ; adresse vérifiée
  simplement (`ADRESSE_VALIDE`).
- **Liens des remarques** (`niveauId`, `localId`, `lotId`, `ceId`) : le local sert seulement au tri et au
  filtre ; il est indépendant de la numérotation. Un plan peut avoir un `niveauId` et un `lotId` (plan qui
  ne concerne qu'un lot), proposés d'office pour ses nouvelles remarques, avec le CE si le lot n'en a
  qu'un (les changer ne modifie pas les remarques existantes).
- **Suppression d'un élément lié** : la remarque est gardée et **perd seulement le lien**, après un
  avertissement qui donne le nombre de remarques touchées, dans la même transaction. Lot supprimé → lot et
  chapitre retirés des remarques, lot retiré des plans ; CE supprimé → chapitre retiré (lot gardé) ; réimport des locaux → niveau ou local
  disparus retirés des remarques et des plans.
- **Contours des locaux** : un contour par local et par plan (le même local peut avoir un contour sur
  plusieurs plans), coins **en proportion du plan (0 à 1)**, arrondis à 4 décimales. À la pose d'une
  pastille, le contour qui contient le point donne le niveau et le local (s'ils se chevauchent : le plus
  petit) ; hors contour, le niveau du plan. Les remarques déjà posées ne sont pas modifiées d'office :
  en quittant le mode contours après avoir dessiné, modifié ou effacé des contours (`locauxTouches`), la
  fenêtre `ficheLocaux` liste les remarques qui changent de local (`proposerChangementsDeLocal`), cases
  cochées ; disquette = appliquer les cochées (local et niveau), croix = rien. Remarque concernée : dans
  le contour d'un autre local, ou plus dans le contour de son local (→ « aucun local »), et seulement si
  l'un des deux locaux fait partie des contours touchés (un local choisi à la main sans rapport n'est
  jamais remis en cause). Hors de tout contour, le local n'est retiré que s'il a un contour sur ce plan. Supprimer
  un plan supprime ses contours ; un réimport des locaux efface les contours des locaux disparus (après
  avertissement), les autres survivent car les locaux gardent leur `id`.
- Photos **réduites à 1600 px** (plus grand côté, JPEG 0,85) à l'ajout. L'image d'origine et les
  **traits** sont gardés séparément (annotation modifiable) : `traits` = liste de traits, chaque trait =
  liste de points `[x, y]` **en proportion de l'image (0 à 1)**. Couleur : `--trait-annotation`.
- Les photos d'une fiche ne sont écrites qu'à « enregistrer », dans la même transaction que la remarque ;
  « annuler » (ou la fermeture de la fiche) abandonne les photos ajoutées.
- Positions `x` et `y` des remarques **en proportion du plan (0 à 1)**, jamais en pixels.
- Numérotation des remarques **continue par projet** ; un numéro n'est **jamais réutilisé**, même après
  suppression (compteur `dernierNumero` sur le projet, consommé à l'enregistrement). Elle sert à compter
  les remarques et à les situer sur le plan ; elle est **indépendante des locaux** et des **trous** dans
  la suite sont normaux.
- `statut` : `"ouverte"`, `"majPlan"` (mise à jour du plan : le plan ne tient pas compte des dernières
  modifications ou de ce qui est réellement réalisé ; depuis le 18/12/2026) ou `"levee"`. Libellés et
  couleurs dans la table `STATUTS` de `app.js` (une valeur inconnue est traitée comme ouverte).
- `date` : date de constat (AAAA-MM-JJ, date locale), remplie avec la date du jour.
- Suppressions en cascade dans une **transaction** (jamais de remarques ni de photos orphelines).
- **Rapports produits** : chaque rapport produit (PDF téléchargé) est mémorisé dans `rapports` avec son
  n° (compteur `dernierRapport` du projet, jamais réutilisé), sa date, son type et les remarques qu'il
  contenait. Une remarque est « déjà rapportée » si elle figure dans au moins un rapport précédent ;
  le rappel cite le **dernier** rapport qui la contenait. Une remarque supprimée peut rester citée dans un
  ancien rapport : sans conséquence. **Annulation** (rapport d'essai) : la fenêtre « Rapport » affiche
  le dernier rapport produit et « annuler ce rapport » ; seul le **dernier** s'annule (on peut répéter),
  `dernierRapport` redescend et son n° est réutilisé ; le PDF déjà téléchargé reste sur l'appareil.
- Export `.zip` : `projet.json` (format `reper`, **version 9**, avec `niveaux`, `locaux`, `lots`,
  `ce`, `contours`, `versions` et `rapports` ; remarques avec leurs liens) +
  `plans/<id>.pdf` + `photos/<id>.jpg` + `versions/<id>.pdf`. L'import accepte les versions 1 (sans photos), 2 (sans locaux),
  3 (sans lots), 4 (remarques avec le champ `entreprise`, retiré à l'import), 5 (sans contours), 6 (sans
  anciennes versions), 7 (sans rapports), 8 (sans image du projet) et 9. L'image du projet est rangée
  dans `projet/image.jpg`, jamais dans `projet.json`. Un lien rempli qui ne
  mène nulle part refuse l'import. Les fonctions `tablesDuProjet` et `viderProjet` listent toutes les tables d'un projet : y ajouter
  chaque nouvelle table.
- Les données sont **propres à chaque appareil** et à chaque adresse (Live Server et GitHub Pages ont des
  bases séparées). Pas de synchronisation en V1.

## Interface

Écrans (`<section class="ecran">`, un seul visible à la fois via `hidden`) :
1. **Projets** : logo RepeR à gauche du titre, à la place exacte du bouton « retour » des autres
   écrans (classe `logoEntete`, même largeur et même hauteur, collé à gauche) ; liste, création,
   suppression, export, import ; « image » : image du projet (réduite comme les photos), affichée en
   vignette carrée devant le nom et en haut de la page de garde du rapport. Pas encore de moyen de
   retirer une image (seulement la remplacer).
2. **Projet** : liste des plans (indice actuel si le PDF a été remplacé, niveau et lot éventuels, nombre
   de remarques ouvertes), ajout d'un PDF, « modifier » (petite fenêtre `fichePlan` : niveau, lot,
   « mettre à jour le PDF »), « PDF » (plan annoté), suppression ; sous chaque plan, ses **anciennes
   versions** en retrait (« indice A · remplacé le … », de la plus récente à la plus ancienne), qu'on
   ouvre en les touchant, « PDF » et « supprimer » ; boutons « rapport », « locaux » et « lots ».
   - **Rapport** : fenêtre `ficheRapport` : « type » (général / par local), « remarques » (toutes /
     ouvertes seulement / ouvertes et màj plan / màj plan seulement / levées seulement :
     `FILTRES_STATUT`), niveau, local
     (réduit au niveau), lot, chapitre (réduit au lot, **sans** choix d'office : un lot seul = tout le
     lot), « ordre » : **« Nouvelles d'abord, puis rappel »** (choix d'office) = dans chaque liste du
     rapport (par plan, par local, sans local), d'abord les remarques jamais rapportées, par n° ; puis
     les remarques déjà rapportées, groupées par dernier rapport qui les contenait (le plus récent
     d'abord), chaque groupe précédé de la note « Les remarques suivantes ont fait l'objet du rapport
     n° X du JJ/MM/AAAA et sont reprises à titre de rappel. », par n° ; les rappels n'ont **pas de
     photos** (ni dans la liste ni à la fin) ; ou **« Toutes ensemble »** (sans note, toutes les photos).
     « tri » (rapport général seulement, grisé pour le rapport par local) : par n°, ou **par local**
     (niveau, puis ordre de la liste des locaux, puis n° ; sans local après les locaux de son niveau,
     sans niveau à la fin), appliqué dans chaque groupe « nouvelles » / « rappel ».
     « photos » (dans la liste / à la fin du rapport / sans photos) ; « — » = pas de filtre. Page de
     garde : « rapport n° X », l'ordre et le tri choisis, et « dont N nouvelles » à partir du 2e rapport. Fichier
     « projet - rapport X AAAA-MM-JJ.pdf ». Les
     choix restent ceux du rapport précédent. « produire le PDF » ; bandeau `bandeauTravail` pendant la
     préparation.
   - **Locaux** (`ecranLocaux`) : locaux regroupés par niveau (titre du niveau en étiquette), « importer CSV ».
   - **Lots** (`ecranLots`) : chaque lot en étiquette « lot N · nom » (modifier, supprimer), ses CE en
     dessous (renommer, supprimer), « + ajouter un CE » ; boutons « intervenants » et « nouveau lot ».
     Saisies par les fenêtres de question du navigateur (`prompt`).
   - **Intervenants** (`ecranIntervenants`, retour vers Lots) : par lot, « entreprise du lot » puis chaque
     CE avec son sous-traitant ; « modifier » demande le nom puis l'adresse électronique.
3. **Plan** : affichage du PDF (page 1), zoom (jusqu'à `ZOOM_MAX` = 10 fois ; molette : `PAS_MOLETTE`), appui long (600 ms) pour poser une remarque, pastilles
   cliquables ouvrant la fiche remarque (`<dialog>`). En-tête toujours sur une ligne : « liste »,
   « contours », « recadrer » (remet le plan en entier dans la zone visible, barre des contours comprise,
   et termine la vue local).
   - **Vue local** : **double touche** sur le plan (deux touches brèves, `DELAI_DOUBLE_TOUCHE` 350 ms et
     `ECART_DOUBLE_TOUCHE` 30 px au plus ; pas en mode contours, déplacement, recalage ni ancienne
     version) → fenêtre `ficheVueLocal` « Centrer sur ce local ? » avec la liste des locaux qui ont un
     contour ou des remarques sur ce plan, le local sous le doigt choisi d'office. « centrer »
     (`centrerSurLocal`) zoome sur son contour, sinon sur ses pastilles (zone d'au moins
     `TAILLE_VUE_LOCAL_MIN`, air `AIR_VUE_LOCAL_ECRAN`) ; la liste des remarques ne montre alors que ce
     local, sous son nom (`titrePanneau`), jusqu'à « recadrer » ou un autre plan (`localVue`). Les
     pastilles des autres locaux restent sur le plan.
   - **Liste des remarques** (bouton « liste », enfoncé = affichée) : panneau à droite du plan
     (`panneauRemarques`), par n° : rond de la couleur du statut avec le n°, puis la description sur
     **deux lignes au plus** (« … » au-delà). Toucher une ligne ouvre la fiche (sauf pendant un
     déplacement de pastille ou en mode contours). Cachée au
     départ ; le choix reste valable d'un plan à l'autre jusqu'à la fermeture de l'application. Mise à
     jour par `dessinerPastilles`. Pas de liste sur une ancienne version (pastilles copiées sans texte).
   - **Mode contours** (bouton « contours », qui sert aussi à en sortir, comme « terminé ») : barre en
     bas (`barreContours`) avec une aide, la liste des locaux (ceux du niveau du plan, sinon tous,
     groupés par niveau ; « ✓ » = déjà dessiné sur ce plan ; les locaux d'un autre niveau qui ont un
     contour sur ce plan sont listés à part, groupe « autre niveau », pour pouvoir l'effacer ; hors
     dessin, une touche brève sur le n° d'un local sur le plan le choisit dans la liste), « annuler le point » (pendant le dessin),
     « effacer le contour » (local déjà dessiné), « terminé ». L'application propose le premier local
     sans contour ; une touche brève pose un coin (glisser déplace le plan, l'appui long ne pose pas de
     remarque) ; **accroche orthogonale** (`accrocher`) : un côté à `ANGLE_ACCROCHE` (10°) près de
     l'horizontale ou de la verticale de l'écran est redressé, et l'autre coordonnée s'aligne sur le
     premier coin à `DISTANCE_ACCROCHE` pixels près (dernier côté droit) ; toucher à nouveau le premier coin (à `DISTANCE_FERMETURE` près, 3 coins au moins) ferme
     et enregistre le contour, puis passe au local suivant sans contour. **Local déjà dessiné choisi** :
     son contour est mis en évidence et ses coins deviennent des poignées à **faire glisser** (enregistré
     au lâcher ; une touche brève sur un coin commence un nouveau contour) ; une **poignée au milieu de
     chaque côté** (disque blanc cerclé de turquoise, `deplacerCote`) déplace le côté entier
     perpendiculairement à lui-même, ses deux coins ensemble (calcul en pixels d'écran) ; redessiner entièrement
     demande confirmation. N° du local : disque turquoise, chiffres noirs. Les pastilles sont cachées pendant le dessin ; les contours (calque SVG
     `calqueContours`, n° du local au milieu) ne sont visibles **qu'en mode contours**.
   - **Ancienne version** (`versionConsultee`, ouverte depuis la liste des plans) : titre « nom · indice A »,
     PDF de l'époque avec les pastilles copiées au remplacement ; **lecture seule** (pastilles sans fiche,
     pas d'appui long, bouton « contours » caché).
   - **Déplacement d'une pastille** : bouton « déplacer » de la fiche (remarque existante seulement), qui
     **enregistre d'abord la fiche** ; barre en bas (`barreDeplacement`) : « touche la nouvelle place… »,
     « annuler ». Une touche brève pose la pastille (glisser déplace le plan, pas d'appui long) ; la
     pastille déplacée reste visible, estompée, et les autres ne réagissent plus au toucher. Si la nouvelle
     place est dans le contour d'un **autre local**, l'application demande s'il faut mettre à jour le
     niveau et le local de la remarque.

Fiche remarque : « description » (étiquette au-dessus du champ), puis une grille à deux colonnes
(`grilleFiche`) : « statut », « niveau », « local », « lot », « chapitre » et « date » avec l'étiquette et
le champ sur la même ligne ; « statut » = **trois boutons** « ouvert », « màj plan », « levé » (un seul
enfoncé, `aria-pressed` ; enfoncé = couleur de la pastille, texte noir en gras ; sinon blanc bordé de noir) ; « photos » (étiquette, vignettes en dessous). Les étiquettes ont la largeur de
la plus longue. Listes déroulantes avec un premier choix « — » (non renseigné) : « local » réduit aux
locaux du niveau (affichés « n° · nom ») ; « chapitre » = **CE**, réduit aux CE du lot, choisi d'office
si le lot n'en a qu'un. Changer de niveau ou de lot vide le choix qui en dépend. Les entreprises
n'apparaissent pas dans la fiche. Boutons du bas : **disquette** (enregistrer) et **croix** (annuler),
icônes SVG (classe `icone`, `aria-label` pour le nom) ; « déplacer » ; « supprimer ». **Clavier** : à
l'ouverture, le focus va à la description pour une **nouvelle** remarque (on commence par l'écrire), au
titre (`tabindex="-1"`) pour une remarque **existante**, pour que le clavier reste caché tant qu'on ne
touche pas la description (attribut `autofocus` réglé dans `ouvrirFiche`). Zone « photos » (vignettes + « prendre une photo » et « galerie »). Deux boutons car le
sélecteur de photos des Android récents ne propose plus l'appareil photo : « prendre une photo » utilise
`capture="environment"` pour l'ouvrir directement. Une
vignette ouvre l'**écran d'annotation** (`<dialog id="editeurPhoto">`, plein écran) : trait rouge au
doigt, « annuler le trait », « supprimer », « terminé ».

En-têtes : si la place manque (téléphone), les boutons passent sur une deuxième ligne, à droite ; le titre
garde au moins 9em. Sauf l'écran **Plan**, toujours sur une ligne (titre coupé par « … ») pour garder la
hauteur au plan.

**PC et tablette en paysage** (largeur ≥ 900 px, hauteur ≥ 560 px) : la fiche flotte **à droite** pour
laisser le plan visible ; téléphones et portrait : fiche au centre. Elle reste **modale** (le plan ne
réagit pas tant qu'elle est ouverte). Piste à étudier plus tard : fiche fixe à droite, non modale, dont
le contenu change quand on touche une autre pastille ; il faudra alors décider du sort des modifications
non enregistrées (enregistrement automatique, ou question avant de changer de remarque).

**Zoom à deux doigts accéléré** : Panzoom calcule le pincement en *ajoutant* l'écart des doigts au zoom
(trop lent à fort zoom). Avant chaque calcul de Panzoom, `app.js` règle son `step` pour obtenir un zoom
proportionnel : zoom de départ × (écart / écart de départ) ^ `EXPOSANT_PINCEMENT` (1,4 : doubler l'écart
des doigts zoome environ 2,6 fois).

**Centrage du plan** : `#contenuPlan` est centré par `margin: auto`, **jamais** par `align-items` /
`justify-content` sur `#cadrePlan` : Panzoom tient compte des marges pour zoomer autour des doigts ou de
la souris, pas du centrage flex (le zoom dérivait loin du point visé).

**Netteté au zoom** : le plan entier est dessiné une fois à l'ouverture (`canevasPlan`, finesse limitée :
un plan entier net à 10 fois dépasserait la mémoire d'un téléphone). 0,1 s après l'arrêt d'un zoom ou
d'un déplacement (`panzoomchange`, `DELAI_NETTETE`), **seule la partie visible** est redessinée à la
finesse exacte du zoom dans un second canevas (`canevasNet`, créé par `dessinerZoneNette`), posé par-dessus
le plan, sous les contours et les pastilles, sans capter le toucher. Il n'existe que si le plan de base
n'est plus assez fin ; un dessin en cours est annulé par un nouveau geste ; la nouvelle zone remplace
l'ancienne une fois prête (pas de clignotement).

**Boutons « enregistrer » et « annuler »** de toutes les fenêtres : icônes disquette et croix (la croix
aussi pour annuler un déplacement de pastille). « Annuler le point » et « annuler le trait » (défaire un
geste) restent en texte.

Mobile : `interactive-widget=resizes-content` dans le viewport pour que le clavier ne masque pas la fiche,
**complété par** `visualViewport` (fonction `ajusterFicheAuClavier`) qui centre la fiche dans la zone visible
au-dessus du clavier, car certaines tablettes ne réduisent pas la page.

## Charte graphique

Inspirée de l'en-tête des documents AASA : noir sur blanc, étiquettes en pastille noire, champs soulignés,
grand trait de séparation. **Minimaliste**, beaucoup d'air, pas de fioritures.

Les **valeurs** sont dans `css/charte.css` (variables CSS) ; `css/style.css` les utilise et n'écrit
**jamais** une couleur, une police ou une épaisseur de trait en dur. Changer de charte = modifier
`charte.css`. Les rapports PDF devront reprendre ces mêmes valeurs.

- **Fond** blanc, encre noire.
- **Polices**, fichiers dans `polices/` (licence SIL OFL jointe), jamais chargées depuis un site extérieur
  (fonctionnement hors ligne) :
  - Roboto Condensed **Regular (400)** pour le texte, **600** pour les titres ;
  - **Dosis 400** pour les boutons et les étiquettes.
  - Rapport PDF : `roboto-condensed-400.ttf`, `roboto-condensed-600.ttf`, `dosis-400.ttf`,
    `dosis-600.ttf`, une graisse par fichier (pdf-lib ne sait pas choisir une graisse dans les `.woff2`
    variables de l'écran ; fontkit plante sur les `.woff`/`.woff2`). Sous-ensemble latin de Fontsource,
    converti de WOFF en TTF sans perte. Elle remplace Letter Gothic Std, police de la
    charte papier, qui est payante (Adobe) et ne peut pas être diffusée.
- **Boutons** : pastille noire, texte blanc, **minuscules**, bords arrondis à 50 % de la hauteur. Au
  toucher, les couleurs s'inversent. Même taille de texte que le texte courant (`--taille-texte`).
  Exception : « supprimer » de la fiche en **orange, texte noir en gras**. Boutons **secondaires**
  (classe `secondaire` : « prendre une photo », « galerie », « installer ») : couleurs inversées, fond blanc, bordure et
  texte noirs. Flèche de retour : dessin SVG (classe `fleche`),
  trait épais, branches obliques longues.
  Actions discrètes d'une ligne de liste (exporter, supprimer) :
  texte gris seul, même police. Un sigle reste en majuscules dans ce texte en minuscules (classe `sigle`,
  ex. « + ajouter un CE »).
- **Étiquettes** des champs (fiche) : même pastille noire que les boutons, au-dessus du champ.
- **Champs** à remplir : sans trait, sauf le texte de la remarque (trait noir fin en dessous) ; trait
  turquoise pendant la saisie.
- **Traits de séparation** : 4 points, noirs (sous l'en-tête des écrans, sous le titre de la fiche).
- **Fond derrière le plan** : quadrillage de petites croix grises à trait très fin (« + »), comme sur les documents AASA
  (variable `--motif-fond`). Le plan reste sur fond blanc par-dessus.
- **Logo AASA** : pas dans le dépôt (public).
- **Logo de l'application RepeR** : `icones/reper-logo.svg` (27/10/2026 : disque bleu-gris `#464863`
  avec un reflet blanc, dans un anneau turquoise `#43B9BA` ; **sans fond ni lettre**, l'espace entre
  l'anneau et le disque est transparent ; cadrage centré sur le cercle avec 4 % de marge), aussi
  icône d'onglet, logo de l'écran Projets et (en PNG) du pied de page des rapports. Icônes tirées du
  SVG par Edge (icône adaptative sur fond **blanc**) :
  `icone-192.png`, `icone-512.png` (logo tel quel, « any ») et `icone-512-adaptative.png` (« maskable » :
  fond plein, logo réduit à 80 % au centre, pour la découpe ronde ou arrondie d'Android). Le logo
  change → refaire les trois PNG.

Palette AASA (couleurs de signalement, pas de décor) :
- `#EE9227` orange → remarque **ouverte**
- `#95C25B` vert → remarque **levée**
- `#23A9A7` turquoise → remarque **màj plan** ; accent (soulignement du champ en saisie, contours)
- `#97D9DB` turquoise clair → en réserve (sélection, filtre actif)

Lisibilité en plein soleil : **jamais de texte blanc sur l'orange, le vert ou le turquoise** (contraste
insuffisant) ; numéros des pastilles en noir. Pastilles : simple cercle de couleur avec le numéro, sans
bordure ni ombre, taille constante quel que soit le zoom (variable CSS `--echelle`).

## État d'avancement

Fait :
1. Chaîne complète VS Code → GitHub → GitHub Pages → téléphone.
2. Affichage d'un plan PDF.
3. Zoom et déplacement (netteté suffisante pour situer une remarque).
4. Pose, modification et suppression de remarques.
5. Enregistrement sur l'appareil ; écrans Projets / Projet / Plan.
6. **Export et import d'un projet** (fichier `.zip` : `projet.json` + `plans/<id>.pdf`). L'import
   **remplace** un projet existant (reconnu par son `id`, pas par son nom) après confirmation, sans
   fusion. Format versionné (`format`, `version: 1` ; nom du format `reper` depuis le 29/10/2026).
7. Photos sur les remarques, avec annotation à main levée (trait rouge au doigt, annuler le dernier trait),
   ajoutées à l'export (format d'export version 2).
8. Application installable et hors ligne (manifeste web, service worker, icônes), bouton « installer »,
   bandeau « nouvelle version disponible ». Vérifié sur Android.

9. Structure du projet, en trois morceaux :
   - **9a (fait)** : niveaux et locaux (niveau, n°, nom), importés depuis un fichier **CSV** plutôt
     qu'Excel (SheetJS sur le CDN : version ancienne avec failles connues) ; écran « Locaux » ; schéma 3,
     export version 3.
   - **9b (fait)** : **lots** du marché et **CE** (corps d'exécution), saisis **dans l'application** (pas de
     CSV) : chaque CE appartient à un lot ; un lot compte
     un ou plusieurs CE (ex. lot 1 Gros-œuvre → Démolitions, Égouttage, Structures, Toiture,
     Menuiseries extérieures ; lot 3 Électricité → un seul CE Électricité) ;
     page **Intervenants** : une entreprise par lot (l'adjudicataire, destinataire habituel des
     rapports) et, si besoin, un sous-traitant par CE ; chacun avec son adresse électronique
     (facultative). Les entreprises n'apparaissent **ni dans la fiche ni dans la liste des remarques** ;
     schéma 4, export version 4.
   - **9c (fait)** : un plan peut être lié à un niveau (facultatif) ; fiche : niveau → local (liste réduite au
     niveau, n° rempli automatiquement, sert seulement au tri et au filtre) ; lot → CE, affiché
     « chapitre » (liste réduite au lot). Le champ libre actuel « chapitre » (champ `entreprise` des
     données) disparaît **avec ses valeurs** (décision : pas de reprise, pas encore de vraies données).
     Un plan peut aussi être lié à un lot (plan propre à un lot), proposé d'office dans ses remarques.
     Schéma 5, export version 5.

10. **Mise de côté** (décision du 25/10/2026) : bibliothèque de remarques types. Une version complète a
    été réalisée puis écartée, car elle alourdissait la saisie (une liste de plus dans la fiche, et des
    listes qui grossissent à chaque texte saisi) : contraire au principe directeur. Le propriétaire y
    reviendra peut-être sous une autre forme. Le travail est conservé dans la branche locale
    `etape-10-bibliotheque` (non envoyée sur GitHub). Attention : il y utilise la version 6 du schéma et
    de l'export, prise depuis par les contours ; à renuméroter s'il est repris.
11. **(fait)** Contours des locaux dessinés sur le plan (en proportion 0 à 1) ; à la pose d'une pastille,
    niveau et local (n° et nom) remplis automatiquement. Schéma 6, export version 6.

12. Mise à jour d'un plan sans perdre les remarques, en quatre morceaux (décisions du 26/10/2026) :
    - **12a (fait)** : déplacement d'une pastille (bouton « déplacer » de la fiche, puis toucher la
      nouvelle place ; pas de glisser-déposer, pour éviter les déplacements involontaires).
    - **12b (fait)** : remplacer le PDF d'un plan. L'ancienne version reçoit un **indice** (A, B…), reste
      consultable **en lecture seule avec les pastilles à la place qu'elles avaient** (positions
      mémorisées au remplacement), et peut être supprimée. Schéma 7, export version 7.

    - **12c (fait)** : au remplacement, question à chaque fois : « même cadrage » (rien ne bouge) ou
      « recaler par deux points » (deux repères touchés sur l'ancien puis sur le nouveau plan ; pastilles
      et contours recalés, après aperçu et confirmation).
    - **12d (fait)** : contours redessinables (déjà possible) ; liste des remarques qui changent de local
      après modification des contours, à confirmer avant enregistrement.

13. **(fait)** Plan annoté en PDF (action « PDF » d'un plan ou d'une ancienne version, fonction
    `exporterPlanAnnote`) : pastilles dessinées **dans le PDF d'origine** avec pdf-lib (validée le
    26/10/2026), donc vectoriel et net à l'impression. Seule la page du plan est gardée. Toutes les
    remarques, orange (ouverte) ou vert (levée), numéro noir en Helvetica gras (police standard du PDF,
    rien à embarquer), réduit s'il est trop long. Diamètre : 1 % du plus grand côté du plan, au moins
    5 mm (`PASTILLE_PDF_PROPORTION`, `PASTILLE_PDF_MIN`). La place en points PDF est donnée par pdf.js
    (`convertToPdfPoint`), ce qui tient compte de la rotation de la page et d'un cadre décalé ; le numéro
    tourne avec la page pour rester droit. Fichier « projet - plan - indice X - annoté AAAA-MM-JJ.pdf ».
    Limite : un PDF **chiffré** (protégé) est refusé avec un message.

À faire, dans cet ordre :
14. Rapports PDF, en deux morceaux (décisions du 26/10/2026) :
    - **14a (fait)** : rapport général (`produireRapport`), pdf-lib, pages **A4**, polices de la charte (un
      caractère inconnu des polices, émoji ou flèche par exemple → « ? », `texteLisible`). Page de garde :
      le **tiers supérieur** est réservé à l'image du projet (centrée, dans ses proportions ; vide sans
      image), les informations commencent en dessous ; projet,
      date, choix des remarques, nombres (ouvertes, levées), légende des pastilles, **entreprises
      concernées** (entreprise de chaque lot des remarques, avec son adresse ; sous-traitant d'un CE
      seulement s'il a des remarques ; nombre de remarques sans lot). Puis, pour chaque plan qui a des
      remarques choisies (par nom) : une page du plan entier, **toujours en A4 portrait** (titre et pied
      de page à l'endroit) ; un plan plus large que haut est **tourné d'un quart de tour vers la gauche**
      (son haut à gauche, on le lit en tournant la feuille vers la droite ; `dessinerVuePlan(…, 90)`, n°
      des pastilles tournés avec lui),
      **vectoriel** (page reprise avec `embedPage`, cadre et rotation lus par pdf.js), pastilles de
      `PASTILLE_RAPPORT` (4,5 mm) ; si pdf-lib ne peut pas lire le PDF (chiffré), le plan est mis en image.
      **Aspect des fiches** : titres en Dosis 600 avec le grand trait noir dessous (`--trait-separation`),
      page de garde en grille comme la fiche (étiquettes en pastille noire, texte blanc en Dosis 400,
      valeurs en Roboto Condensed), texte en Roboto Condensed 400 et 600, numéros des pastilles en Roboto
      Condensed 600, « statut · date » et pied de page en Dosis. Couleurs lues dans `charte.css`.
      Ensuite la liste des remarques du plan, une ligne par remarque : pastille, puis **deux colonnes
      alignées** : lieu en gras (local, sinon niveau) et chapitre (CE, sinon lot), chacune sur une
      moitié de la place (largeur réservée à droite = « ouverte · 00/00/0000 », pour que la colonne ne
      bouge pas), « statut · date » à droite, description, et selon le choix
      les **vignettes des photos annotées** (30 mm de haut). Photos « à la fin du rapport » : section
      « Photos », par remarque (pastille, n°, local) puis ses photos, deux par ligne. Pied de page :
      projet et date du rapport à gauche (coupés avant le logo), **logo RepeR au centre**
      (`LOGO_RAPPORT` = `icone-512.png`, 7 mm), « page X / N » à droite. Fichier « projet - rapport X AAAA-MM-JJ.pdf » (X = n° du rapport). Le plan annoté
      seul (étape 13) garde Helvetica.
    - **14b (fait)** : rapport **par local** (même fenêtre, « type » = par local ; mêmes filtres et
      mêmes choix de photos ; fichier « projet - rapport X par local AAAA-MM-JJ.pdf »). Après la page de
      garde, les locaux qui ont des remarques choisies, par niveau puis dans l'ordre de la liste
      (`sectionLocal`) : titre « niveau · n° · nom » avec le grand trait, puis pour chaque plan où le
      local a des remarques, le nom du plan et une **vue recadrée** (`zoneAutour`) sur son contour et ses
      pastilles (seulement sur les pastilles s'il n'a pas de contour sur ce plan), toujours vectorielle
      (`dessinerVuePlan`, `embedPage` limité à la zone). Le **contour n'est pas dessiné** (il sert
      seulement à cadrer) ; seules les pastilles du local. Air de 2 % et vue d'au moins 6 % du plus grand
      côté du plan (`AIR_VUE_LOCAL`, `TAILLE_VUE_LOCAL_MIN`). **Échelle commune à tous les locaux d'un
      même plan** (décision du 26/10/2026 : un WC doit paraître petit à côté d'une cuisine) :
      `echelleDesLocaux` = celle où le plus grand contour du plan (tous les contours, pas seulement ceux
      du rapport) tient dans la largeur de la page et `HAUTEUR_VUE_LOCAL` (110 mm), et jamais plus
      agrandi que 30 % du plan sur toute la largeur (`VUE_LOCAL_REFERENCE`). Puis la liste de ses
      remarques (chapitre seulement, le local étant dans le titre). **Chaque local commence sur une
      nouvelle page** : jamais deux locaux sur la même page ; un local ne déborde sur la suivante que si
      ses remarques l'imposent. Les remarques **sans local** viennent à la fin, plan par plan, comme dans
      le rapport général.
    - **Listes des remarques** (les deux rapports) : à la marge, rond de la couleur du statut puis le n°
      en Roboto Condensed 600 à la taille du chapitre (`ecrireNumero`) ; les pastilles numérotées restent
      sur les plans.
15. Note d'envoi du rapport aux entreprises concernées (celles dont l'adresse électronique est définie) :
    par défaut l'entreprise du lot seule, avec la possibilité d'ajouter les sous-traitants des CE.
    Limite : une page web ne peut pas envoyer un courriel elle-même ; piste à étudier : partage du PDF
    vers l'application de messagerie (Android), adresses et texte à coller, ou envoi par un serveur (V2).

16. **(fait, 18/12/2026)** Statut « màj plan » (turquoise) et statut en trois boutons dans la fiche ;
    poignée au milieu des côtés d'un contour ; vue local par double touche. Pas de changement de
    schéma ni de format d'export (le statut est une valeur de plus du même champ), mais une ancienne
    version de l'application afficherait une pastille « màj plan » sans couleur.

Plus tard (V2) : sauvegarde automatique dans le nuage ou sur le serveur du bureau (éventuellement via VPN),
synchronisation entre appareils, iPhone et iPad, renommage des projets et des plans, choix de la page
d'un PDF de plusieurs pages, mise en page du rapport aux couleurs AASA.
