# Bienvenue sur la présentation de la partie front de notre projet

# Sommaire

- [Introduction](#introduction)
- [La flexbox](#la-flexbox)
- [Construction d'une page](#construction)

# Introduction
Pour la création d'une page web, il est important de bien savoir construire sa page en amont, afin de faciliter le plus possible le responsive par la suite. Pour ce faire, l'utilisation du plus possible de flexbox en css est impérative. Le tout couplé avec un bon code HTML, votre responsive vous prendra beaucoup moins de temps à concevoir.



# La flexbox
La flexbox est apparu dans le CSS en 2009, entrainant avec elle un bon nombre de nouveautés facilitant les développement.

Pour transformer un bloc en flexbox, il suffit simplement de lui ajouter la propriété `display: flex;`. Initialement, si l'on n'ajoute aucune propriété supplémentaire, les éléments vont simplement se mettre en ligne.

Pour illustrer les différentes propriétés nous allons nous baser sur cette image contenant uniquement la propriété display: flex

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/9470e379-72cf-421c-a172-2c730a17a323)

Voici maintenant les propriétés liées à la flexbox que nous allons le plus souvent utiliser : 

## flex-direction: [row, column]
(exemple avec column)

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/ca82c587-14ed-43e5-a473-a9fcfbaab498)

Cette propriété échange, comme son nom l'indique, la direction d'alignement des éléments.

## align-items: [start, center, end]
(exemple avec center)

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/d7001c49-fd1c-4993-bcdf-753c4b4ce0bb)

La propriété a pour effet d'aligner verticalement nos éléments au centre. (A noté que les éléments s'aligneront horizontalement si la direction est en colonne)

## justify-content: [start, center, end, space-between, space-around, space-evenly]
(exemple avec space-between)

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/1e6a6c3e-b328-4092-8efa-63d1ab0cfc22)

Ici les éléments s'espacent le plus possible

## gap: [taille]
(exemple avec 25px)

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/2599fc6b-f8f4-4117-bf04-0bbbc74eca57)

Comme on peut le voir les éléments s'espacent tous de 25px.

Il existe de nombreuses autres propriétés liées à la flexbox, mais celles-ci seront les plus souvent utilisées.

# Construction d'une page

Dans la conception d'un site web, le plus difficile est surement la réalisation du responsive (adaptation à tous les formats d'écrans), mais il existe un moyen de rendre cela plus facile. Pour ce faire, la page HTML doit simplement bien être pensée dès le départ pour l'utilisation de flexbox.

Je m'explique : l'objectif avec cette technique sera d'utiliser le plus de flexbox possible car cette dernière est très facilement modulable, et éviter également au maximum les propriétés comme "float", "margin" ou encore "translate", cette dernière étant utilisée principalement pour les animations. Je conseille également d'utiliser le moins possible des tailles fixes, comme par exemple, height: 200px. Tout simplement car, lors de la mise en responsive, cela conduira à un débordement. A la place, il faut prioriser les tailles en pourcentage, ou en vh. 

## Agancement de la page

Pour agencer correctement votre page, vous devez penser avec des "blocs". Par exemple, prenons cette photo d'une maquette.

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/07dd77d3-733f-4f90-a9bc-79d50d56a77a)

A première vu, ce bloc peu sembler complexe à réaliser, et plus particulièrement à rendre responsive. Mais en réalité, ce n'est pas si difficile si vous le pensez en flexbox.

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/4177f1fd-eaea-4e95-ba88-9559b762186e)

Comme vous pouvez le voir, on retrouve 3 blocs, la structure HTML se fera donc comme ceci : 

```html
<div class="container">
    <div class="container__left"></div>
    <div class="container__center"></div>
    <div class="container__right"></div>
</div>
```
