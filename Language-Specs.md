# Language Specifications

## Elements
Tout les éléments peuvent être "print", les différentes spécifications des éléments nécessitent une "signature" différente pour être interprété. 

element est un type abstrait et ne peu pas être créé ainsi, seul.
Il faut un type spécifique :+1: 

Déclaration :

```html
element TYPE_SPECIFIQUE NOM_ELEMENT([VAR_OPTIONNELLE1 [, VAR_OPTIONNELLE2]]){
     SIGNATURE_ELEMENT
}
```

### elements possibles
#### header
En-tête du site.
TYPE_SPECIFIQUE : header
SIGNATURE_ELEMENT : title, color

exemple : 
''
element header monHead(){ //element de page « head »
    title : titleSite; //on peut utiliser des variables
    color : "#FFFFF";
}
''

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