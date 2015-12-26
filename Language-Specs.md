# Language Specifications

## Elements
Tout les éléments peuvent être "print", les différentes spécifications des éléments nécessitent certains "attributs" différents pour être interprété. 

"element" est un type abstrait et ne peu pas être créé seul, il lui faut un type spécifique.

On peu passer des variable à un "element" entre les parenthèses. On pourra ensuite utiliser ces variables pour les concaténer à des "attributs" de notre element.

**Déclaration :**

```html
element TYPE_SPECIFIQUE NOM_ELEMENT{
     ATTRIBUTES
}
```
Edit: **PLY ne permet pas de définir une grammaire contenant plusieurs "literals" à la suite.** (){} devient {}


#### header
En-tête du site.
* TYPE_SPECIFIQUE : header
* ATTRIBUTES : title, color, text_color

exemple : 
```html
element header monHead{ //element de page « head »
    title : varTitle;
    color : "#FFFFF";
}
```

#### nav
Menu du site web.
* TYPE_SPECIFIQUE : header
* ATTRIBUTES : color, text_color, menu

"menu" décrit l'apparence du menu du site internet, le texte des cases éléments du menu et la page cible.

exemple :
```html
element nav monNav{
    color : "#FFFFF";
    text_color : "#FAFAFA";

    menu : [
       "home" : index, //index contient la page "index"
       "gallerie" : gallery,
    ];
}
```

#### footer
Pied du site web.
* TYPE_SPECIFIQUE : footer
* ATTRIBUTES : title ,color, text_color, paragraph (text), copyright (text)


## Pages
Une page est décrite par un nom de variable et une "signature" obligatoire.
Elle doit définir : name, adress

On peu appeler la méthode "print" dans une page afin d'imprimer des "element" dans la page, dans l'ordre des prints.

On peu ajouter des sous-pages à une page pour créer un hiérarchie dans la navigation avec l'opérateur "+="

exemple :
```html
page gallery{
    //paramètres obligatoires
    name : "home";
    address : "/index.htm";

    print monHead();
    print monNav();
    print "contenu de la page";
    print monFoot(1);
}
gallery += galleryPaysages;
```

## Site

Le site est représenté par un document .site.
Les pages déclarée dans le fichier .site seront générées.

## Boucles

### FOR
```html
for(i=1;i<10;i++){
   print monFoot(i);
}
```

## Variables
Portée délimitée par {}.
Variables globales fonctionnelles.

```html
VAR_NAME = VALUE;
```

## Mots clés

| Mot clé   | Type                                                   |
|-----------|--------------------------------------------------------|
| page      | "VARIABLE"                                             |
|-----------|--------------------------------------------------------|
| name      | PAGE ATTRIBUT                                          |
| adress    | PAGE ATTRIBUT                                          |
| content   | PAGE ATTRIBUT                                          |
|           |                                                        |
| element   | "ABSTRACT"                                             |
|-----------|--------------------------------------------------------|
| nav       | "VARIABLE"                                             |
| header    | "VARIABLE"                                             |
| footer    | "VARIABLE"                                             |
|           |                                                        |
| titile    |  HEADER ATTRIBUT                                       |
| color     |  ELEMENT ATTRIBUT                                      |
| text      |  HEADER, FOOTER ATTRIBUT                               |
| text_color|  HEADER, FOOTER ATTRIBUT                               |
| paragraph |  FOOTER ATTRIBUT                                       |
| copyright |  FOOTER ATTRIBUT                                       |


## Opérateurs
| Opérateur | Fonction                                               |
|-----------|--------------------------------------------------------|
| ;         | Fin de ligne                                           |
| =         | Affectation de variable                                |
| +=        | Ajout d'une sous-page à une page                       |
| []        | Définition d'un tableau associatif pour l'élément menu |
| {}        | Block de code, délimitation de la portée de variables  |
| ()        | Paramètres élément, for                                |
| ""        | Délimitation chaine de caractère                       |
| .         | Concaténation de deux chaines de caractères            |
| :         | Affectation d'attributs "réservés" des éléments        |
| /         | Opérateur de division sur variable nombre              |
| *         | Opérateur de multiplication sur variable nombre        |
| +         | Opérateur d'addition sur variable nombre               |
| -         | Opérateur de soustraction sur variable nombre          |