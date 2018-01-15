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


