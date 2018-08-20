Voorlopig is er nog geen dummydata om het semantisch deel van deze handler te testen. Op dit moment wordt enkel door de server gesimuleerd of het om een temporele versionering of atemporele versionering gaat. Afhankelijk van de versionering, wordt een andere URL teruggegeven.

## Constructor

Een constructor van een VersioningHandler verwacht **4** argumenten. Het eerste argument is een _callback_, die wordt opgeroepen op het einde van de constructor. Het tweede argument is een instantie van een _ApiClient_, het derde argument een _datetime_ en als laatste een boolean. De boolean geeft aan of de links die teruggegeven worden in de HTTP headers, dienen gevolgd te worden of niet. 

In de constructor wordt ook een readable stream aangemaakt, die wordt meegegeven aan de callback methode.

## onFetch-methode

Deze methode gaat in eerste instantie gaan checken of de HTTP headers een `Memento-Datetime` veld bevatten. Als dit het geval is, dan hebben we te maken met _temporele_ versionering. De URL naar een andere versie bevindt zich dan in de `Link` header. 

Indien er geen `Memento-Datetime` aanwezig is in de headers, dan weten we dat het over _atemporele_ versionering gaat. Opnieuw kan de URL gevonden worden in de `Link` header.

Op het einde van de methode wordt nagegaan of de gevonden URL gevolgd moet worden. In dat geval wordt de fetch-methode van de ApiClient opgeroepen voor deze URL.

## onQuad-methode

Deze methode controleert eerst of de gezochte versie, reeds gevonden werd (identificatie van de graaf). Als dit niet het geval is, dan wordt de checkPredicates-methode uitgevoerd en eventuele data aan een tijdelijk object toegevoegd.

Als de versie reeds gevonden werd, dan geven we alle triples die in het tijdelijk object zaten terug naar de client, via de stream. Volgende triples die data opleveren worden rechtstreeks aan de client teruggegeven via de stream. Een tijdelijk object is dan niet meer nodig.

## checkPredicates-methode

Deze methode gaat vooral op zoek naar de identificatie van de versie (van de graaf). Als ze niet gevonden wordt, dan wordt de quad verwerkt en teruggegeven.

## onEnd-methode

Zal de stream beëindigen.