# Le jeux des dames chinoises 
***

## **Etat du projet :**

### _Affichage :_
_**Structures**_ : 

1. int Plateau[17][25]: 

    Tableau de dimension 2, représentant le plateau de jeu et les pions. Ce tableau contient des : 
    * 0 si ça ne fait pas partie de plateau de jeu.
    * 1 si c'est un case vide du plateau.
    * 2 si c'est un case avec un pion du plateau.
  
2. int masque[17][25] : 

    Tableau de dimension 2, représentant le plateau de jeu. Ce tableau contient des : 
    * 0 si ça ne fait pas partie de plateau de jeu.
    * 1 si c'est un case vide du plateau.

3. char Plateau_graph[34][50] : 

    Tableau de dimension 2, représentant le plateau de jeu tel qu'il sera affiché aux joueurs. Ce tableau contient des : 
    * Une représentation du Masque sur ses lignes paires : 
        + Si le masque[ i ][ j ] = 0, alors Plateau_Graph [ 2i ][ 2j -1 ] = ' ' et Plateau_Graph [ 2i ][ 2j ] = '-'.
        + Si le masque[ i ][ j ] = 1, alors Plateau_Graph [ 2i ][ 2j -1 ] = ' ' et Plateau_Graph [ 2i ][ 2j ] = 'O'.
    * Sur les lignes impaires :
        + Si Plateau_Graph [ i-1 ][ j-1 ] ='O' et Plateau_Graph [ i+1 ][ j+1 ] ='O', alors Plateau_Graph [ i ][ j ] ='\\'.
        + Si Plateau_Graph [ i-1 ][ j+1 ] ='O' et Plateau_Graph [ i+1 ][ j-1 ] ='O', alors Plateau_Graph [ i ][ j ] ='/'.
    * Si on a un pion : 
        + On a Plateau_Graph [ i ][ j ] = la lettre de sa couleur.

_**Fonctions**_ : 

* void create_plateau() : 
    + On part de Plateau[17][24], dont on a initialisé le premier quart.
    + On duplique ce quart par symétrie par rapport à la colonne du milieu.
    + On duplique notre moitié supérieur par symétrie par rapport à la ligne du milieu.

* void init_masque() : 
    + Au tout début de la partie on créer le masque en recopiant le tableau Plateau[][] (sur lequel aucun pion n'a encore été placé).

* void initialisation_plateau() : 
    + On initialise le Plateau_graph avec des espaces : ' '.

* create_affich() : 
    + On remplie notre tableau Plateau_graph à partir du masque[][].
    + On commence par remplir les lignes paires (sous les conditions vu dans la définition de la structure).
    + On remplie ensuite les lignes impaires (idem).

* plateau_en_cours( Groupe_pions nom) : 
    + Prend en paramètre un groupe de pion.
    + Pour les 10 pions on les places sur le Plateau (on met un 2 à leur position).
    + Pour les 10 pions on les places sur le Plateau_graph (on met la lettre de la couleur : nom.couleur). 

* init_pion_plateau( int n) : 
    + On met tous les pions sur Plateau et Palteau_graph. (Seulement fait au début d'une partie).

* void affiche( int n, Handle h, WORD wOldColorAttrs) : 
    + On parcours l'ensemble du plateau graphique.
    + On regarde pour l'ensemble des groupes : 
        - Si la case contient un pion d'un jour ( Plateau_graph[L][C] == Groupe[i].couleur ).
        - On mémorise la couleur ( color = affichage_couleur[i]), tableau qui contient toutes les couleurs selon le numéro du groupe qui est l'indice i ).
        - On mémorise l'indice du groupe ( groupe = i ).
    + Si on a rencontré un pion, on cherche le numéro de ce pion, puis on remplace la lettre par le numéro du pion, dans la couleur sauvegardée.
    + Sinon on affiche la case normalement.

### _Pions :_

_**Structures**_ : 

* typedef struct pion : 
    + Structure qui contient les coordonnées d'un pion, d'une case etc... {x,y};

* typedef struct Groupe_pions
    + Structure qui permet de regrouper l'ensemble des pions d'une même couleur.
        - char couleur : une lettre permettant de donner la couleur au groupe.
        - pion pos_pions[ 10 ] : Tableau qui stocke les coordonnées des 10 pions de même couleur.
        - pion label[ 2 ][ 10 ] : On stocke les coordonnées des deux branches dans lequels les pions sont autorisé à circuler.
        - pion coup_possible[ 10 ][ 6 ] : A chaque tour un joueur possède un ensemble au miximum de 6 coup pour chacun de ses 10 pions, que l'on stocke ici.
        - pion sommet : On mémorise les coordonnées du sommet de la branche que doit atteindre ce groupe.

* pion label[ 6 ][ 10 ] : 
    + Tableau à 2 dimensions, ou l'on stockes les coordonnées des 6 branches:
        - On part du sommet, on passe à la ligne suivante et on lit de gauche à droite, et ainsi de suite)..



* Groupe_pions Groupe[ 6 ] : 
    + Contient l'ensemble des groupe de pions dans une partie : 
        - Les indices allant de 0 à 2 sont ceux du joueur 1, et ceux allant de 3 à 5 sont ceux du joueur 2.
        - On notera que une couleur est associé à une autre, en effet deux couleurs sont complémentaires sur le plateau de jeu, disons que le joueur 1 à des pion rouge et bien ils devront allez dans la branche des pions verts du joueur 2.
        - Pour cette raison les couples sont fait de la facçon suivante si l'indice est i pour un joueur le groupe complémentaire aura l'indice i-5.

* char couleur[ 6 ] : 
    + Dans ce tableau on va retrouver les 6 couleurs possibles pour un pion ( il s'agit d'un caractère qui permet de différencier les différents groupe de pion sur le Plateau_graph).
    + Ici encore on a aura les 3 premiers indices pour le joueur 1 et les 3 autres pour le joueur 2 (avec toujours la relation de couleur complémentaire, traduite par les indices : i et i-5).

_**Fonctions**_ : 

* pion saut(pion dep, pion obstacle) : 
    + Prend en argument le pion à déplacer, et la position du pion par dessus lequel on saute.
    + On retourne la position de la case où le pion arrive après ce saut.

* pion Deplacement_test( pion pos_pion, pion dir) : 
    + Prend en argument la pion à déplacer et la case que l'on test.
    + Si la case testée est vide, alors on aura que Plateau[ dir.y ][ dir.x ] == 1, à ce moment là on retourne les coordonées de la case testée (ce qui signifie que l'on pourra déplacer le pion ici).
    + Si ce n'est pas le cas c'est que la case est occupée par un pion (Plateau[ dir.y ][ dir.x ] == 2) :
        - Dans ce cas on fait un saut par dessus la case occupée.
        - On vérifie que les coordonnées retournée par saut(), sont dans le plateau de jeu.
        - On regarde si la case est vide : 
            1. Si oui alors on retourne les coordonneées de la case.
            2. Sinon, on retourne les coordonnées {0,0} (qui représenteront dans un tableau de coup_possible de qu'il n'y a pas de coup).

* int test_branche(pion coord, int num_groupe) : 
    + Cette fonction permet de savoir si un coup est dans une branche interdite ou non.
    + Pour qu'un coup soit valide, il faut que le pion ne se trouve pas dans une branche qui lui est interdite.
    + Prend en argument la coordonnée à tester, et le numéro du groupe de pions .
    + On parcours parcours toutes les branches, hors mis celle autorisée :
        - On ne regardera que les 7 dernières coordonnées de chaque branches (les seuls où les pions peuvent se rendre en un déplacement).
        - Donc on parcours les 7 premières colonnes de chaque lignes du label[][].
        - Et on ne s'intéresse pas au lignes num_groupe et 5-num_groupe, les deux branches autorisées.
    + Et on s'arrête :
        - Si la case testée correspond : on retourne 1.
        - Si la case ne trouve aucune correspondance : on retourne 0.

* void coup_possible_pion (int i, int k ) :
    + Fonction qui va servir à déterminer et stocker l'ensemble des coup que peux jouer un pion.
    + Prend en arguments i: le groupe auquel appartient le pion et k le pion auquel on s'intéresse.
    + On commence par effacer le tableau de coup du pion, en l'initialisation au coup nul : Groupe[ i ].coup_possible[ k ][ ] == null.
    + On test les 6 directions possible pour un pion, avec la fonction Deplacement_test() vue plus haut.
    + A chaque direction on stocke les coordonnées de retour dans le tableau de coup_possible.
    + On regarde si la case testée est dans une branche interdite : 
        - Si c'est le cas alors on met ce coup à nul.
    + On a la fin de cette fonction, pour le pion entré son tableau de coup possible rempli avec les coordonnées jouable est des cases à coordonnées nulles.

* void Tri_coups (int i, int k) : 
    + Cette fonction va permettre de mettre toutes les case qui sont à nulle à la fin du tableau, et les coordonnées jouables au début.
    + On fait un tri par echange (si les coordonnées sont nulles on remonte la case).

* void jouer (int i, int k, pion arri) : 
    + Cette fonction permet de jouer un coup.
    + Elle prend en arguments i : le numéro du groupe, k : le numéro du pion, et les coordonnées de la case où l'on doit mettre le pion.
    + On commence par mettre à jour le Plateau[][] :
        - on met à 2 la nouvelle case occupée : Plateau[arri.y][arri.x] = 2.
        - on met à 1 l'ancienne case du pion : Plateau[Groupe[i].pos_pions[k].y][Groupe[i].pos_pions[k].x] = 1
    + On met à jour le Plateau_graph[][] :
        - on met le caractère de la couleur du pion dans la nouvelle case : Plateau_graph[2*arri.y][2*arri.x] = Groupe[i].couleur .
        - on met 'O' dans l'ancienne case du pion : Plateau_graph[2*Groupe[i].pos_pions[k].y][2*Groupe[i].pos_pions[k].x] = 'O' .
    + On met met les nouvelles coordonnées du pion.
 
* int Deplacement (char coul, int num_pion) :
    + Dans cette fonction on a le déroulement d'un tour de jeu pour un joueur réel.
    + Le joueur aura au préalable donnée une couleur (un caractère), et le pion à jouer.
    + La fonction prend donc en argument ces deux éléments.
    + On commence par retrouver l'indice du groupe, grâce à la couleur : 
        - Si le caractère n'est pas correcte on retourne 0;
        - Si le caractère est retrouvé, alors on stocke l'indice du groupe, dans num_groupe.
    + Ensuite on initialise le tableau de coup_possible du pion (entré en paramètre).
    + On tri ce tableau avec Tri_coups().
    + [EN ATTENTE DE LA VERSION FINALE].
    + Si il n'y a aucun coup possible pour un pion on retourne 0;
    + [EN ATTENTE DE LA VERSION FINALE].
    + On joue le coup que le joueur choisit avec la fonction jouer.
    + On retourne 1 si tout c'est bien passé.

* void init_pions_label(int num_couleur) : 
    + Pour un groupe de pion.
    + On initialise les positions des 10 pions, et les 10 coordonnées des deux branches autorisées.

* void init_groupes (int n) : 
    + Prend comme argument n, le nombre de couleur par joueur.
    + On initialise la couleur du groupe i (i allant de 0 à n-1).
    + On intialise ses labels.
    + Et on initialise le sommet à atteindre.
    + On fait pareil pour le groupe complémentaire du joueur 2 ( groupe 5-i).


### _IA :_

### _main :_



