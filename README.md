# Student Marks

Application console Java pour saisir les notes des élèves et afficher leur moyenne. Les données sont conservées en mémoire le temps de l’exécution.

## Fonctionnalités

- Ajouter un élève par prénom et nom. Si le même nom complet est déjà enregistré, le programme affiche ses notes au lieu de créer un doublon.
- Saisir une ou plusieurs notes entières de 0 à 20, séparées par des espaces.
- Afficher les notes et la moyenne de chaque élève, puis trier la liste par prénom dans l’ordre choisi.

[Students](src/fr/ex/array/Students.java) contient le menu et la saisie. [Notes](src/fr/ex/array/Notes.java) fournit les méthodes de calcul. Le menu utilise la moyenne ; les méthodes de minimum et de maximum ne sont pas affichées.

## Lancer le programme

Depuis la racine du dépôt, avec un JDK :

```bash
javac -encoding UTF-8 -d out src/fr/ex/array/Students.java src/fr/ex/array/Notes.java
java -cp out fr.ex.array.Students
```

Saisissez par exemple `Jean Dupont`, puis `12 15 18`. Pour terminer la saisie, répondez `n`, puis choisissez `1` ou `2` pour trier.
