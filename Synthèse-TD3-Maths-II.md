Nous nous sommes réunis le vendredi 14 décembre 2018 à 13h30.

Répartition des rôles : 
Rédacteur : Paul GARNODIER
Secrétaire : Ambre PAYAN
Coordinateur : Théo QUESSANDIER
Médiateur : Marc JACOB

La méthode de Gauss ne nous a pas posé de problème, mais la traduction en C a été un peu plus difficile. 
Le premier problème était de choisir un pivot, devions-nous prendre le plus grand ou la plus grande valeur absolue ? Après avoir fait ce choix, nous devions placer la ligne en première position pour ensuite faire l’échelonnement de manière systématique. Le problème est que cet échange avait ensuite une influence sur le calcul du déterminant lors de la remontée (multiplication par -1). La fonction gauss devait donc nous renvoyer le nombre d’échanges effectués lors de l’échelonnement. 
La deuxième difficulté était la traduction des opérations de l’échelonnement avec les indices des cases (par exemple traduire l2<-l1+l2 avec des boucles et des opérations sur chaque case la ligne). Mais quelques schémas nous ont permis de clarifier les choses.
Un autre problème venait des structures des matrices fournies que nous avons mis du temps à comprendre et donc à manipuler correctement.
Pour finir, le TD étant vendredi et ne sachant pas immédiatement que nous avions jusqu’à mardi soir pour le rendre, nous avons eu peu de temps pour faire ce challenge. Aussi, certains n’ont pas pu participer à l’intégralité de sa résolution, même si nous avons échangé et expliqué le programme final à chacun.