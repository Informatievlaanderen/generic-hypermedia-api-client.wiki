Voorlopig is er nog geen dummydata om het semantisch deel van deze handler te testen. Op dit moment wordt enkel door de server gesimuleerd of het om een temporele versionering of atemporele versionering gaat. Afhankelijk van de versionering, wordt een andere URL teruggegeven.

## Constructor

De constructor van een VersioningHandler verwacht **4** argumenten:
* _versionCallback_ **(verplicht)** = callback die op het einde van de constructor wordt opgeroepen. Deze bevat een _stream_ om de data terug te streamen naar de ApiClient.
* _ApiClient_ **(verplicht)**
* _datetime_ **(verplicht)** = een tijdstip van het type `Date`. De waarde wordt meegegeven in de `Accept-Datetime` header.
* _followLink_ **(verplicht)** = boolean die aangeeft of de links (URLs), die teruggegeven worden in de HTTP headers, al dan niet gevolgd moeten worden.

```typescript
const client = new ApiClient(null);
const versioningHandler = new VersioningHandler({
     versionCallback: (version) => {
          version.stream.on('data', (data) => {
               //Kies wat je wil doen met de ontvangen data    
          }
     },
     apiClient: client,
     datetime: new Date(2018, 8, 22, 14, 35 );      //Datum: 22 augustus 2018, 14:35
     followLink: true
});
```

De _callback_ geeft een stream terug. Het is de stream die de data teruggeeft, de client moet zich inschrijven op het 'data' event van de stream. Het volstaat om `console.log(data)` te doen wanneer het 'data' event getriggerd wordt om de data te bekijken.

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