---
title: "1.1 Python - Les variables - Solution"
description: "Découvre pourquoi apprendre Python, ce qu'est une variable, les types de variables et comment les déclarer et les nommer."
show_toc: true
parent: "1.1 Python - Les variables"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-1-1-python-les-variables/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## 1. Les variables

### 1.1 Le type de chaque variable

> Quel est le type de chacune des variables ci-dessous ?

```python
count = 5
greeting = "Hello World"
price = 2.5
is_active = True

# type() permet de vérifier le type de chaque variable
print(type(count))       # <class 'int'>   : un nombre entier
print(type(greeting))    # <class 'str'>   : une chaîne de caractères
print(type(price))       # <class 'float'> : un nombre décimal
print(type(is_active))   # <class 'bool'>  : un booléen
```

### 1.2 Convertir `count` en float

> Convertis la variable `count` en `float`.

```python
count = 5
count = float(count)

print(count)         # 5.0
print(type(count))   # <class 'float'>
```

### 1.2 Convertir `price` en int

> Convertis la variable `price` en `int`. Que remarques-tu ?

```python
price = 5.4
price = int(price)

print(price)         # 5
print(type(price))   # <class 'int'>
```

**Remarque** : `int()` ne fait pas d'arrondi, il supprime simplement la partie décimale. Par exemple, `int(5.9)` donne aussi `5`.

### 1.2 Arrondir `temperature`

> Trouve le moyen d'arrondir la variable `temperature`. Après l'avoir arrondie, est-ce que c'est toujours un `float` ?

```python
temperature = 5.3
temperature = round(temperature)

print(temperature)         # 5
print(type(temperature))   # <class 'int'>
```

**Réponse** : non. Utilisée sans second argument, la fonction `round()` renvoie un `int`.

### 1.2 `height` est-il un int ?

> Est-ce que la variable `height` ci-dessous est un `int` ?

```python
height = 6.0

print(type(height))   # <class 'float'>
```

**Réponse** : non. Même si sa valeur est un nombre entier, `6.0` est écrit avec un point : Python le considère donc comme un `float`.

## 2. Les entrées/sorties

### Afficher un message

> Affiche le message suivant : "Hello world".

```python
print("Hello world")
```

### Poser une question

> Demande à l'utilisateur s'il fait beau aujourd'hui.

```python
reponse = input("Est-ce qu'il fait beau aujourd'hui ? ")
```

## 3. Tout ensemble !

### 3.1 Première interaction avec l'utilisateur

> Réalise les étapes suivantes dans l'ordre :
> - demande à l'utilisateur son âge et stocke-le dans une variable de type `int` ;
> - vérifie le type de la variable ;
> - affiche l'âge de l'utilisateur.

```python
# input() renvoie toujours une chaîne : on la convertit en entier avec int()
age = int(input("Quel est ton âge ? "))

print(type(age))           # <class 'int'>
print("Tu as", age, "ans")
```

### 3.2 Inversion de deux variables

> Réalise les étapes suivantes dans l'ordre :
> - demande à l'utilisateur de saisir deux valeurs et stocke-les dans deux variables différentes (par exemple `x` et `y`) ;
> - échange les valeurs de ces deux variables ;
> - affiche la valeur des deux variables.

```python
x = input("Entre une première valeur : ")
y = input("Entre une deuxième valeur : ")

# On utilise une variable temporaire pour ne pas perdre la valeur de x
temporaire = x
x = y
y = temporaire

print("x vaut", x)
print("y vaut", y)
```

En Python, on peut aussi échanger deux variables en une seule ligne : `x, y = y, x`.
