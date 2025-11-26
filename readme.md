# 🏋️ Travaux Pratiques (TP) : Organisation du Code
**Objectif** : Nettoyer un code spaghetti en utilisant les Modules et les Imports de Type.

## Exercice 1 : Modularisation

Créez un dossier `modeles`.

Créez un fichier `modeles/User.ts`. Déplacez-y l'interface `User` (que vous aviez dans un autre fichier) et ajoutez `export`.

Créez un fichier `utils/validators.ts`. Créez-y une fonction `isEmailValid(email: string)` et exportez-la.

Dans votre `index.ts` principal :

Importez `User` avec `import type`.

Importez `isEmailValid` normalement.

Utilisez-les.

## Exercice 2 : Le cas rare (Namespace) Juste pour voir comment ça marche.

Dans un fichier `legacy.ts`, écrivez :

```typeScript

namespace MathsAnciennes {
    export const PI = 3.14;
    export function carre(x: number) { return x * x; }
    function secret() { return "caché"; } // Pas exporté
}
```
Dans le même fichier, essayez d'accéder à `MathsAnciennes.PI` (OK).

Essayez d'accéder à `MathsAnciennes.secret()` (Erreur : la propriété n'existe pas).

Constatez que le namespace agit comme une mini-librairie encapsulée.