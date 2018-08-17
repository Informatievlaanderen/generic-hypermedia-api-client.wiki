## Constructor

De constructor van een LanguageHandler verwacht **2** argumenten. Het eerste argument is een _callback_, deze wordt reeds opgeroepen in de constructor en zal een stream teruggeven naar de client. Het tweede argument is de waarde van een `Accept-Language` header. Deze string moet dus in **correct formaat** worden meegegeven.

## onFetch-methode

In deze methode worden de HTTP headers van de respons gecontroleerd. Wanneer we statuscode `200` terugkrijgen weten we dat de server ons één van de talen, die we meestuurden in de `Accept-Language` header, kan aanbieden. De gekozen taal bevindt zich in de `Content-Language` header van de respons. De gekozen taal wordt via de stream teruggegeven aan de client.

Stel dat de server niet kan voldoen aan één van de talen die gevraagd werden, dan is de server verplicht om een error terug te sturen. Indien dit het geval is, dan wordt de stream onmiddellijk stopgezet.

## onQuad-methode

Hier wordt ervan uitgegaan dat quads in één van de gevraagde talen ontvangen kunnen worden, maar dat er ook quads kunnen tussen zitten die tot een andere taal behoren. Een server kan immers altijd dezelfde body terugsturen en enkel controleren of één van de talen in de `Accept-Language` header van de request aanwezig is in die body.

In deze methode wordt eerst gecontroleerd of de stream wel nog actief is. De stream kan immers gestopt worden in de onFetch-methode. Het is dan niet meer nodig om eventuele quads te onderzoeken.

Indien de stream nog actief is, dan wordt het object van de quad gecontroleerd. NamedNodes en BlankNodes moeten niet gefilterd worden want deze hebben geen taal. Enkel quads waarvan hun object een Literal is, met de gevraagde taal-tag, worden via de stream aan de client teruggegeven.

## checkPredicates-methode

Deze methode wordt hier **niet** gebruikt.

## onEnd-methode

Deze methode zal de stream stoppen.