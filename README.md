# TP JavaScript – Réviser les bases

## Objectifs pédagogiques

À la fin de ce TP, vous serez capables de :

- Déclarer des variables avec `let` et `const`.
- Identifier les différents types de données JavaScript.
- Comprendre la différence entre modifier et redéclarer une variable.
- Utiliser `console.log()` pour afficher des informations.
- Comparer des valeurs avec `==` et `===`.
- Écrire des conditions avec `if`, `else if` et `else`.
- Récupérer un élément HTML avec `getElementById()`.
- Modifier le contenu HTML avec `textContent`.
- Manipuler des tableaux avec `length` et `indexOf()`.
- Ajouter et retirer des classes CSS avec `classList.add()` et `classList.remove()`.

---

# Exercice 1 – Déclarer des variables avec let et const

## Mini-cours

Une variable permet de stocker une information.

En JavaScript, on utilise principalement deux mots-clés pour déclarer des variables :

- `let` : pour une variable dont la valeur peut changer.
- `const` : pour une variable dont on ne souhaite pas réassigner la valeur.

### Exemple

```javascript
let prenom = "Camille";
let age = 24;

const ville = "Lyon";

prenom = "Thomas"; // Autorisé
age = 25;          // Autorisé

// ville = "Paris"; // Erreur !
```

**À retenir :** on privilégie `const` par défaut et on utilise `let` lorsque la valeur doit évoluer.

## À vous de jouer

1. Déclarez une variable `prenom` contenant votre prénom.
2. Déclarez une variable `age` contenant votre âge.
3. Déclarez une constante `formation` contenant le nom de votre formation.
4. Modifiez la valeur de `age`.
5. Essayez de modifier la valeur de `formation`. Que se passe-t-il ?

---

# Exercice 2 – Découvrir les types de variables et console.log()

## Mini-cours

JavaScript possède plusieurs types de données.

| Type | Exemple |
|---|---|
| String (texte) | `"Bonjour"` |
| Number (nombre) | `25` |
| Boolean (booléen) | `true` ou `false` |
| Undefined | Variable déclarée sans valeur |
| Null | Absence volontaire de valeur |
| Array (tableau) | `["HTML", "CSS"]` |

Pour afficher une information dans la console du navigateur, on utilise `console.log()`.

### Exemple

```javascript
let prenom = "Camille";
let age = 24;
let estEtudiant = true;
let niveau = null;

console.log(prenom);
console.log(age);
console.log(estEtudiant);
console.log(niveau);

// Pour connaître le type :
console.log(typeof prenom);
console.log(typeof age);
console.log(typeof estEtudiant);
```

**Astuce :** pour ouvrir la console du navigateur, faites clic droit → Inspecter → Console (ou F12).

## À vous de jouer

1. Déclarez une variable `nom` avec votre nom.
2. Déclarez une variable `anneeNaissance` avec une année.
3. Déclarez une variable `estEnFormation` avec une valeur booléenne.
4. Déclarez une variable `email` sans lui attribuer de valeur.
5. Affichez toutes ces variables dans la console.
6. Utilisez `typeof` pour identifier leur type.

---

# Exercice 3 – Redéclarer et comparer des variables

## Mini-cours

Il existe une différence entre modifier une variable et la redéclarer.

### Modifier une variable

```javascript
let age = 20;

age = 21; // Modification autorisée
```

### Redéclarer une variable

```javascript
let age = 20;

let age = 22; // Erreur !
```

Avec `let` et `const`, on ne peut pas redéclarer une variable dans la même portée.

Pour comparer deux valeurs, JavaScript propose notamment :

- `==` : compare les valeurs en autorisant une conversion de type.
- `===` : compare la valeur ET le type.

### Exemple

```javascript
console.log(5 == "5");  // true
console.log(5 === "5"); // false

console.log(10 === 10); // true
```

**À retenir :** privilégiez `===` pour éviter les conversions implicites inattendues.

## À vous de jouer

Observez ce code et indiquez ce qui sera affiché dans la console :

```javascript
let score = 10;
score = 15;

console.log(score);

console.log(10 == "10");
console.log(10 === "10");
console.log(15 === score);
```

Puis essayez de redéclarer `score` avec `let`. Que se passe-t-il ?

---

# Exercice 4 – Utiliser une condition avec if et else

## Mini-cours

Les conditions permettent à JavaScript de prendre des décisions en fonction d'une situation.

On utilise :

- `if` : si la condition est vraie.
- `else` : sinon.
- `else if` : pour tester une autre condition.

### Exemple

```javascript
let age = 17;

if (age >= 18) {
    console.log("Vous êtes majeur !");
} else {
    console.log("Vous êtes mineur !");
}
```

On peut également combiner plusieurs conditions :

```javascript
let age = 20;
let estInscrit = true;

if (age >= 18 && estInscrit === true) {
    console.log("Accès autorisé");
} else {
    console.log("Accès refusé");
}
```

### Quelques opérateurs utiles

| Opérateur | Signification |
|---|---|
| `===` | Égal à |
| `!==` | Différent de |
| `>` | Supérieur à |
| `<` | Inférieur à |
| `>=` | Supérieur ou égal |
| `<=` | Inférieur ou égal |
| `&&` | ET |
| `||` | OU |

## À vous de jouer

1. Déclarez une variable `age`.
2. Si l'âge est supérieur ou égal à 18, affichez « Bienvenue, vous pouvez accéder à la formation ».
3. Sinon, affichez « Accès réservé aux personnes majeures ».
4. Ajoutez une condition `else if` pour afficher un message particulier si la personne a exactement 18 ans.

---

# Exercice 5 – Récupérer un élément HTML avec getElementById()

## Mini-cours

JavaScript peut communiquer avec le HTML pour modifier le contenu d'une page.

Pour récupérer un élément HTML qui possède un identifiant (`id`), on utilise :

```javascript
document.getElementById("monId");
```

Pour modifier son contenu textuel, on utilise `.textContent`.

### Exemple HTML

```html
<h1 id="titre">Bonjour !</h1>
<p id="message">Bienvenue sur mon site.</p>
```

### Exemple JavaScript

```javascript
let titre = document.getElementById("titre");

titre.textContent = "Bienvenue en JavaScript !";
```

On peut également modifier un paragraphe :

```javascript
let message = document.getElementById("message");

message.textContent = "Le texte a été modifié avec JavaScript !";
```

**À retenir :**

- `getElementById()` récupère un élément HTML.
- `.textContent` permet de modifier son texte.
- L'identifiant doit correspondre exactement à celui du HTML.

## À vous de jouer

Dans votre HTML, créez :

```html
<h1 id="prenom"></h1>
<p id="age"></p>
<p id="formation"></p>
```

Dans votre JavaScript :

1. Récupérez chacun de ces éléments avec `getElementById()`.
2. Affichez votre prénom dans le titre.
3. Affichez votre âge dans le premier paragraphe.
4. Affichez le nom de votre formation dans le deuxième paragraphe.

**Objectif :** afficher les informations directement dans la page web plutôt que dans la console !

---

# Exercice 6 – Manipuler des tableaux avec length et indexOf

## Mini-cours

Un tableau (`array`) permet de stocker plusieurs valeurs dans une seule variable.

### Exemple

```javascript
const competences = ["HTML", "CSS", "JavaScript"];

console.log(competences);
```

Chaque élément possède un index (une position).

Attention : en JavaScript, le premier élément possède l'index `0`.

| Index | Valeur |
|---|---|
| 0 | HTML |
| 1 | CSS |
| 2 | JavaScript |

### 1. length : connaître la longueur d'un tableau

```javascript
const competences = ["HTML", "CSS", "JavaScript"];

console.log(competences.length);

// Résultat : 3
```

### 2. indexOf() : rechercher la position d'un élément

```javascript
console.log(competences.indexOf("CSS"));

// Résultat : 1
```

Si l'élément n'existe pas dans le tableau, `indexOf()` renvoie `-1`.

```javascript
console.log(competences.indexOf("PHP"));

// Résultat : -1
```

## À vous de jouer

1. Créez un tableau `loisirs` contenant 4 activités.
2. Affichez le tableau dans la console.
3. Affichez le nombre d'éléments avec `length`.
4. Recherchez la position d'une activité avec `indexOf()`.
5. Recherchez une activité qui n'existe pas dans le tableau.
6. Affichez un message indiquant si cette activité est présente ou non.

### Petit indice

```javascript
if (loisirs.indexOf("Lecture") !== -1) {
    console.log("Cette activité est présente !");
} else {
    console.log("Cette activité est absente !");
}
```

---

# Exercice 7 – Modifier le style avec classList.add() et classList.remove()

## Mini-cours

JavaScript peut modifier l'apparence des éléments HTML en ajoutant ou en retirant des classes CSS.

On utilise la propriété `classList`.

### Ajouter une classe

```javascript
let carte = document.getElementById("carte");

carte.classList.add("active");
```

### Retirer une classe

```javascript
carte.classList.remove("active");
```

### Exemple complet

HTML :

```html
<div id="carte">
    Bonjour, je suis une carte !
</div>
```

CSS :

```css
#carte {
    padding: 20px;
    background: lightgray;
}

.active {
    background: lightgreen;
    border: 2px solid green;
    color: darkgreen;
}
```

JavaScript :

```javascript
let carte = document.getElementById("carte");

carte.classList.add("active");
```

La carte change alors d'apparence.

## À vous de jouer

1. Créez une carte HTML avec l'identifiant `carte`.
2. Créez une classe CSS appelée `active` qui modifie son apparence.
3. Récupérez la carte avec `getElementById()`.
4. Ajoutez la classe `active` avec `classList.add()`.
5. Retirez cette classe avec `classList.remove()`.

Observez ce qui se passe visuellement à chaque étape.

---

# Exercice final – Tout mettre en pratique !

## Challenge : créer une carte de profil interactive

Vous allez rassembler toutes les notions dans un petit projet : une carte de profil interactive.

### Le HTML de départ

À copier dans CodePen :

```html
<div class="profil" id="carte">
    <h1 id="prenom">Mon profil</h1>

    <p id="age"></p>
    <p id="statut"></p>

    <h3>Mes compétences :</h3>
    <ul id="competences"></ul>

    <p id="message"></p>
</div>
```

### Le CSS de départ

```css
.profil {
    max-width: 400px;
    margin: 40px auto;
    padding: 25px;
    border-radius: 15px;
    background: #e2e8f0;
    font-family: Arial, sans-serif;
    transition: 0.3s;
}

.active {
    background: #d1fae5;
    border: 3px solid #059669;
    transform: scale(1.02);
}
```

### Votre mission

Écrivez le JavaScript nécessaire pour :

1. Déclarer un prénom, un âge et une formation.
2. Stocker trois compétences dans un tableau.
3. Afficher le prénom et l'âge dans la carte HTML.
4. Afficher le nombre de compétences grâce à `length`.
5. Vérifier si `"JavaScript"` est présent dans le tableau avec `indexOf()`.
6. Utiliser une condition `if / else` pour déterminer si la personne est majeure.
7. Afficher un message personnalisé dans la page.
8. Ajouter la classe CSS `active` à la carte.
9. Retirer cette classe pour revenir à l'apparence initiale.

---

# Fiche mémo – Les notions à retenir

| Notion | Syntaxe |
|---|---|
| Déclarer une variable modifiable | `let age = 20;` |
| Déclarer une constante | `const ville = "Lyon";` |
| Afficher dans la console | `console.log(age);` |
| Vérifier le type | `typeof age` |
| Comparer strictement | `age === 20` |
| Condition | `if (...) { } else { }` |
| Récupérer un élément HTML | `getElementById("id")` |
| Modifier un texte | `element.textContent = "..."` |
| Créer un tableau | `const tab = ["A", "B"];` |
| Connaître sa longueur | `tab.length` |
| Chercher un élément | `tab.indexOf("A")` |
| Ajouter une classe | `element.classList.add("active")` |
| Retirer une classe | `element.classList.remove("active")` |

---

## Conseils pour réussir le TP

Ne cherchez pas à recopier directement les exemples sans les comprendre.

Pour chaque exercice :

1. Lisez le mini-cours.
2. Observez l'exemple.
3. Essayez d'écrire le code sans regarder la correction.
4. Prédisez le résultat avant d'exécuter votre code.
5. Vérifiez le résultat dans la console ou directement dans la page.

**L'objectif est de comprendre ce que vous écrivez, pas simplement de faire fonctionner le code !**
