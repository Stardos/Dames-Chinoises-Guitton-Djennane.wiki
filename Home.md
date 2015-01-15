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
  
2. int Masque[17][25] : 

    Tableau de dimension 2, représentant le plateau de jeu. Ce tableau contient des : 
    * 0 si ça ne fait pas partie de plateau de jeu.
    * 1 si c'est un case vide du plateau.

3. char Plateau_graph[34][50] : 

    Tableau de dimension 2, représentant le plateau de jeu tel qu'il sera affiché aux joueurs. Ce tableau contient des : 
    * Une représentation du Masque sur ses lignes paires : 
        + Si le Masque[ i ][ j ] = 0, alors Plateau_Graph [ 2i ][ 2j -1 ] = ' ' et Plateau_Graph [ 2i ][ 2j ] = '-'.
        + Si le Masque[ i ][ j ] = 1, alors Plateau_Graph [ 2i ][ 2j -1 ] = ' ' et Plateau_Graph [ 2i ][ 2j ] = 'O'.
    * Sur les lignes impaires :
        + Si Plateau_Graph [ i-1 ][ j-1 ] ='O' et Plateau_Graph [ i+1 ][ j+1 ] ='O', alors Plateau_Graph [ i ][ j ] ='\\'.
        + Si Plateau_Graph [ i-1 ][ j+1 ] ='O' et Plateau_Graph [ i+1 ][ j-1 ] ='O', alors Plateau_Graph [ i ][ j ] ='/'.
    * Si on a un pion : 
        + On a Plateau_Graph [ i ][ j ] = la lettre de sa couleur.

_**Fonctions**_ : 

### _Pions :_

### _IA :_

### _main :_



