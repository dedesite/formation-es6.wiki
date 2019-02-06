Avant de commencer à coder, il faut préparer notre environnement de travail.

## Récupération du code

Le code source des exercices se trouve sur github.
Ouvrez un terminal et placer vos dans un dossier dans lequel vous voulez mettre les exercices.
Puis clonez le dépôt git : 

```git clone git@github.com:dedesite/formation-es6.git```

Ensuite allez dans le répertoire : `cd formation-es6`.

Et sélectionné la branche `step-1-npm` via la commande : `git checkout step-1-npm`

## Installation de Node et npm

La plupart des projets web s'aident aujourd'hui de [Node.js](https://nodejs.org/) et d'un ensemble de [packages npm](https://www.npmjs.com/) facilitant certaines tâches et permettant d'éviter des erreurs de programmation classiques en Js.

Si vous ne l'avez pas déjà fait, il est nécessaire d'avoir un environnement Node.js récent (minimum 6) installé sur votre machine.

Node est directement livré avec npm, le gestionnaire de paquet spécifique au langage.

## Création du projet npm

Npm vous permet de gérer les dépendances de votre application et de définir ses caractéristiques (auteur, version etc.).
La première chose à faire quand on crée une appli web est d'appeler la commande : `npm init` dans le répertoire de votre application.

Répondez au différentes questions et voilà ! Vous avez un joli fichier `package.json` à la racine de votre projet.

## Ajout des dépendances

Ce fichier ne définit pour l'instant pas grand chose puisque votre projet n'a pas de dépendance.
Nous allons y remédier en rajouter des outils que nous utiliserons pour le développement.

### Ajout manuel

Pour rajouter une dépendance à votre projet, vous pouvez manuellement modifier le fichier `package.json` en rajoutant un ligne dans `devDependencies` de cette manière : 
```json
"devDependencies": {
    "gulp-eslint": "^4.0.0"
  }
```
Note : le `^` dans le numéro de version signifie que vous acceptez les mise à jour mineur du paquet (ex: pour 1.0.1, vous acceptez la version 1.1.0), si vous ne souhaitez accepter que les patchs, utilisez le `~`. Voir [la documentation npm](https://docs.npmjs.com/getting-started/semantic-versioning#semver-for-consumers) pour plus de détails.

### Ajout automatique

Il est aussi possible d'ajouter automatiquement des dépendances via la commande `npm install --save nom-du-paquet` pour les dépendances utilisées aussi bien en développement qu'en production et `npm install --save-dev nom-du-paquet` pour les dépendances utilisées uniquement en développement.

### Gulp

Le premier paquet à rajouter est [gulp](https://gulpjs.com/), c'est un gestionnaire de tâche qui nous permettra de définir notre workflow.
Il en existe d'autres (notamment [grunt](https://gruntjs.com/) très connu aussi) mais j'ai choisi gulp car il semble aujourd'hui être l'outil le plus utilisé dans la communauté.

Si vous voulez connaître les différences entre les deux outils, je vous conseil la lecture de [cet article](https://medium.com/@preslavrachev/gulp-vs-grunt-why-one-why-the-other-f5d3b398edc4).

Vu que c'est un outil que l'on souhaite utiliser en ligne de commande, on va l'installer de manière globale via la commande suivante :

```npm install -g gulp```

Relancer votre terminal puis faites : 

```gulp -v```

Si `gulp` n'est pas trouvé, faites un : 

```npm link gulp```

### Eslint

[Eslint](https://eslint.org/) est un outil indispensable dans le monde Js. Il permet de garantir une consistance dans votre code par la définition de règles de styles ainsi que d'éviter un bon nombres d'erreurs. Il peut aussi vous conseiller l'utilisation de méthodes ES6 lorsque vous utilisez des anciennes fonctionnalités du langage, c'est cette dernière fonctionnalité que nous allons utiliser.

Je dis que c'est un outil indispensable car il joue parfois le rôle d'un compilateur pour les langage compilés et détecte ainsi les variables non initialisés, les mauvaises utilisations du langage etc. Souvent, ce sont des erreurs d’inattention et c'est très pratique de les voir avant de lancer son application.

Installer donc le paquet `eslint` en dépendance de développement.

```npm install --save-dev eslint```

### Jasmine

[Jasmine](https://jasmine.github.io) est une librairie de test unitaire dite "Behaviour driven", c'est à dire que son API est proche d'un langage humain afin de rendre les tests le plus lisible possible.

Exemple : A la place d'un `assert(maVar === maVarAttendue)` on aura `expect(maVar).toBe(maVarAttendue)`

Nous allons l'utiliser pour la plupart de nos exercices.

Installer le paquet `jasmine` en dépendance de développement.

```npm install --save-dev jasmine```

### Plugins gulp

Afin d'utiliser `jasmine` et `eslint` avec `gulp` il existe des plugins gulp distribués sous forme de paquets npm.
Installer les paquets suivant : 

`gulp-eslint gulp-jasmine-browser gulp-watch` (ce dernier servant à faire du "hot reload" de fichier) en dépendance de développement.

```npm install --save-dev gulp-eslint gulp-jasmine-browser gulp-watch```

## .eslintrc.json

Eslint se configure via un fichier json dans lequel on précise quelles sont les règles que l'on souhaite respecter dans notre code.
Nous allons pour ce cours activer uniquement les règles spécifiques à ES6, mais vous pouvez [en rajouter d'autres](https://eslint.org/docs/rules/) si vous le souhaitez.

Créer un fichier `.eslintrc.json` à la racine du projet et copier le contenu ci-dessous (j'ai laissé les commentaires non compatibles json dans un but pédagogique) : 
```json
{
    "env": {
        "browser": true,
        "es6": true
    },
    "rules": {
        //////// Strict Mode ////////

        "strict": [1, "global"], // require or disallow strict mode directives

        //////// ECMAScript 6 ////////
        "arrow-body-style": 1, // require braces around arrow function bodies
        "arrow-parens": 1, // require parentheses around arrow function arguments
        "arrow-spacing": 1, // enforce consistent spacing before and after the arrow in arrow functions
        "constructor-super": 1, // require super() calls in constructors
        "generator-star-spacing": 1, // enforce consistent spacing around * operators in generator functions
        "no-class-assign": 1, // disallow reassigning class members
        "no-confusing-arrow": 1, // disallow arrow functions where they could be confused with comparisons
        "no-const-assign": 1, // disallow reassigning const variables
        "no-dupe-class-members": 1, // disallow duplicate class members
        "no-duplicate-imports": 1, // disallow duplicate module imports
        "no-new-symbol": 1, // disallow new operators with the Symbol object
        "no-restricted-imports": 1, // disallow specified modules when loaded by import
        "no-this-before-super": 1, // disallow this/super before calling super() in constructors
        "no-useless-computed-key": 1, // disallow unnecessary computed property keys in object literals
        "no-useless-constructor": 1, // disallow unnecessary constructors
        "no-useless-rename": 1, // disallow renaming import, export, and destructured assignments to the same name
        "no-var": 1, // require let or const instead of var
        "object-shorthand": 1, // require or disallow method and property shorthand syntax for object literals
        "prefer-arrow-callback": 1, // require using arrow functions for callbacks
        "prefer-const": 1, // require const declarations for variables that are never reassigned after declared
        "prefer-destructuring": 1, // require destructuring from arrays and/or objects
        "prefer-numeric-literals": 1, // disallow parseInt() and Number.parseInt() in favor of binary, octal, and hexadecimal literals
        "prefer-rest-params": 1, // require rest parameters instead of arguments
        "prefer-spread": 1, // require spread operators instead of .apply()
        "prefer-template": 1, // require template literals instead of string concatenation
        "require-yield": 1, // require generator functions to contain yield
        "rest-spread-spacing": 1, // enforce spacing between rest and spread operators and their expressions
        "sort-imports": 1, // enforce sorted import declarations within modules
        "symbol-description": 1, // require symbol descriptions
        "template-curly-spacing": 1, // require or disallow spacing around embedded expressions of template strings
        "yield-star-spacing": 1 // require or disallow spacing around the * in yield* expressions
    }
}
```


## gulpfile.js

Il ne nous reste plus qu'à créer un fichier `gulpfile.js` à la racine de notre projet pour définir les tâches que l'on voudra effectuer : 
```js
const gulp = require("gulp");
const eslint = require("gulp-eslint");
const jasmineBrowser = require("gulp-jasmine-browser");
const watch = require("gulp-watch");

gulp.task("lint", () => {
  // ESLint ignores files with "node_modules" paths.
  // So, it's best to have gulp ignore the directory as well.
  // Also, Be sure to return the stream from the task;
  // Otherwise, the task may end before the stream has finished.
  return (
    gulp
      .src(["**/*.js", "!node_modules/**"])
      // eslint() attaches the lint output to the "eslint" property
      // of the file object so it can be used by other modules.
      .pipe(eslint())
      // eslint.format() outputs the lint results to the console.
      // Alternatively use eslint.formatEach() (see Docs).
      .pipe(eslint.format())
      // To have the process exit with an error code (1) on
      // lint error, return the stream and pipe to failAfterError last.
      .pipe(eslint.failAfterError())
  );
});

gulp.series('del', function() { 
    // default task code here
}));
gulp.task("default", gulp.series("lint", () => { 
    // default task code here
}));

gulp.task("jasmine", function() {
  const filesForTest = ["src/**/*.js", "spec/**/*-spec.js"];
  return gulp
    .src(filesForTest)
    .pipe(watch(filesForTest))
    .pipe(jasmineBrowser.specRunner())
    .pipe(jasmineBrowser.server({ port: 8888 }));
});
```

## Test

Pour voir si tout fonctionne bien, vous devrez pouvoir faire un : 
`gulp lint`

Et constater qu'il y a des warnings.

et un : 
`gulp jasmine`

Lancez votre navigateur à l'adresse : `localhost:8888` et tout devrait être vert.

Vous êtes maintenant prêt pour la deuxième étape !