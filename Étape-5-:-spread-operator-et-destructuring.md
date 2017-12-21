Un des ajouts sans doute les plus perturbant d'ES6 est la fonctionnalité de _destructuring_ qui permet de récupérer les éléments d'un tableau ou d'un objet _literal_ pour le mettre directement dans des variables que l'on initialise.

C'est très pratique quand on passe un objet "valise" contenant plusieurs options en paramètre d'une fonction, car on peut déterminer des valeurs par défaut si l'option n'est pas présente.

Le _spread operator_ `...` est quand à lui utilisé pour transformer un `Iterable` (dont les `Array`) en un ensemble d'argument pour un appel de fonction ou en élément d'un `Array`. Plus d'info sur cet opérateur [dans ce chapitre](http://exploringjs.com/es6/ch_parameter-handling.html#sec_spread-operator).

Il existe aussi le _rest operator_ (qui a la même syntaxe que le rest operator `...`) qui permet à l'inverse de récupérer les éléments restants d'un `Iterable` dans un tableau. Il s'utilise notamment pour récupérer l'ensemble des paramètres restants passés à une fonction. Vous pouvez avoir des information dessus [dans ce chapitre](http://exploringjs.com/es6/ch_parameter-handling.html#sec_rest-parameters) et [dans celui-ci](http://exploringjs.com/es6/ch_destructuring.html#sec_rest-operator).

Pour tout savoir sur le _destructuring_ veuillez vous référez à  [ce chapitre](http://exploringjs.com/es6/ch_destructuring.html).

## Exercice

Commiter votre travail sur les `Array` et mettez vous sur la branche `step-5-spread-operator`.

Encore une fois, passez les tests jasmine et assurez vous que tout va bien.

Modifier ensuite `src/spread-operator.js` afin de tirer parti au maximum des fonctionnalités de _destructuring_, du _rest operator_ et du _spread operator_. Vous devrez aussi définir [les valeurs par défaut pour les paramètres de fonction](http://exploringjs.com/es6/ch_parameter-handling.html#sec_parameter-default-values).

Faites passer le linter ainsi que les tests.

Une fois que tout est bon, passez à l'exercice suivant.