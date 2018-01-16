Commitez votre travail sur la branche `step-6-promise` et basculer sur la branche `step-7-module` : 

`git checkout step-7-module`

## Exercice

Le but de cet exercice est de convertir tout notre code existant en modules ES6.

Notre navigateur peut supporter les modules ES6, mais malheureusement `jasmine` ne les gèrent pas nativement.

Nous allons alors utiliser `webpack` qui va nous packager toute notre application dans un seul fichier `js` "minifié" qui sera compatible ES5.

### Installation de `webpack`

Il nous faut le paquet `webpack` et `webpack-stream` qui permet d'utiliser `webpack` avec `gulp` : 

`npm install --save-dev webpack webpack-stream`

### Configuration de `webpack`

Modifions légèrement la tâche `jasmine` pour maintenant utiliser `webpack`.

Notez l'option `watch: true` qui nous permet de nous passer de `gulp-watch` : 

```js
// N'oubliez pas le `require` avant !
const webpack = require("webpack-stream");
//...
gulp.task("jasmine", function() {
  const filesForTest = ["src/**/*.js", "spec/**/*-spec.js"];
  return gulp
    .src(filesForTest)
    .pipe(
      webpack({
        watch: true,
        output: {
          filename: "formation-es6.js"
        }
      })
    )
    .pipe(gulp.dest("dist"))
    .pipe(jasmineBrowser.specRunner())
    .pipe(jasmineBrowser.server({ port: 8888 }));
});
```

Relancer `gulp jasmine` vous utiliser maintenant les fichiers présents dans `dist` pour les tests.

### Revoir tout en modules ES6

En utilisant le mot clé `export`, modifié l'ensemble des fichiers dans `src` pour qu'ils soient transformés en modules ES6.

exemple : 
```js
export function getMax(...args) {
  // ...
}
```

Aussi, en utilisant le mot clé `import`, modifier l'ensemble des fichiers dans `spec` pour qu'ils utilisent nos nouveaux modules.

Attention à bien mettre les `import` au début de votre fichier.

exemple : 

```js
import * as arr from "../src/array";
// ...
arr.find(...);
```
ou : 

```js
import { find } from "../src/array";
// ...
find(...);
```

Assurez-vous que les tests passent toujours.

## Lancer `jasmine` en ligne de commande

Pour l'instant on utilise jasmine dans le navigateur, mais il est aussi possible de lancer les tests en lignes de commande.

Ajoutons pour cela le module `gulp-jasmine` : 

`npm install --save-dev gulp-jasmine`

Puis on va créer une tache gulp spécifique à rajouter à votre `gulpfile.js` : 

```js
// a mettre avec tous les autres require
const jasmine = require("gulp-jasmine");
//...
gulp.task("test", function() {
  const filesForTest = ["src/**/*.js", "spec/**/*-spec.js"];
  return gulp
    .src(filesForTest)
    .pipe(
      webpack({
        output: {
          filename: "formation-es6.js"
        }
      })
    )
    .pipe(gulp.dest("dist"))
    .pipe(jasmine());
});
```

Tapper maintenant : 
`gulp test`

C'est beau non ?

A vous de voir si vous préférez la version web ou en ligne de commande.

## Tout minifier

Pour minifier votre code, on utilise `UglifyJs`.

Installer le paquet suivant : 
`npm install --save-dev uglifyjs-webpack-plugin`

Puis modifier encore votre fichier `gulpfile.js` : 

```js
// a mettre avec tous les autres require
const UglifyJsPlugin = require("uglifyjs-webpack-plugin");
//..
gulp.task("minify", function() {
  const filesForTest = ["src/**/*.js", "spec/**/*-spec.js"];
  return gulp
    .src(filesForTest)
    .pipe(
      webpack({
        output: {
          filename: "formation-es6.min.js"
        },
        plugins: [new UglifyJsPlugin()]
      })
    )
    .pipe(gulp.dest("dist"));
});
```

Vous pouvez maintenant minifier en tappant : 
`gulp minify`