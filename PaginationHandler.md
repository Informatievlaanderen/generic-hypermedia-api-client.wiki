## Constructor

De constructor van een PaginationHandler verwacht **2** argumenten:
* _paginationCallback_ **(verplicht)** = een callback die op het einde van het programma opgeroepen zal worden.
* _subjectStream_ **(verplicht)** = de subjectstream van de **ApiClient**.

```typescript
const client = new ApiClient(null);
const paginationHandler = new PaginationHandler({
     paginationCallback: (pagedata) => { console.log(pagedata) },
     subjectStream: client.subjectStream
});
```

De _callback_ geeft een object terug, het volstaat om `console.log(pagedata)` te doen om de inhoud van dit object te bekijken.

## Stream: _subjectStream_

In de ApiClient wordt elke quad gecontroleerd op het `void:subset` predicaat. Als dit predicaat ontdekt wordt in één van de quads. Dan wordt het subject, een URL, van deze quad toegevoegd aan deze stream en ook onderzocht door de fetch-methode op te roepen met deze nieuwe URL. Omdat deze URLs ook informatie kunnen bevatten die nuttig zijn voor een handler moeten deze handlers kennis hebben van deze URLs.

Om die reden wordt de stream doorgegeven naar elke handler die deze nodig heeft. Elke handler hangt dan een listener aan het 'data' event van deze stream. Dit event wordt telkens getriggerd als een URL via een `void:subset` ontdekt wordt en door de ApiClient aan de stream werd toegevoegd. De handler voegt de nieuwe URL dan toe aan een lokale URL. Op die manier heeft een handler kennis van alle URLs (inclusief startURL) die ontdekt werden via een `void:subset`.

## onFetch-methode

In deze methode wordt gekeken naar de HTTP headers van de response. Indien via de `Link` header, één of meerdere links meegestuurd worden, dan worden deze toegevoegd aan het resultaat.

## onQuad-methode

Deze methode overloopt alle URLs in de array subjectURLs en gaat na of één van hen gelijk is aan het subject van de quad die is binnengekomen. Als dit het geval is, dan zal de quad verwerkt worden en bij een match zal de data aan het resultaat toegevoegd worden.

Daarnaast kan het ook zijn dat het subject van een quad (nog) niet in de array van subjectURLs zit. De quad wordt verwerkt en bij een match zal de quad toegevoegd worden aan een tijdelijk object, met als key het subject van de quad. In dit tijdelijk object kunnen dus meerdere quads tot dezelfde key behoren. Dit zorgt ervoor dat opzoekingen sneller gaan omdat alles gegroepeerd zit.

Telkens deze methode opgeroepen wordt, wordt ook voor elke URL in subjectURLs gekeken of er quads zijn met een zelfde subject. Indien dit het geval is worden al deze quads verplaatst naar het resultaat-object.

## checkPredicates-methode

Deze methode krijgt als parameters een _quad_ en een _callback_. Het enige wat deze methode hier doet is kijken naar het predicaat van de quad. Op het einde van deze methode wordt de callback opgeroepen met een object. Dit object kan ofwel data bevatten voor één van de 4 tags die we zoeken ofwel leeg zijn. Controle van het object gebeurd in de onQuad-methode.

## onEnd-methode

Deze methode zal de callback oproepen en het resultaat-object teruggeven naar de client. Het resultaat-object bevat **4** keys: _first_, _next_, _previous_ en _last_, maar zijn daarom niet altijd ingevuld. Het kan dus zijn dat één van hen _null_ is. Op die manier is het voor de client duidelijk dat er naar werd gezocht, maar niet werd gevonden.