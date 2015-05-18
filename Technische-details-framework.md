Hier staat het technisch ontwerp van het Ontweb Framework beschreven. 

##Algemeen

Dit framework is bedoeld voor eerstejaars studenten die het uit moeten breiden met hun zelfgemaakte modules. De context ligt daarbij op het implementeren van een beheerapplicatie voor bijvoorbeeld een watersportvereniging. Om het framework te realiseren wordt er gebruik gemaakt een combinatie tussen HTML, PHP, CSS, Javascript en CSS. Daarnaast wordt er gebruik gemaakt van het Smarty framework, Bootstrap, Font Awesome en JQuery. Deze onderdelen worden verder beschreven onder de de kop [Framework-afhankelijkheden](#framework-afhankelijkheden).

Dit framework levert een eenvoudige manier om een beheerapplicatie te implementeren en uit te breiden. Dit wordt ten eerste bereikt door de MVC-architectuur waarop het framework is gebouwd, waardoor het implementeren van nieuwe modules compleet los staat van de rest. Dit staat verder beschreven onder de kop [Architectuur](#architectuur). Ten tweede levert het framework basis-functionaliteiten waarvan gebruik kan worden gemaakt vanuit de modules, deze staan beschreven onder de kop [Functionaliteiten](#functionaliteiten).

##Framework afhankelijkheden
Deze componenten worden automatisch ingeladen en zijn in elke pagina binnen het framework toepasbaar.

###Smarty-3.1.21
[Smarty](http://www.smarty.net) is een template engine wat het mogelijk maakt om PHP op een eenvoudige manier met HTML/CSS te combineren in template-bestanden. Dit doet Smarty door middel van het toepassen van een SYNTAX wat de php-logica scheidt van de presentatielaag, een template dan ook gezien worden als de View van een MVC-architectuur. Dit maakt het beheerbaar om met meerdere personen aan hetzelfde project te werken, bijvoorbeeld wanneer er iemand werkt aan de logica en iemand aan de visualisatie. Dit wordt als volgt toegepast.

###Bootstrap
[Bootstrap](http://getbootstrap.com/) is een HTML/CSS/JS framework voor het ontwikkelen van responsieve webapplicaties. Door het inladen van de JS en CSS van Bootstrap wordt de layout van de site gemanaged voor verschillende schermgroottes en kan er op een eenvoudige manier styling worden toegepast voor web-componenten zoals tabellen en menu's. Daarnaast maakt Bootstrap het mogelijk om modals te weergeven, dit zijn de bekende in-scherm popups die vaak terug komen op verschillende websites. Voor het gebruik van Bootstrap is ook JQuery nodig.

###JQuery
[JQuery](https://jquery.com/) is een Javascript-library wat het mogelijk maakt om op een eenvoudige manier HTML document traversal, manipulatie, event handling, animatie en Ajax toe te passen. Dit wordt toegepast in combinatie met Bootstrap.

###Font Awesome
[Font Awesome](http://fortawesome.github.io/Font-Awesome/) is een CSS-framework voor het weergeven van schaalbare icons. De icons van Font awesome zijn toegepast op enkele buttons binnen het framework.

##Architectuur
Het framework zal opgebouwd worden met het model view controller architectuur. Hierbij zullen views gebruikmaken van de functionaliteiten die models beschikbaar stellen en zal het inladen van pagina’s beheerd worden door de controller. 

###Model 
Het model zorgt voor algemene datastructuren en functionaliteiten voor de views. Om er voor te zorgen dat er vanuit de verschillende PHP-pagina’s van het framework functionaliteiten opgeroepen kunnen worden zal er gebruik worden gemaakt van models die gespecificeerd zijn in PHP-klassen. Hierdoor bestaat het uitvoeren van een query vanuit een view enkel uit het aanroepen van een functie uit het model, daardoor zal er in de pagina alleen nog beslist hoeven te worden wat er moet gebeuren met het resultaat daarvan.

Het framework beschikt op dit moment over een aantal modellen, namelijk:  
**SiteModel:** Dit model zorgt voor de hoofdfunctionaliteiten van de website. Ten eerste is dit een verbinding met de database, waardoor queries eenvoudig kunnen worden uitgevoerd. Ten tweede zorgt de SiteModel laadt het SiteModel het AccountModel in, het AccountModel zorgt voor het behouden van de gebruikerssessie.  
**AccountModel:** Dit model zorgt voor de functionaliteit achter het inloggen en het uitlezen van een Sessie. Via het SiteModel hieruit het model van de ingelogde gebruiker worden opgehaald in een pagina. Hiervoor maakt dit model gebruik van het UsersModel.  
**UserModel:** Dit model zorgt voor het aanleveren van User-objecten waarin gebruikersdata is opgeslagen. Hiervoor maakt dit model gebruik van het SiteModel om met de database te verbinden en de gebruikersdata op te halen. 

###View 
De view zorgt voor de transformatie van het aanroepen van functies uit het model naar het aanklikken van knoppen op het scherm. Ook zorgt de view dat de resultaten van de uitgevoerde functies op het scherm worden weergeven. Dit komt er op neer dat er per view, of pagina in het framework, een PHP-pagina wordt ingeladen die op zijn beurt weer één of meerdere view-templates inlaadt. Een view-template is een standaardinvulling voor de webpagina, gemaakt in HTML, die dynamisch kan worden gemaakt met behulp van het Smarty-framework. Daarmee is het mogelijk om functies vanuit het model aan te roepen en het resultaat daarvan eenvoudig te integreren met de HTML in het template.
Net als het model wat over een sitemodel beschikt, zal de view beschikken over een sitetemplate. Hiermee wordt de algemene layout van de site opgebouwd en wordt er plaats gereserveerd om te vullen door de templates van de pagina’s.

###Controller 
De controller zorgt voor het inladen van de sitemodule, het Smarty-framework en het weergeven van de juiste pagina aan de hand van de url. Hierdoor hoeven deze acties niet in iedere pagina geïmplementeerd te worden, wat een hoop werk scheelt wanneer er een nieuwe versie wordt geïmplementeerd van het Smarty-framework. In eerste instantie is de pagina index.php de controller, maar de inhoud van de pagina wordt beheerd door de pagina zelf. Hierdoor wordt de PHP-pagina, die geladen wordt door index.php en de pagina-template laadt, de koppeling tussen de controller en de view. 

###Geheel
In deze gehele weergave van de MVC-architectuur is nog een keer terug te zien hoe de controller met het model en de view samenhangt door de verbindingen van index.php naar SiteModel en page.php, die vervolgens weer verbind met page.tpl.  
![klassendiagram](https://github.com/Eriknag/ontwebframework/blob/master/docs/klassendiagram.png)