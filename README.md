# l2s4-projet-2024

Vous devez *forker* ce projet dans votre espace de travail Gitlab (bouton `Fork`) et vidéo sur le [portail](https://www.fil.univ-lille.fr/portail/index.php?dipl=L&sem=S4&ue=Projet&label=Documents)
Un unique fork doit être réalisé par équipe.

Une fois cela réalisé, supprimer ces premières lignes et remplissez les noms des membres de votre équipe.
N'oubliez pas d'ajouter les autres membres de votre équipe aux membres du projet, ainsi que votre enseignant·e (statut Maintainer).

# Autheur 

Nom : Hocine lhadj  Prénom : Mohamed Lamine


# Sujet 

[Le sujet 2024](https://www.fil.univ-lille.fr/~varre/portail/l2s4-projet/sujet2024.pdf)
## Commandes Compilation,affichage + symboles
- make clean
- make doc (pour produire la javadoc)
- make zombicide.jar (voir ci-dessous)
- make cls (pour produire les fichier .class)
- make (Produire la doc + le jar + execution de jar)
## Legende:
- ⚪ : Carrefour vide
- 🅙 : Carrefour qui contient des joueurs
- 🅩 : Sewer dans l'affichage du plateau de jeu
- 🕳️ : Sewer dans l'affichage du cellule
- 🚪 : Porte
-  🧟⁴ : Zombie avec son nombre de points de vie
-  🚶⁵ : Player avec son nombre de points de vie
-  🄷  : Hotel
-  ✙  : Pharmacy
# Livrables

## Livrable 1
On a choisi la conception du plateau de jeu en tableau 2D avec Chaque classe représentant un élément essentiel de ce jeu, depuis les cellules individuelles jusqu'aux bâtiments, rues et éléments interactifs tels que les portes et les égouts. La classe Cell fournit la base pour la représentation des cases du plateau, tandis que les classes Room, Pharmacy, Hotel, Street, Sewer, Building et Door permettent de structurer l'environnement en immeubles, rues, portes et éléments spéciaux comme les pharmacies et les égouts. La classe Board offre une représentation globale du plateau de jeu, permettant sa génération, son remplissage et son affichage, tandis que la classe Game orchestre le déroulement du jeu en utilisant ces éléments pour créer une expérience immersive et stratégique pour les joueurs. Cette approche orientée objet facilite la gestion de la complexité du jeu et offre un cadre flexible pour l'ajout de fonctionnalités supplémentaires et l'extension du gameplay.

### Atteinte des objectifs
Pour ce Premier livrable on a reussi :
- Coder L'algorithme de création aléatoire
- Modelisation de la ville et du plateau de jeu 
- Modelisation du plateau d'entraînement
### Difficultés restant à résoudre
Pour les difficultés restantes à résoudre, on a :
-La structure des objets Door mis dans chaque chambre afin que les acteurs sachent quel porte choisir pour se diriger vers une certaine direction connue. On ne sait pas comment on va les structurer, sous forme de liste de portes.
-Affichage des portes sur le terminal 

## Livrable 2
### Structure  Du projet:
Pour compiler toutes les classes :
javac -sourcepath src src/*.java -d classes
Pour éxecuter toutes les classes (il faut donner la longueur et la largeur en paramètres): 
java -classpath classes src.GameMain 10 10
### Atteinte des objectifs
On a réussi à placer les survivants de chaque rôle sur le carrefour principal et les zombies sur le plateau, mettre une carte dans le sac à dos de chaque survivant, afficher une représentation de la ville, déplacer tous les survivants vers la direction donnée en paramètre :up, down, left, right, et afficher le plateau après chaque déplacement,et l'affichage de l'emplacement des portes et leurs directions.
### Difficultés restant à résoudre
La méthode de déplacement nécessite quelques amélioration pour qu'elle puisse effectuer le déplacement de chaque joueur indépendant, l'affichage des equipments sur le plateau, et le déplacement aléatoire des zombies.
### Atteinte des objectifs
  - créer la ville d'entraînement,
  - placer un zombie (peu importe le type) sur chaque zone,
  - créer un survivant de chaque rôle sur le carrefour principal,
  - mettre une carte dans le sac à dos de chaque survivant,
  - mettre dans la main de chaque survivant une fiole,
  - afficher une représentation de la ville,
  - déplacer tous les survivants d'une case vers le nord
  - afficher sa représentation
### Difficultés restant à résoudre
  -Methods toString a corriger pour les acteurs pour afficher le contenu des sacs correctement
  -Randomization des placement de Zombie(Sortir Par egouts)
  -Classes tests restantes a creer(PlayerTest,MapTest)
  -choix de nombre de joueur au debut de jeu
  -Randomization des roles attribuer a chaques joueur
  
## Livrable 3
**make livrable3.jar**

### Atteinte des objectifs
On a atteint tout les objectifs 
- afficher l'état des survivants (nombre de points de vie, équipement(s) que chacun possède, etc.)
- placer une hache dans la main du second survivant
- placer une fiole dans la main du troisième survivant
- exécuter une action par survivant
### Difficultés restant à résoudre
 Deplacement des zombies

## Livrable 4
- make clean
- make doc (pour produire la javadoc)
- make zombicide.jar (voir ci-dessous)
- make cls (pour produire les fichier .class)
- make (Produire la doc + le jar + execution de jar)
### Atteinte des objectifs
- jeu fonctionel avec affichage
- les actions ,la boucle de jeu faite
### Difficultés restant à résoudre
-jeu non automatique, necessite toujours manipulation clavier
# Journal de bord

## Semaine 1
Apres discussion entre membre on a decider de commencer avec un prototype imparfait pour tester les representations possibles de nos premieres imperssions
### UML prtotype
Actuellement, nous avons conçu un prototype UML composé de 12 classes fondamentales. Chaque classe représente un élément du jeu, et nous avons mis en œuvre les méthodes principales pour chacune d'entre elles:

1-La classe Cell : représente une case du plateau avec des coordonnées (x, y). Jusqu'à maintenant la classe contient que les méthodes principales (getter and setter). 

2-La classe Room : c'est une classe qui hérite de cell et représente les pièces de chaque immeuble, elle contient des méthodes pour ouvrir et fermer les portes de la pièce, et une méthode "pickEquipment" pour choisir un équipement.

3-La classe Pharmacy : hérite de Pieces et représente la pharmacie. Actuelement la classe contient que la signature d'une méthode qui génère des médicaments chaque fois qu'un nouveau joueur entre dans la pharmacie.

4-La classe Hotel : c'est le continental et elle hérite de Pièces, pour le moment cette classe n'a pas des méthodes.

5-La classe Street : qui désigne les rues et hérite de Cell. Elle posséde de deux méthodes "ajoutEgout" qui sert à ajouter des égouts dans la rue et la méthode "hasEgout" qui vérifie l'existance d'une égout dans la rue ou non.

6-La classe Sewer : est la bouche d’égout par laquelle
les zombies sortiront, possédant des getter et des setter pour le nombre total de zombie et le nombre de zombie sortant, et une méthode "letZombiePass" pour permet à un certain nombre de zombies de sortir.

7-La classe Building : designe les immeubles du plateau carractérisés par une longueur et une largeur. Elle contient les méthodes principales getter and setter(getNbPiecesVer() qui retourne le nombre des pieces Verticales, getNbPiecesHor() pour les pieces horizontales, getHeight() et getWidth()).

8-La classe Door : représente une porte, elle contient des méthodes pour ouvrir et fermer cette porte "toOpen,toClose", une methode qui vérifie son état (ouvert ou fermée), une méthode "addPiece" qui ajoute dans une liste les pièces commune entre cette porte et la méthode "getAllPieces" qui renvoie cette liste des pièces.

9-La classe Board : c'est le plateau de jeu caractérisé par une longueur et une largeur avec son getter et setter, et des méthode "generate","generateStreets","fillWithBuildings", et "printBoard" pour générer le plateau et les rues, le remplir avec des immeubles et l'afficher, avec "getRandomInRange" qui génére la position de division.

10-La classe Game : c'est la classe où se déroule le jeu, elle contient pour le moment que les signatures de la méthode qui crée le plateau et la méthode permettant de jouer.

11-La classe TestBoardMain : c'est le main du plateau d’entraînement et elle crée un plateau de taille 5*5. 

12-La classe GameMain : c'est le main du plateau principale, elle crée un plateau à partir du longueur et largeur passées en paramètres. 

Cette semaine on a modélisé les UML nécéssaires, ainsi qu'on a coder les classes initiales avec ses méthodes : Cell, Building, Hotel, Pharmacy, Board...
## Semaine 2

On a modifier le UML pour certains classes et on a arriver à crée une méthode qui construit le plateau du jeu de manière aléatoire, le remplit avec des pièces et des rues, d'avoir un affichage basique pour le plateau, et on a modifié et corrigé les erreurs de quelques classes ainsi qu'on a ajouter les classes des testes nécéssaires.

## Semaine 3
On a corrigé la méthode "generate()" de Board pour qu'elle ne pose pas deux rues adjacent, on a ajouter l'affichage des egouts sur le plateau, on a créer les classes de teste pour Cell, Rue, Egout et Building et on a coder une méthode qui permet de poser des portes dans chaques pièces.

## Semaine 4
On a déplacer le code de la création du plateau vers Board ainsi qu'on a ajouter le main "GameMain", on a modifier le plateau pour qu'il soit remplit par des buildings au lieu des pièces, ainsi qu'on a ajouter building comme classe fille de cell, on a creér le plateau d'entrainement proposé dans le sujet de taille 5*5 "TestBoardMain", on a ajouter une méthode qui place aléatoirement la pharmacy et l'hotel sur le plateau et finalement on a ajouter le makeFile avec ses commandes après vérification que toutes les classes (java et teste) se compilent et s'exécutent sans problèmes. 


## Semaine 5
### Explication de l'UML


#### Pour les Zombies

Vu qu'on a 4 types de zombies mais la seule différence est leur point de vie et leurs dommages, on a décidé de créer une énumération des types qui permettra de changer leurs attributs selon leur type.

Enum ZombieType: Walker, Runner, Abomination, Strong

La classe Zombie représente les zombies. Elle a pour attributs le type, les points de vie et les points de dommages. Elle possède une méthode pour attaquer, pour se déplacer et pour choisir les attributs selon le type.


#### Pour les Armes:
de la meme logique que pour les zombies,on a creer une énumération pour changer leurs attributs selon le type



### Pour les Equipements:
Nous avons instauré une classe mère pour les équipements, avec des classes filles qui héritent de cette ses propriétés.  dans cette classe principale, la fonctionnalité déterminant l'équipement est utilisé ou non est définie.  

## Semaine 6
Nous avons introduit les classes 'Glasses','Key','Card','FirstAidKit','Zombie', et 'Weapon'.En complément , nous avons enrichi les classes 'Zombie' et 'Weapon' avec des méthodes 'setAttribut' permettant la mise à jour adaptive des attributs en fonction du type.Ces ajustements ont été également reflétés dans notre diagramme UML pour garantir une représentation cohérente et précise de notres système.

Les classes filles comprennent:

- Map : qui représente la carte  et affiche le tableau crée avec divers emplacements .

- FirstAidKit : Ajoutant des points de vie aux survivants.

- Key : un passpartout qui déverrouille certaines portes  en se basant sur la correspondance logique entre le numéro de la clé et le numéro du cadena associé à la porte.

- Glasses : les lunetttes qui permettent de visualiser le contenu des chambre adjacentes en utilisant la logique des position (x, y) des cellules voisines.

- HealingVial : une potion qui permet d'ajouter un point de vie au survivant.

## Semaine 7
On a décidé de représenter les roles des survivants par des interfaces, au lieu des classes, qui contiennent les méthodes particuliers de chaque role et qui permettent pour un survivant de possèder de plusieurs roles.
On a ajouter le code de la methode Effect pour toutes les classes filles de Equipment, chaque equipment avec son propre effet, ainsi qu'on a commencé à ajouter, les méthodes nécessaire pour prendre un équipment et le mettre dans la main de joueur, et à créer les classes de testes.
A compléter les codes de chaque rôle pour qu'ils puissent réaliser leurs fonctions respectives, et à afficher leurs coordonnées dans afficharge.
Placer les joueurs de différents rôles ainsi que les zombies sur la carte, et à afficher leurs coordonnées sur la carte. 
Ajouter des méthodes pour réaliser la recherche aléatoire d'équipement, etc. 
Créer des tests pour chaque classe publique. 
Établir des liens entre les portes ainsi qu'entre les pièces, et à afficher leur direction et leurs coordonnées dans afficharge. 
Modifier certaines erreurs dans le code et enrichir davantage de fonctionnalités.

## Semaine 8
Cette semaine, nous avons travaillé sur la classe GameMain en tentant de créer une version simplifiée d'un jeu selon les consignes. Nous avons ajouté des méthodes pour positionner les zombies et les joueurs sur les cases, ainsi que pour les déplacer. Nous avons également implémenté des méthodes pour initier les joueurs sur le carrefour principal et pour indiquer les directions vers lesquelles les portes mènent sur les cartes.


## Semaine 9
- Des modifications ont été apportées au fichier README.
- Des changements ont été apportés au Makefile par plusieurs auteurs.
- Des actions liées à l'attaque des zombies et à l'utilisation d'armes ont été ajoutées.
- Un changement de l'affichage du plateau du jeu est des symboles ont été ajoutées.

## Semaine 10
- Des corrections de documentation et d'UML ont été apportées.
- Des tests ont été séparés 
- Certaines ajustements à l'initialisation des joueurs et des tests d'armes ont été effectués.
- Des classes et des méthodes de génération de bruit ont été introduites 
- La modélisation du mouvement et les méthodes de préparation pour le mouvement des zombies 
- Des méthodes liées au tableau et des améliorations pour afficher le tableau ont été implémentées 

## Semaine 11
- Des méthodes pour tester l'action "attaquerZombie" ont été ajoutées par 
- Des corrections ont été apportées  à la fonction de propagation du son.
- Les actions concernant les équipements bruyants et la production de bruit ont été écrasées .
- L'interface "INoiseProducer" a été ajoutée pour gérer la génération de bruit.
- Des méthodes supplémentaires pour générer des niveaux et des coordonnées 
- Méthode d'affichage de la cellule actuelle du joueur est ses éléments a été ajouté.
- Des corrections et modification de plusieurs méthodes et des ajouts de code supplémentaires ont été réalisés.

## Semaine 12
- Des méthodes et des corrections liées aux statistiques des joueurs, aux rôles et aux diagrammes UML ont été ajoutées et mises à jour par .
- Les actions pour le mouvement des joueurs, l'attaque, l'ouverture des portes et d'autres actions ont été implémentées  
- Ajout de l'affichage des portes sur le plateau et les cellules.
- Des corrections au Makefile et la suppression de certains fichiers de classe ont été effectuées
