# Générateur de page HTML
## projet compilateur

L’idée est de créer un langage qui permet de générer un site internet avec plusieurs pages. Nous mettrons à disposition plusieurs fonctions qui génèreront des éléments HTML et que l’utilisateur pourra configurer (couleur, taille, texte, etc…).

**Exemple de programme :**


```html
titleSite = "Mon Site" //variables

//pages contient les pages générées
pages = [gallery, index];
//pages += index;

element header monHead(){ //element de page « head »
    title : titleSite; //on peut utiliser des variables
    color : "#FFFFF";
}
element nav monNav(){
    "home" : index;
    "gallerie" : gallery;
}

element footer monFoot(i){
    title : "mon foot"+i;
    color : "#FAFAFA"
    paragraph : "asfdasd";
    copyright : "(c) mon copyright"
}

function printStruct(i){
    print monHead();
    print monNav();
    print monFoot(i);
}

//définition d’une page, chaque page est considérée comme une variable
page gallery{
	//paramètres obligatoires
	name : "ma galerie";
	content : "sfsfsdfsdf";
	address : "/gallery.htm";

	//éléments de page
        for(i=1;i<10;i++){ //inutile dans ce cas là
            printStruct(i);
        }
}

page index{
	//paramètres obligatoires
	name : "home";
	content : "sfsfsdfsdf";
	address : "/index.htm";

	print monHead();
	print monNav();
	print monFoot(1);
}


page categorieGallerie1{
	//paramètres obligatoires
	name : "gal1";
	content : "sfsfsdfsdf";
	address : "/gal1.htm";

	print monHead();
	print monNav();
	print monFoot(1);
}
page categorieGallerie2{
	//paramètres obligatoires
	name : "gal2";
	content : "sfsfsdfsdf";
	address : "/gal2.htm";

	print monHead();
	print monNav();
	print monFoot(1);
}

gallery += categorieGallerie1;
gallery += categorieGallerie2;

```