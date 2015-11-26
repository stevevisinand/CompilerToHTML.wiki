# Générateur de page HTML
## projet compilateur

L’idée est de créer un langage qui permet de générer un site internet avec plusieurs pages. Nous mettrons à disposition plusieurs fonctions qui génèreront des éléments HTML et que l’utilisateur pourra configurer (couleur, taille, texte, etc…).

**Exemple de programme :**


```html
titleSite = "Mon Site" //variables

//pages contient les pages générées
pages += gallery;
pages += index;

element header monHead{ //element de page « head »
    title-head : titleSite; //on peut utiliser des variables
    color-head : "#FFFFF";
}
element nav monNav{
    "home" : index;
    "gallerie" : gallery;
}

element footer monFoot

//définition d’une page, chaque page est considérée comme une variable
page gallery{
	//paramètres obligatoires
	page-name : "ma galerie";
	page-content : "sfsfsdfsdf";
	page-addr : "/gallery.htm";

	//éléments de page
	page-header : monHead;
	page-nav : monNav;
}

page index{
        //paramètres obligatoires
	page-name : "home";
	page-content : "sfsfsdfsdf";
	page-addr : "/index.htm";

	page-header : monHead;
	page-nav : monNav;
}

gallery += page categorieGallerie1{
        //paramètres obligatoires
	page-name : "gal1";
	page-content : "sfsfsdfsdf";
	page-addr : "/gal1.htm";

	page-header : monHead;
	page-nav : monNav;
}

gallery += page categorieGallerie2{
        //paramètres obligatoires
	page-name : "gal2";
	page-content : "sfsfsdfsdf";
	page-addr : "/gal2.htm";

	page-header : monHead;
	page-nav : monNav;
}

```