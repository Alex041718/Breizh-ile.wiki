# Bienvenue sur la présentation de la partie front de notre projet

# Sommaire

- [Introduction](#introduction)
- [La flexbox](#la-flexbox)
- [Construction d'une page](#construction)
- [Responsive](#responsive)
- [Débuggage](#debuggage)

# Introduction
Pour la création d'une page web, il est important de bien savoir construire sa page en amont, afin de faciliter le plus possible le responsive par la suite. Pour ce faire, l'utilisation du plus possible de flexbox en css est impérative. Le tout couplé avec un bon code HTML, votre responsive vous prendra beaucoup moins de temps à concevoir.



# La flexbox
La flexbox est apparu dans le CSS en 2009 en même temps que la propriété grid, entrainant avec elle un bon nombre de nouveautés facilitant les développement.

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

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/b1ae5f94-de00-4a1e-8fde-41c99cf959f0)

A première vu, ce bloc peu sembler complexe à réaliser, et plus particulièrement à rendre responsive. Mais en réalité, ce n'est pas si difficile si vous le pensez en flexbox.

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/3d802fbc-e1c5-4621-b5c3-af2be445902e)

Comme vous pouvez le voir, on retrouve 2 blocs, et non par 3, pour faciliter le responsive pour plus tard. On verra cela dans la section suivante

```html
<div class="container">
    <div class="container__left">
        <div class="container__left__first"></div>
        <div class="container__left__second"></div>
    </div>
    <div class="container__right"></div>
</div>
```

Pour le css, les trois élements doivent prendre chacun 33%, dans ce cas il y a deux possibilité : 
- premièrement, l'utilisation du `flex: 1;` sur chacun des blocs, qui donnera l'ordre aux enfants de prendre chacun une part égal du parent.
- ou deuxièmement, l'utilisation du `width: 33%` sur les trois blocs, qui leurs fera prendre chacun 33% de leur parent.

 ```css

.container {
    padding: 100px;
    width: 100%;
    height: 100vh;
    display: flex;
    gap: 50px;
    box-sizing: border-box;
}

.container > * {
    flex: 1;
    height: 100%;
}

.container__left {
    background-color: red;
}

.container__center {
    background-color: blue;
}

.container__right {
    background-color: green;
}

```

L'utilisation de la propriété `box-sizing: border-box;` permet d'inclure le padding dans la taille finale et ainsi d'éviter un débordement. Garder simplement en tête que si vous avez un débordement en utilisant un padding, cette propriété pourrait résoudre le problème.

Voilà le résultat : 

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/737b5415-9b0d-4a40-80f5-76aef18ead38)


Il vous faudra ensuite répéter l'opération pour chacun des sous-blocs : 

![image (1)](https://github.com/Alex041718/Breizh-ile/assets/128818754/a1cdfc04-d693-4939-b5c2-bb6d4129dae8)

#Responsive

Une fois l'opération effectuée, il va maintenant falloir faire le responsive de la page, si vous avez correctement respecter les étapes précédentes, le responsive devrait être fait en seulement quelques lignes de codes.

Par convention il existe 5 tailles de responsive : 

Format | Taille maximum | CSS
-- | -- | --
sm | 640px | @media (max-width: 640px) { ... }
md | 768px | @media (max-width: 768px) { ... }
lg | 1024px | @media (max-width: 1024px) { ... }
xl | 1280px | @media (max-width: 1280px) { ... }
2xl | 1536px | @media (max-width: 1536px) { ... }


En fonction du rendu de votre code, redimensionnez la page et regardez à partir de quel taille il vous faudrait changer la page.

Ici, en l'occurrence avec l'exemple précédent, le premier changement se fera à 1280px (format courant pour les tablettes).

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/a0c5aecb-e249-4a0a-8bb6-ba12c88e8ace)
