Un des aspects les plus difficile quand l'on programme en Javascript et la nature _asynchrone_ du langage.

Avoir une _callback_ pour un event jQuery ça reste gérable mais quand on doit chaîner des appels à des fonctions asynchrones (ex : récupérer une donnée, puis en récupérer une autre ou la modifier et renvoyer une requête), là ça devient tout de suite compliqué.

Pareil, quand on doit attendre le retour de plusieurs fonction asynchrones, comment gérer cela proprement ? Tester dans chaque retour qu'on a bien toutes les valeurs.

Heureusement, les `Promises` sont la pour nous simplifier la vie et tienne bien leur promesses ! _Désolé j'ai pas pu m'en empêcher..._

Au prix d'un coût de compréhension et de mise en place qui peut être important, vous bénéficiez par la suite d'API asynchrones beaucoup plus claires et faciles à utiliser.

Cette façon de faire devient un standard et est de plus en plus massivement adoptée par les différents frameworks javascript.

Encore une fois, vous trouverez tout ce que vous devez savoir sur les `Promises` dans [ce chapitre](http://exploringjs.com/es6/ch_promises.html).

## Exercice

Commitez votre travail sur le spread/rest operator et le destructuring et mettez vous sur la branche `step-6-promises`.

Comme d'habitude, assurez vous que tous les tests jasmine passent bien avant de commencer à travailler.

Cet exercice est plus complexe que les précédents et nécessitera une modification de `src/promise.js` ainsi que de `spec/promise-spec.js` car nous allons modifier la signature des fonctions.

Si vous n'êtes pas à l'aise avec la notion de `Promise`, je vous invite vivement à lire le chapitre (ou une partie du moins) proposé plus haut.

Il va falloir modifier toutes les fonctions de `src/promise.js` pour qu'elles renvoient des `Promise` au lieu de prendre une callback en paramètre.

Il vous faudra aussi modifier les tests en faisant bien attention de renvoyer aussi un `Promise` à la place de [prendre la fonction `done` en paramètre](https://jasmine.github.io/2.8/introduction.html#section-Using_callbacks). La documentation jasmine [explique bien cela](https://jasmine.github.io/2.8/introduction.html#section-Using_promises)

Quelques indices : 
* Je conseillerai de modifier la fonction `asyncFunc` pour qu'elle renvoit une `Promise` qui se `reject` si `err` est défini et qui se `resolve` sinon.
* Il n'est pas nécessaire de toucher aux fonctions `getCreators` et `getLanguages`
* Évitez les _nested promises_ dans `getAsyncLanguageCreator` mais préférer chainer les promises. Lire [ce paragraphe](http://exploringjs.com/es6/ch_promises.html#_mistake-nesting-promises) à ce propos.
* Toujours dans `getAsyncLanguageCreator` si vous voulez renvoyer une erreur à un moment (par exemple parce que le langage ou le créateur n'est pas trouvé), vous pouvez faire `return Promise.reject("Unknow language")` ou alors lancer une exception qui déclenchera le `catch` de la Promise.
* Utilisez `Promise.all` pour `getAllData`
* Veillez bien à ne pas oublier le `return` dans les fonctions, sinon rien ne marchera.

Quand vos tests jasmine (modifiés) passent, c'est que c'est tout bon !

Vous pouvez passer à l'exercice suivant.