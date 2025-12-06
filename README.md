# Analyse d'une phrase en pseudocode

Ce projet contient un algorithme en pseudocode qui lit une phrase caractère par caractère (terminée par un point) et calcule :
- La longueur de la phrase (nombre de caractères)
- Le nombre de mots (séparés par un seul espace)
- Le nombre de voyelles (a, e, i, o, u, y en majuscule et minuscule)

## Algorithme (pseudocode)

ALGORITHM analysePhrase
VAR 
//initialisation des variables
//str est le texte entré
str :string 
//longueur est la longueur du texte
longueur :=0 
//nbrMots est le nombre de mots dans le texte
nbrMots :=0 
//nbrVoyelles est le nbr de voyelle dans le texte
nbrVoyelles :=0 
// l'incrementeur
i:integer=0

BEGIN
read phrase
    //test pour savoir si le phrases se termine par le .
    while (str [ i ] <> ".") DO
        longueur++;
        IF str [ i ]= 'a' OR str [ i ] = 'e' OR str [ i ] = 'i' OR str [ i ] = 'o' OR str [ i ] = 'u' OR str [ i ]= 'y'
        OR str [ i ] = 'A' OR str [ i ] = 'E' OR str [ i ] = 'I' OR str [ i ] = 'O' OR str [ i ] = 'U' OR str [ i ] = 'Y' 
        THEN
        //incrementation nombre voyelles
        nbrVoyelles++;
        END_IF

        IF (str [ i ]=' ') then 
        //incrementation nombre mots si y'a un vide
        nbrMots++ 
        END_IF
        i++;
        END_WHILE
        IF nbrMots=0 
        then nbrMots =0
        else nbrMots++ ;
        END_IF

        PRINT "la longueur est de ", longueur
        PRINT "le nombre de mots est de " nbrMots
        PRINT "le nombre de voyelles est de " nbrVoyelles


END
