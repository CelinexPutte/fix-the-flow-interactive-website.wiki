# Analyseren
Als eerste ben ik gaan bedenken welke gegevens nodig zijn om een reservering te kunnen maken. De gebruikers zijn al ingelogd, dus de NAW-gegevens zijn niet nodig. Het belangrijkste is de locatie. Dit heb ik opgedeeld in de 'stad' en de 'zone'. Vervolgens is het belangrijk om te weten wanneer de gebruiker de zone nodig heeft. Hiervoor gebruik ik de onderdelen 'datum', 'vanaf' en 'tot'. Als laatste is het nodig dat gebruikers het kenteken van de auto invullen. Dit is vanuit de opdrachtgever meegegeven.


# Ontwerpen
## Wireflow
Deze keer ben ik mobile first gaan werken (ik ben uiteindelijk vergeten een schets te maken voor de laptop versie). Ik heb niet echt een aparte eerste schets gemaakt, aangezien we meteen een wireflow gingen schetsen. Meer daarover staat onder het kopje 'Deeltaak wireflow'. Hier is mijn wireflow met de userflow:

<img src=https://user-images.githubusercontent.com/112859814/209219725-7fcde478-52d6-45a8-8f1a-34fdd42a5a02.jpg alt="">


## Breakdownschets
Vervolgens heb ik een breakdownschets gemaakt:

<img src=https://user-images.githubusercontent.com/112859814/209219901-c4094ef7-bae1-4c93-a904-0a987bfb73c1.jpg alt="" width=50%>


## Extra functie
Later heb ik bedacht om een pop-up melding te tonen als de reservering is gemaakt. Hier is de wireflow:

<img src=https://user-images.githubusercontent.com/112859814/209220264-0d79aadd-b70f-4a6c-9660-1a783943ef79.jpg alt="" width=50%>

NB: Bij 1.1 hoort in de groene cirkels een wit uitroepteken te staan. Deze heb ik wel getekend, maar is helaas niet goed te zien.


# Bouwen
## Opzet
Dit was een 'nieuwe' pagina om te bouwen. Ik heb de html en css van de `<header>` en `<footer>` en de kleuren en lettertypen gekopieerd, maar ben verder overnieuw begonnen. Het was leuk en ook makkelijker om alles weer zelf te schrijven. Deze keer ben ik begonnen met de mobiele versie.


## Navigatie
Ik heb voor het eerst een hamburgermenu gemaakt. Aangezien het een omgeving is waarop gebruikers ingelogd zijn, leek het me toepasselijk om een poppetje als knop te gebruiken. Ik heb eraan gedacht om een label bij de knop te zetten zodat de gebruiker meteen weet dat het menu daarin zit. 

Het menu gaat open door middel van JavaScript. Door het menu standaard op `display: none` te zetten, kan ik er met JS een class op laten zetten waardoor het menu zichtbaar wordt. In deze class is ook de opmaak meegenomen.

Als je het menu 'openklapt' zijn er 3 linkjes. Deze linkjes verwijzen voor nu nog nergens naar. Dit was om te laten zien dat het om een ingelogde omgeving gaat en dat er meer pagina's zijn binnen die omgeving.


## Formulier
In de `<main>` heb ik een `<section>` aangemaakt en daarin heb ik het formulier met `<form>` gemaakt. In de lessen heb ik geleerd dat het handig is om met `<fieldset>` en `<legend>` te werken omdat je dan meteen een titel aan dat deel van het formulier kunt geven. Hiermee heb ik het formulier in 3 delen opgedeeld. 

Ik heb verschillende type invoervelden gebruikt.
* `<select>`
* `<input type="date">`
* `<input type="time">`
* `<input type="text">`

Hierbij heb ik ook gebruik gemaakt van `<label>` in combinatie met `id` en `for`.

Voor de verzendknop heb ik een `<button type="submit">` gebruikt. Aangezien we nu nog niet met data werken, worden de gegevens nergens opgeslagen en 'reset' het formulier als het ware weer als je op de 'Boek nu' knop klikt.


## Pop-up
Het leek me leuk om een pop-up te maken voor als de reservering verzonden wordt. Hiervoor heb ik `<dialog>` gebruikt. Het was de eerste keer dat ik hiermee werkte, dus ik heb er wel even over gedaan. Door middel van JavaScript is het me gelukt. Met de functies `.showModal` en `.close` is het gelukt de pop-up te openen en weer te sluiten.

Momenteel heb ik voor een aparte knop met 'Voorbeeld' gekozen omdat het niet goed ging met het 'verzenden' van het formulier en de pop-up samen. Op deze manier kan ik wel laten zien wat ik bedacht heb.


## Mediaquery
Als laatste heb ik nog een mediaquery geschreven met `@media`. Hierdoor ziet alles er op desktop ook goed uit, aangezien er meer ruimte is. Zo heb ik het menu standaard in beeld gezet, de footer iets aangepast en de afmetingen van de pop-up melding aangepast. De ruimte die overblijft naast het formulier vind ik persoonlijk erg leeg. Ik had voor nu alleen nog geen idee wat ik hier neer kon zetten.


# Integreren
Ik heb mijn code in de repository op GitHub gezet. Ook staat de pagina live zodat iedereen deze kan bekijken.


# Testen
Tijdens het testen kwam ik er achter dat bepaalde input velden er anders uitzagen op Apple dan op Android. Dit heb ik opgelost door ook dingen als borders te definiëren in de CSS. 

Ook ging het fout als je het formulier wilde versturen met de pop-up. Waarschijnlijk omdat er twee functies op 1 knop zitten. Voor nu heb ik even een aparte knop gemaakt voor de pop-up zodat het idee wel zichtbaar is.

Wegens persoonlijke omstandigheden heb ik helaas geen user test kunnen doen.