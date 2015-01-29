Welcome to the project wiki!

****Ruimtelijke visualisatie van het Nederlandse klimaat	 - 	Lennard Visser (10263330)****

Het doel van deze website is om een willekeurige gebruiker gemakkelijk en snel een overzicht te bieden van de ruimtelijke variatie van verschillende klimaat gerelateerde eigenschappen. Hier zullen onder andere de jaarlijkse en maandelijkse hoeveelheden neerslag en evapotranspiratie (eventueel ook evaporatie en transpiratie gescheiden), en de gemiddelde hoeveelheid zonnestraling, temperatuur en windkracht over de afgelopen jaren ruimtelijk gevisualiseerd worden. Het doel van de website is dat de gebruiker toegang heeft tot een applicatie waarbij hij/zij met behulp van een druk op een knop de mogelijkheid heeft de gewenste klimaat gegevens op te vragen en welke voor analyse doeleinden ruimtelijk gevisualiseerd worden. Hierdoor hoeft een geinteresseerde gebruiker dus niet meer gegevens van verschillende weerstations over verschillende perioden zelf in kaart te brengen alvorens hij/zij tot de conclusie kan komen dat de neerslag in 2010 in bepaalde gebieden hoger / lager was dan in 2005. Het project betreft een web applicatie die het analyseren van klimaat gegevens efficienter maakt.

Een eerste voorbeeld van hoe de web applicatie eruit zal gaan zien is:
![](http://www.weer.nl/uploads/pics/NL_rrr1981-2010_jaarlijks.png)
Deze preliminary sketch stelt de ruimtelijke neerslag voor in periode 1981-2010, hierbij zullen op de webapplicatie vervolgens ook alle weerstations worden aangegeven. Tools die erbij komen zijn interactieve buttons om de periode of de gewenste klimaat variabele te wijzigen. Daarbij wordt het ook mogelijk om twee verschillende kaarten van Nederland met elkaar te vergelijken, hierbij kan zowel de periode als de variabele afwijken.

Om de webapplicatie te creeeren is een D3 map van Nederland nodig, welke de gewenste interactiviteit van de applicatie mogelijk maakt. Daarnaast zijn de gegevens van de klimaat variabele per weerstation of gebied (eventueel provincie) in Nederland over de afgelopen 10 jaar nodig voor de ruimtelijke visualisatie van de gegevens, deze zijn allemaal verkrijgbaar op KNMI.nl.

Het maken van de web applicatie kan worden opgedeeld in 5 verschillende delen:
1.	Het creeren van de D3 map Nederland.
2.	Weerstations plaatsen en regio’s maken.
3.	Datagegevens per gebied bruikbaar maken door gebruik van de beschikbare klimaatgegevens van de weerstations.
4.	Interactie mogelijk maken.
5.	Vergelijken van 2 kaarten van Nederland mogelijk maken.

Een voorbeeld van een API die gebruikt zal worden is een scanner welke de gewenste data (input van de gebruiker) leest uit de bijbehorende text files.

Een mogelijk probleem dat zich voor kan doen tijdens de ontwikkeling van de applicatie betreft het bepalen van de ruimtelijke verdeling van verschillende gebieden in Nederland ten opzichte van de beschikbare weerstations. Er moet uitgezocht worden op welke manier de weerstations het best een gebied kunnen weergeven en hoe groot deze gebieden zijn en hoe deze interactief gemaakt kan worden met de D3 map. Indien dit niet lukt is een eventeule oplossing om gebieden provincies te maken en daarbij per provincie het gemiddelde te nemen van de weerstations.
Het KNMI en buienradar.nl maken gebruik van soortgelijke ruimtelijke visualisaties, echter een groot verschil tussen deze web applicatie die zal worden gemaakt en deze web applicaties is de tijd. Waar beide websites de huidige klimaat gegevens binnenhalen en visualiseren zal deze web applicatie gebruik maken van gemiddelde gegevens over de afgelopen periode, waarbij actuele gegevens van weerstations niet zullen worden gebruikt. Daarnaast wordt de interactie van het zien van de verschillende kaarten hier nog aan toegevoegd.

-----------------------------------------------------------------------------------------------------------------

29-01-2015
![](https://github.com/lennardvisser/project/blob/master/IDWIS.png)
