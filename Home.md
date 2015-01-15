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

### _IA :_

### _main :_



