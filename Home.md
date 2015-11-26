# Générateur de page HTML
## projet compilateur

L’idée est de créer un langage qui permet de générer un site internet avec plusieurs pages. Nous mettrons à disposition plusieurs fonctions qui génèreront des éléments HTML et que l’utilisateur pourra configurer (couleur, taille, texte, etc…).

**Exemple de programme :**


```html
titleSite = "Mon Site" //variables

//pages contient les pages générées
pages += gallery;
pages += index;

gallery += categorieGallerie1;
gallery += categorieGallerie2;

//définition d’une page, chaque page est considérée comme une variable
gallery{
	//paramètres obligatoires
	page-name : "ma galerie";
	page-content : "sfsfsdfsdf";
	page-addr : "/gallery.htm"

	//éléments de page
	head : { //element de page « head »
		title-head : titleSite; //on peut utiliser des variables
		color-head : "#FFFFF";
        }
	
	nav : { //element de page « navigation »
		"home" : index;
		"gallerie" : gallery;
	}
}

index{
	title-head : titleSite;
	color-head : "#FFFFF";

        head : { //element de page « head »
		title-head : titleSite; //on peut utiliser des variables
		color-head : "#FFFFF";
        }
	nav : {
		"home" : index;
		"gallerie" : gallery;
	}

}

categorieGallerie1{
        title-head : titleSite;
	color-head : "#FFFFF";

        head : { //element de page « head »
		title-head : titleSite; //on peut utiliser des variables
		color-head : "#FFFFF";
        }
	nav : {
		"home" : index;
		"gallerie" : gallery;
	}
}

categorieGallerie2{
        title-head : titleSite;
	color-head : "#FFFFF";

        head : { //element de page « head »
		title-head : titleSite; //on peut utiliser des variables
		color-head : "#FFFFF";
        }
	nav : {
		"home" : index;
		"gallerie" : gallery;
	}
}

```