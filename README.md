# Code secret en couleurs

Jeu de Mastermind autonome, exécuté dans le navigateur à partir de `index.html`. L’interface et l’API de test utilisent le même moteur de partie.

## Règles du jeu

- Le code contient quatre couleurs choisies parmi rouge, bleu, vert, jaune, orange et violet.
- Une couleur peut apparaître plusieurs fois.
- Le joueur dispose de dix propositions.
- Un pion noir signifie bonne couleur et bonne position. Un pion blanc signifie bonne couleur, mais mauvaise position. Une occurrence n’est comptée qu’une fois.
- Quatre pions noirs font gagner, même à la dixième proposition. Sans victoire après dix propositions, la partie est perdue et l’interface révèle le code.
- Dans l’interface, une proposition est évaluée dès que ses quatre encoches sont remplies.

La palette visible et les règles de jeu restent définies par l’interface existante. Le contrat de l’API est décrit dans la spécification « API commune de test — Code secret en couleurs », contrat 0.2, règles `code-couleurs-1.0`.

## Choix visuels

Les reflets et dégradés des pions répondent à la demande d’un rendu de billes métalliques. Les couleurs ont ensuite été assombries pour les rendre plus nettes. Le code actuel utilise des reflets radiaux, des dégradés et des ombres pour cet effet. La version visuelle antérieure n’ayant pas été conservée dans les éléments disponibles, il n’est pas possible de comparer honnêtement une même bille avant et après le changement.


## API de test

L’API est disponible uniquement avec le paramètre `test=1`, par exemple `index.html?test=1` ou l’URL publiée suivie de `?test=1`. Elle est alors exposée sous `window.codeSecretTest`. Sans ce paramètre, cette propriété n’est pas créée.

```js
const api = window.codeSecretTest;
console.log(api.getConfig());

await api.startGame({ secret: ['rouge', 'rouge', 'bleu', 'vert'] });
const state = await api.submitGuess(['rouge', 'bleu', 'rouge', 'rouge']);
console.log(state.lastResult); // { wellPlaced: 1, misplaced: 2 }
```

`getConfig()` et `getState()` sont synchrones. `startGame()` et `submitGuess()` renvoient des promesses. Attendre chaque appel de mutation avant le suivant.

### Configuration

`getConfig()` retourne les valeurs suivantes :

```js
{
  apiVersion: '0.2',
  rulesVersion: 'code-couleurs-1.0',
  secretLength: 4,
  maxAttempts: 10,
  allowDuplicates: true,
  colors: ['rouge', 'bleu', 'vert', 'jaune', 'orange', 'violet']
}
```

Les noms sont en minuscules et doivent correspondre exactement aux identifiants ci-dessus. Le code et les propositions acceptent les répétitions.

### Opérations

- `getConfig()` retourne la configuration fixe.
- `startGame()` démarre une partie avec un code aléatoire. `startGame({})` fait la même chose.
- `startGame({ secret: [...] })` démarre une partie avec le code fourni. Les options ne peuvent contenir que la clé `secret`.
- `submitGuess([...])` soumet quatre couleurs. Une proposition valide met à jour l’historique et les indices du plateau visible.
- `getState()` retourne une copie de l’état courant. L’objet n’expose jamais le code secret.

Les états possibles sont `not-started`, `playing`, `won` et `lost`. L’état contient `status`, `attempts`, `history`, `lastGuess`, `lastResult` et `lastError`. Une entrée d’historique a cette forme :

```js
{
  guess: ['rouge', 'bleu', 'rouge', 'vert'],
  result: { wellPlaced: 2, misplaced: 2 }
}
```

Les refus de `submitGuess()` ne consomment pas d’essai : l’appel résout vers l’état avec `lastError` renseigné. Les codes prévus sont `game-not-started`, `game-finished`, `invalid-type`, `invalid-length` et `invalid-color`. Les options invalides de `startGame()` rejettent la promesse avec une erreur portant un code, notamment `invalid-options`, `invalid-type`, `invalid-length` ou `invalid-color`. Un démarrage invalide laisse la partie et l’interface précédentes inchangées.

## Cas de contrôle du contrat

Ces cas donnent des résultats reproductibles avec `startGame({ secret: [...] })` :

| Code secret | Proposition | Bien placées | Mal placées | Conforme
| --- | --- | ---: | ---: | ---- |
| rouge, rouge, bleu, vert | rouge, bleu, rouge, rouge | 1 | 2 | Oui |
| rouge, rouge, bleu, vert | rouge, rouge, bleu, vert | 4 | 0 | Oui |
| rouge, rouge, rouge, rouge | bleu, bleu, bleu, bleu | 0 | 0 | Oui |

Dans le rapport J1, les trois lignes du tableau sont marquées « Oui » pour la conformité, mais les valeurs effectivement lues ne sont pas transcrites séparément. Les nombres du tableau sont les résultats attendus ; ils ne constituent pas, à eux seuls, des mesures observées.


Le contrat prévoit aussi une victoire au dixième essai, une défaite après dix essais sans code exact, le refus d’une proposition invalide sans modifier le compteur et le redémarrage depuis un état final. Le résultat s'affiche avec un Pop-up écrivant "Bravo" ou "Fin de la partie, dommage tu feras mieux la prochaine fois". Suite à cela il y a la bonne réponse qui s'affiche.

## Lancer le jeu

Ouvrir `index.html` dans un navigateur. Pour le publier sur GitHub Pages, publier le contenu du dépôt puis ouvrir l’URL fournie par GitHub. Ajouter `?test=1` à cette URL pour utiliser l’API de test.

## Vérification

Vérification effectuée pour cette publication : la page GitHub Pages a été ouverte et son écran de jeu, sa palette et ses contrôles étaient visibles ; GitHub confirme la source `main` (`/(root)`). Le déroulement d’une partie, le calcul des indices et l’API `?test=1` n’ont pas été retestés. Après un essai, noter la version ou le commit, le comportement vérifié, le résultat attendu, le résultat observé et les limites rencontrées.

Le rapport J1 du 1er décembre 2026 consigne 97 résultats sur cinq configurations : 90 réussis, 1 écart observé et 6 non vérifiés. L’écart observé concerne la vue tactile de 320 × 568 px : la largeur de page mesurée était de 326 px, pour un maximum attendu de 322 px. Une règle CSS sous 360 px resserre maintenant les cases et les marges ; la largeur obtenue après correction reste à mesurer dans un navigateur.

Le rapport indique que les essais de partie ont été joués et les propositions évaluées dans les cinq configurations, mais ne transcrit pas séparément les scores effectivement lus pour les trois cas de contrôle. Aucune valeur observée supplémentaire n’est donc attribuée à ces essais dans ce README.

### Choix avec codex

- Le reflet métallique des billes répond à ma demande d’un effet de billes ; j’ai ensuite demandé des couleurs plus sombres pour les rendre plus nettes.
- Je lui ai fais générer mon jeu grâce à un modèle de jeu en ligne
- J'ai ajouté l'API à l'aide de codex

### Certification des camarades

Luca, Nathan et Muna ont testé mon jeu grâce au lien que je leurs ai envoyé.

### Smartphone

Jeu testé sur Iphone et cela fonctionne.

### Appareil

Le jeu à été testé sur un Huawei sur le navigateur Chrome ainsi que sur un Asus sur le navigateur Internet Explorer et sur un Asus en navigateur Firfox.

### Limites

Les tests lorsque l'on fait le jeu pourrait être plus rapide à l'aide d'exemple avec seulement 3 essais au lieu de 10 cela faciliterai au niveau du temps.

