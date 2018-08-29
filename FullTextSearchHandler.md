# Constructor

Een constructor van een FullTextSearchHandler (FTS) verwacht **5** argumenten:
* _callback_ **(verplicht)** = een callback die op het einde van de constructor wordt opgeroepen en een _stream_ zal teruggeven.
* _apiClient_ **(verplicht)**
* _fetchQueryURL_ **(verplicht)** = een boolean die aangeeft of de query URL bij vondst, meteen moet gefetched worden. Als dit niet het geval is, dan zal de query URL via de stream teruggegeven worden.
* _queryValues_ **(optioneel)** = een array die waarden bevat die als values worden meegegeven in de querystring.
* _queryKeys_ **(optioneel)** = een array die waarden bevat die als keys worden meegegeven in de querystring.


Belangrijk is dat als een array voor _queryKeys_ meegegeven wordt, dat deze dezelfde lengte heeft als de array die voor _queryValues_ wordt meegegeven én dat key-value met elkaar overeenstemmen.

Op het einde van de constructor wordt de callback opgeroepen en wordt een stream meegegeven.

Voorbeeld van een FTS zonder _queryKeys_ : 
```typescript
const client = new ApiClient(null);
const fullTextSearchHandler = new FullTextSearchHandler({
        callback: (data) => {
             data.stream.on('data', data => {
                  console.log(data);
             })
        },
        apiClient: client,
        fetchQueryURL: false,
        queryValues: ['Bob', 'Pieter', 'Ruben']
});
```
In dit geval gaat de client ervan uit dat de `Content-Type` van de respons in een RDF-formaat is. (zie opmerking onderaan!).

Voorbeeld van een FTS mét _queryKeys_ : 
```typescript
const client = new ApiClient(null);
const fullTextSearchHandler = new FullTextSearchHandler({
        callback: (data) => {
             data.stream.on('data', data => {
                  console.log(data);
             }
        },
        apiClient: client,
        fetchQueryURL: true,
        queryValues: ['Bob', 'Koffie'],
        queryKeys: ['Naam', 'Voorkeur']
});
```

De _callback_ geeft een _stream_ terug, het volstaat om `console.log(data)` uit te voeren om de data te bekijken.

## onFetch-methode

Deze methode wordt niet gebruikt voor deze handler.

## onQuad-methode

In deze methode moet een onderscheid gemaakt worden tussen de URL die als eerste wordt opgevraagd en de URL met parameters die daarna zal worden opgevraagd. Dit wordt opgelost met een _boolean_.

In eerste instantie komt men in het eerst deel van de methode terecht. Hier gaat met voor elke URL in de array _subjectURLs_ gaan kijken of er een match is met de quad die net is binnengekomen. Als dit het geval is, dan wordt deze quad verwerkt en bij data, dit kan de `templateURL` of een `templateKey` zijn, wordt de data bijgehouden.

Het is ook mogelijk dat quads wel een match opleveren, maar dat hun subject nog niet gekend is, deze worden dan bijgehouden in een ander tijdelijk object. Er wordt dus telkens gekeken of er quads in dat ander tijdelijk object zitten waarvan hun subject gelijk is aan 1 van de URLs in de array _subjectURLs_.

Indien de URL met parameters wel reeds gerequest werd, dan komt men in het tweede deel van de methode terecht waar de quads teruggestreamd worden naar de client.

## onEnd-methode

Deze methode heeft enkel nut wanneer de URL met parameters nog niet is gerequest. In dat geval wordt gekeken naar de `templateURL` en de ontdekte `templateKeys` hiervoor. Alles _queryValues_ die werden meegegeven in de constructor worden nu toegekend aan de ontdekte `templateKeys`.

Als de de boolean _fetchQueryURL_ op `true` staat ingesteld, dan wordt hij ingevuld met de _queryValues_ (en _queryKeys_) en daarna gefetched. Indien de waarde op `false` staat ingesteld, dan wordt de templateURL via de stream teruggegeven aan de client. 

## Opmerking

De FullTextSearchHandler zal enkel gebruikt worden als de `Content-Type` van de response een RDF-formaat is. Indien de `Content-Type` JSON of nog iets anders is, dan wordt dit afghandeld in de `ApiClient`.

In het geval van JSON is de key `filter` en zal de querystring er als volgt uitzien: `?filter=value`. Indien de client meerdere queryValues meegeeft, is hij ook verplicht om queryKeys mee te geven. De querystring voor JSON zal er dan als volgt uitzien: `?filter[key1]=value1&filter[key2]=value2`.

Als het nog een ander formaat is, dan is de client verplicht om zowel _queryValues_ als _queryKeys_ mee te geven. De querystring zal er dan als volgt uitzien: `?key1=value1&key2=value2`.