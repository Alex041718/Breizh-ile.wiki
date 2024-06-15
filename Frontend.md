# Bienvenue sur la présentation de la partie front de notre projet

# Sommaire

- [Introduction](#introduction)
- [La flexbox](#la-flexbox)
- [Construction d'une page](#construction-dune-page)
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

![Nouveau projet](https://github.com/Alex041718/Breizh-ile/assets/128818754/903d43a6-b4f0-48be-85f8-1ca1377dccc4)

Comme vous pouvez le voir, on retrouve 2 blocs colonne, dans un grand bloc en ligne, voici le code HTML correspondant

```html
<div class="container">
    <div class="container__column"></div>
    <div class="container__column container__column--blue"></div>
</div>
```

Pour le css, les deux colonnes doivent chacune prendre chacun 50%, dans ce cas il y a deux possibilité : 
- premièrement, l'utilisation du `flex: 1;` sur chacun des blocs, qui donnera l'ordre aux enfants de prendre chacun une part égal du parent.
- ou deuxièmement, l'utilisation du `width: 50%` sur les deux blocs, qui leurs fera prendre chacun 50% de leur parent.

Il faudra ensuite mettre les colonnes en flex, avec une direction colonne.

 ```css

.container {
    padding: 100px;
    width: 100%;
    height: 100vh;
    display: flex;
    gap: 50px;
    box-sizing: border-box;
}

.container__column {
    width: 50%;
    background-color: red;
}

.container__column--blue {
    background-color: blue;
}

```

L'utilisation de la propriété `box-sizing: border-box;` permet d'inclure le padding dans la taille finale et ainsi d'éviter un débordement. Garder simplement en tête que si vous avez un débordement en utilisant un padding, cette propriété pourrait résoudre le problème.

Voilà le résultat : 

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/b2ed417b-6dc9-4215-bd43-734bbf97dc23)

Il vous faudra ensuite répéter l'opération pour chacun des sous-blocs : 

![Nouveau projet](https://github.com/Alex041718/Breizh-ile/assets/128818754/25f08602-b874-43f3-b2d3-819826d2f6f3)

# Responsive

Une fois l'opération effectuée, il va maintenant falloir faire le responsive de la page, si vous avez correctement respecté les étapes précédentes, le responsive devrait être fait en seulement quelques lignes de codes.

Par convention il existe 5 tailles de responsive : 

Format | Taille maximum | CSS
-- | -- | --
sm | 640px | @media (max-width: 640px) { ... }
md | 768px | @media (max-width: 768px) { ... }
lg | 1024px | @media (max-width: 1024px) { ... }
xl | 1280px | @media (max-width: 1280px) { ... }
2xl | 1536px | @media (max-width: 1536px) { ... }

En fonction du rendu de votre code, redimensionnez la page et regardez à partir de quel taille il vous faudrait changer la page.

Ici, en l'occurrence avec l'exemple précédent, le changement se fera à 1280px (format courant pour les tablettes).

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/1cfac94c-e22e-4f18-8b50-cc4dbb412390)

On observe qu'il suffirait simplement de passer notre ligne en colonne, afin de simplement rallonger la page en hauteur (ce qui ne pose pas de problème puisqu'il suffit simplement de scroller). On dit ensuite aux colonnes de prendre toute la place disponible.

Voici le code CSS à ajouter

```css
@media (max-width: 1280px) {
    .container {
        flex-direction: column;
    }

    .container__column {
        width: 100%;
    }
}
```

On se retrouve donc avec le résultat voulu avec : 

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/9bb25ba9-f645-4241-b350-a180b9dac119)

A noté que dans l'exemple ci-dessus, il n'y a que deux blocs vide, en condition réelle il faudra probablement réitérer la procédure que votre le page n'est plus "belle" en redimensionnant la page.

Pour reprendre l'exemple de la maquette, au format responsive cela ressemblerait à quelque chose comme cela : 

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/dd2593fe-a72f-4da9-8d1c-82c0fedb7d1b)

On remarque que le texte du deuxième bloc est désormais au dessus. Tout simplement car dans le responsive, on priorisera l'affichage des éléments importants aux éléments décoratif. 

# Débuggage

Pour le débuggage, je vous invite à utiliser au maximum le DevTool de votre navigateur et à regarder en cliquant sur les éléments de droite la taille de vos éléments, et essayer de modifier, en ajoutant du css dans le champs element.style : 

![image](https://github.com/Alex041718/Breizh-ile/assets/128818754/ac420d82-29b6-4663-a798-96e2517b6c66)