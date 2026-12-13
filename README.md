# 420-SF3-RE Session Automne 2026 - Examen Final - Partie Pratique

## Contexte
On vous demande d'implémenter un petit éditeur qui va dessiner des QGraphicsItems sur une scène à partir d'un fichier ou de contrôles.


## Contraintes
- Vous choisissez la classe parente à utiliser, il est recommandé d'utiliser un ``QMainWindow``
- L'application doit être implémentée dans le module ``editeur_scene.py``
- Les IAs et le "full line completion" sont formellement interdits et considérés comme du plagiat
  - Dans PyCharm, sous ``Settings > Editor > General > Inline Completion``, assurez-vous que toutes les suggestions de complétion sont désactivées
    - ``Enable local Full Line completion suggestions``
    - ``Enable cloud completion suggestions``

    ![completion](completion.png)
- Vous pouvez utiliser les dispositions (layouts) de votre choix
- Le nom de la classe principale doit être ``EditeurScene``
- Doit absolument utiliser la bibliothèque PySide6 et les built-ins de Python
  - Aucune bibliothèque externe
- Seuls les ordinateurs du cégep peuvent être utilisés
- Vous avez droit à:
  - Github
  - Les notes de cours sur LEA
  - python.org
  - documentation officielle de PySide6 [PySide6](https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/index.html)


## Pro Tips
- Commencer par les éléments qui vous semblent plus faciles
- Les éléments graphiques demandés ont tous été démontrés en exemple
  - Il est donc recommandé d'avoir une deuxième fenêtre de PyCharm avec le dépôt du cours
    - Git: https://github.com/plducharme/420-SF3-RE-A26.git


## Requis principaux (40 pts)
- Toutes les images nécessaires sont dans le répertoire ``images``
- Implémenter une classe ``EditeurScene`` dans le module ``editeur_scene.py``
- La fenêtre de l'application doit s'appeler ``Examen 2026``
- La fenêtre doit utiliser l'icône ``graphiques.png``
- Ajouter un menu ``Fichier``
  - Ajouter un item au menu ``Ouvrir`` qui utilise l'icône ``dossier.png``
    - Doit ouvrir une fenêtre permettant d'ouvrir un fichier ``.json``
      - Le répertoire par défaut doit être ``data``
      - Cette fenêtre doit s'appeler ``Charger une scène``
      - Voir la section ``Import de la scène`` plus bas pour l'import des QGraphicsItem
      - L'annulation de la sélection ne doit pas causer d'erreur
  - Ajouter un item ``Effacer la scène`` utilisant l'icône ``effacer.png`` et le raccourci clavier ``Ctrl+E``
    - Doit retirer tous les items de la scène
    - Doit afficher le message temporaire ``Scène effacée`` pendant 2 secondes dans la barre de statut
    - Doit remettre le message permanent à ``Aucun fichier chargé``
  - Ajouter un séparateur
  - Ajouter un item ``Quitter`` utilisant le raccourci clavier ``Ctrl+Q``
- Ajouter un menu ``Aide``
  - Ajouter un item ``À propos`` utilisant l'icône ``apropos.png``
    - Ceci doit ouvrir une fenêtre modale du type "QMessageBox about"
      - Cette fenêtre doit afficher votre nom et la session (``Automne 2026``) sur la ligne suivante
- Ajouter une barre d'outils avec les boutons pour ``Ouvrir``, ``Effacer la scène`` et ``À propos``
- Ajouter un widget permettant d'afficher des QGraphics
  - Doit être de grandeur 700 x 500
  - Doit utiliser un fond gris pâle (``lightGray``)
- Sur une ligne plus bas de la disposition
  - Ajouter un ``QComboBox`` contenant les items ``Texte`` et ``Rectangle``
  - Ajouter sur la même ligne un bouton ``Ajouter``
    - Cliquer sur le bouton permettra d'ajouter l'item sélectionné dans la liste
      - Si ``Texte`` est sélectionné
        - Ajouter un texte ``Bonne fin de session!`` à la scène
          - Coordonnées (100, 50)
          - Couleur **bleue**
      - Si ``Rectangle`` est sélectionné
        - Ajouter un rectangle à contour **rouge** et sans remplissage
          - Coordonnées (400, 300)
          - Grandeur (120, 60)
- Sur une autre ligne dans la disposition
  - Ajouter un QLineEdit de largeur maximum de 400
  - Ajouter un QLabel avec un texte vide
  - Connecter directement le signal ``textEdited`` au QLabel
- Ajouter une barre de statut
  - Doit avoir un message normal ``Prêt``
  - Un emplacement pour un message permanent avec le texte ``Aucun fichier chargé``


## Import de la scène (10 pts)
- Il y a un fichier ``scene.json`` dans le répertoire ``data``
- Lors de l'ouverture du fichier
  - Ajouter à la scène **tous** les items contenus dans le fichier
    - Seulement les deux types présents dans le fichier sont possibles
    - Un rectangle contient les valeurs pour
      - coordonnées sur la scène
      - dimensions (grandeurs)
      - couleur RGB de remplissage
    - Une ligne contient les valeurs pour
      - point de départ et point d'arrivée
      - épaisseur du trait
      - couleur RGB du trait
- Une fois les items ajoutés à la scène
  - Afficher le message temporaire ``Scène importée`` pendant 3 secondes dans la barre de statut
  - Changer le message permanent de la barre de statut pour le chemin du fichier chargé


## Barème et correction

### Répartition des requis principaux (40 pts)

| Élément                                                                                          | Points |
|--------------------------------------------------------------------------------------------------|:------:|
| Classe ``EditeurScene`` dans ``editeur_scene.py``, titre ``Examen 2026`` et icône de la fenêtre  |   2    |
| Menu ``Fichier`` : item ``Ouvrir`` avec son icône                                                |   2    |
| Fenêtre d'ouverture : titre, répertoire ``data`` et filtre ``.json``                             |   3    |
| Annulation de la sélection sans erreur                                                           |   2    |
| Item ``Effacer la scène`` : icône, raccourci, scène vidée, message temporaire et permanent       |   4    |
| Séparateur et item ``Quitter`` avec ``Ctrl+Q``                                                  |   2    |
| Menu ``Aide`` : item ``À propos`` avec son icône et ``QMessageBox`` about (nom et session)       |   3    |
| Barre d'outils avec ``Ouvrir``, ``Effacer la scène`` et ``À propos``                             |   2    |
| Vue graphique de 700 x 500 avec fond gris pâle                                                   |   4    |
| ``QComboBox`` (``Texte``, ``Rectangle``) et bouton ``Ajouter`` sur la même ligne                 |   2    |
| Ajout du texte : contenu, coordonnées et couleur bleue                                           |   3    |
| Ajout du rectangle : coordonnées, grandeur, contour rouge et sans remplissage                    |   3    |
| ``QLineEdit`` (largeur max. 400), ``QLabel`` vide et connexion directe de ``textEdited``         |   4    |
| Barre de statut : message normal ``Prêt`` et message permanent ``Aucun fichier chargé``          |   4    |
| **Total**                                                                                        | **40** |

### Qualité du code
- Vous devez respecter les PEP-008
  - Si vous avez des problèmes avec l'apparition des *weak warnings*, me le signifier durant l'examen
- Vous êtes jugés sur la beauté du code
  - nom des variables, méthodes, etc
  - commentaires
  - structure du code