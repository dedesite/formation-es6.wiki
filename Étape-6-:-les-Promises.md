Un des aspects les plus difficile quand l'on programme en Javascript et la nature _asynchrone_ du langage.

Avoir une _callback_ pour un event jQuery ça reste gérable mais quand on doit chaîner des appels à des fonctions asynchrones (ex : récupérer une donnée, puis en récupérer une autre ou la modifier et renvoyer une requête), là ça devient tout de suite compliqué.

Pareil, quand on doit attendre le retour de plusieurs fonction asynchrones, comment gérer cela proprement ? Tester dans chaque retour qu'on a bien toutes les valeurs.

Heureusement, les `Promises` sont la pour nous simplifier la vie et tienne bien leur promesses ! _Désolé j'ai pas pu m'en empêcher..._

Au prix d'un coût de compréhension et de mise en place qui peut être important, vous bénéficiez par la suite d'API asynchrones beaucoup plus claires et faciles à utiliser.

Cette façon de faire devient un standard et est de plus en plus massivement adoptée par les différents frameworks javascript.

Encore une fois, vous trouverez tout ce que vous devez savoir sur les `Promises` dans [ce chapitre](http://exploringjs.com/es6/ch_promises.html).

## Exercice

Commitez votre travail sur le spread/rest operator et le destructuring et mettez vous sur la branche `step-6-promises`.

