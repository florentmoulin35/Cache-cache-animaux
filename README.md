# Les jeux de Louis

Une petite application de jeux pour les enfants de 4 ans, sans lecture : tout est guidé par la voix et les sons. Un menu à grosses images permet de passer d'un jeu à l'autre (🏠 revient toujours en arrière).

## Super Araignée

- Un super-héros araignée (dessin original) lance sa toile sur des méchants rigolos : Robot Grognon, Lézard Chapardeur, Fantôme Farceur, Pieuvre Pirate. Ils sont emballés puis s'envolent avec un ballon, sans aucune violence.
- **3 modes** (1, 2 ou 3 étoiles) : Facile, Moyen (les méchants vont plus vite, un gentil petit chat à ne pas attraper), Difficile (encore plus vite, deux méchants à la fois).
- **3 niveaux** dans chaque mode : les fenêtres, le ciel, puis le grand méchant Docteur Orage qui devient un nuage gentil avec un arc-en-ciel.
- Le bouton 👀 montre tous les personnages. Le jeu est dans `araignee/index.html` et reprend le prénom et le réglage du son du menu.

## Le petit puzzle

- **3 tailles** : 4, 6 ou 9 grosses pièces à faire glisser du doigt sur le modèle (l'animal est dessiné en transparence).
- Une pièce lâchée près de sa place s'y accroche ; ailleurs, elle revient doucement. Si l'enfant hésite, une pièce et sa place clignotent.
- À la fin, l'animal entier apparaît et danse, et la voix dit son nom.

## Compter les bébés

- La voix demande « Combien de poussins ? » (ou de chatons, chiots, lapereaux…). L'enfant touche la main qui montre le bon nombre de doigts ; le chiffre est écrit dessous.
- **2 niveaux** : jusqu'à 5 (une main), puis jusqu'à 10 (deux mains).
- Toucher les bébés les compte à voix haute avec un petit numéro. Après une erreur, la voix propose de compter ensemble. Le bouton 👂 répète la question.
- 5 questions par partie, une étoile à la fin.

## Memory des animaux

- **4 tailles de jeu** : 6, 8, 12 et 16 cartes, choisies par de gros boutons qui montrent le nombre de cartes.
- Au début, les animaux sont montrés quelques secondes (« Regarde bien les animaux… »), puis retournés.
- La voix dit le nom de chaque animal retourné. Deux cartes pareilles restent visibles avec un cadre doré ; sinon elles se retournent gentiment.
- Chaque partie gagnée donne une étoile, affichée sous le bouton du jeu (jusqu'à 3).
- Les animaux viennent des mondes du cache-cache ; ceux des océans n'apparaissent qu'une fois le monde secret ouvert.

## Cache-cache animaux

- **4 mondes** : la neige, la forêt, la jungle et le désert. Dans chaque monde, 5 animaux sont cachés sous 8 objets. L'enfant touche un objet pour le soulever.
- **Album** : chaque animal trouvé donne une carte à collectionner. Quand les 5 animaux d'un monde sont trouvés, l'enfant gagne la carte spéciale de ce monde.
- **Monde secret** : les 4 cartes spéciales ouvrent le monde des océans.
- **Aucun échec possible** : si l'enfant cherche longtemps, un objet bouge pour l'aider.
- **Animations spéciales** : une fête à la fin de chaque monde (« Bravo Louis ! Tu as terminé le monde des neiges ! »), une animation d'ouverture du monde des océans, et une grande fin avec trophée et feux d'artifice.
- **Prénom et voix** : réglables dans l'espace parents (⚙️). La voix vient de l'appareil ; le jeu choisit automatiquement la voix française la plus naturelle disponible.
- La progression est enregistrée dans le navigateur (localStorage). L'espace parents (⚙️) permet de tout effacer.

## Jouer

En ligne : https://florentmoulin35.github.io/Cache-cache-animaux/ (ou ouvrir `index.html` dans un navigateur). Astuce : « Ajouter à l'écran d'accueil » pour l'ouvrir en plein écran.

Un seul fichier, aucune dépendance (police Grandstander via Google Fonts, voix via la synthèse vocale du navigateur).
