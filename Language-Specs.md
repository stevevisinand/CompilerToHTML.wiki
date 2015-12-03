# Language Specifications

## Elements
Tout les éléments peuvent être "print", les différentes spécifications des éléments nécessitent une "signature" différente pour être interprété. 

"element" est un type abstrait et ne peu pas être créé seul, il lui faut un type spécifique.

**Déclaration :**

```html
element TYPE_SPECIFIQUE NOM_ELEMENT([VAR_OPTIONNELLE1 [, VAR_OPTIONNELLE2]]){
     SIGNATURE_ELEMENT
}
```

### elements possibles
#### header
En-tête du site.
* TYPE_SPECIFIQUE : header
* SIGNATURE_ELEMENT : title, color, text-color

exemple : 
```html
element header monHead(varTitle){ //element de page « head »
    title : varTitle; //on peut utiliser des variables
    color : "#FFFFF";
}
```

#### nav
Menu du site web.
* TYPE_SPECIFIQUE : header
* SIGNATURE_ELEMENT : color, text-color, menu

"menu" décrit l'apparence du menu du site internet, le texte des cases éléments du menu et la page cible.

```html
element nav monNav(){
    color : "#FFFFF";
    text-color : "#FAFAFA";

    menu : [
       "home" : index, //index contient la page "index"
       "gallerie" : gallery,
    ];
}
```

#### footer
Pied du site web.
* TYPE_SPECIFIQUE : footer
* SIGNATURE_ELEMENT : title ,color, text-color, paragraph (text), copyright (text)


## Keywords - Literals
<pre>
page
element
nav
header
footer
content
title
color
text
name
address
paragraph
copyright
</pre>


## Operators
<pre>
;
=
+=
[]
{}
()
"
'
.
:
;
/
//
\
</pre>