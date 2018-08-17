## Constructor

De constructor van een PaginationHandler verwacht **2** argumenten. Het eerste argument is een _callback_, die pas op het einde van het programma zal opgeroepen worden. Het tweede argument is een _stream_, namelijk de subjectStream afkomstig van de ApiClient.

## Stream: _subjectStream_

Deze stream wordt gebruikt om links (URLs) die ontdekt worden via een `void:subset` predicate in de ApiClient naar alle handlers door te sturen. De handlers hebben een 'data' event op deze stream, wanneer dit event getriggerd wordt zal elke handler de nieuwe URL toevoegen aan een array van subjectURLs.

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