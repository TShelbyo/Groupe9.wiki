## Exercice challenge tp1 

N = 10

DEBUT

 int : t[N] <- {-1,2,5,-1,-1,1,6,-1,2,-1}
 int : nTab[N]
 int : i,j,k

 j <- 0

 POUR i allant de 0 à N-1
  SI t[i] != -1
   nTab[j] <- t[i]
   j++
  FIN SI
 FIN POUR

 POUR k allant de j+1 à N-1
  nTab[k] == -1
 FIN POUR

 POUR k allant de 0 à N-1
  AFFICHE nTab[k]
 FIN POUR

FIN



   







