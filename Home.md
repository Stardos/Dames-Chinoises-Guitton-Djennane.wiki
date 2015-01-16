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

* pion Deplacement_test( pion pos_pion, pion dir) : 

* int test_branche(pion coord, int num_groupe) : 

* void coup_possible_pion (int i, int k ) : 

* void Tri_coups (int i, int k) : 

* void jouer (int i, int k, pion arri) : 

* int Deplacement (char coul, int num_pion) :

* void init_pions_label(int num_couleur) : 

* void init_groupes (int n) : 


### _IA :_

### _main :_



