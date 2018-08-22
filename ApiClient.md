De ApiClient moet gebruikt worden om gebruik te kunnen maken van de bouwblokken. 

## Constructor

Een constructor van een ApiClient verwacht **2** argumenten:
* _fetch_ **(optioneel)** = een eigen fetch-methode
* _rdfParser_ **(optioneel)** = eigen RDF parser

Het is dus niet verplicht om deze 2 parameters in te vullen. Bij het ontbreken van de _fetch_ parameter, wordt default gebruik gemaakt van de **Fetch API**. Indien een RDF parser ontbreekt, wordt default gebruik gemaakt van **rdf-ext** en **rdf-formats-common**.

Aanmaken van ApiClient met de default fetch en RDF parser
```typescript
const client = new ApiClient(null);
```

Aanmaken van ApiClient met _ldfetch_ als fetch-methode en default RDF parser
```typescript
const ldfetch = require('ldfetch');
...
const client = new ApiClient({
     fetch: new ldfetch({})
});
```

In de constructor wordt ook een nieuwe stream, subjectStream aangemaakt. Deze stream zal door de handlers worden gebruikt om te luisteren naar nieuwe URLs die onderzocht moeten worden. De handler voegt dan de te onderzoeken URL toe aan een lokale array, subjectURLs.

## Fetch-methode

Deze methode verwacht **2** argumenten. Het eerste argument is de URL die dient onderzocht te worden en het tweede argument is een array van handlers. Sommige handlers zoals de _LanguageHandler_ en de _VersioningHandler_ kunnen een HTTP header meesturen. Bij aanwezigheid van één van die handlers zal de overeenkomstige header meegestuurd worden in de methode.

Na deze controle wordt de eigenlijke fetch uitgevoerd. Voor elke handler wordt de onFetch-methode uitgevoerd. Daarna wordt aan de hand van de `Content-Type` header in de response bepaald in welke 'taal' de response werd teruggegeven. Aan de hand hiervan wordt de juiste parser opgehaald. Daarna wordt de response geparsed en elke quad aan elke handler gegeven, het parsen gebeurd via een stream.

Wanneer het parsen afgelopen is, dan wordt het 'end' event van de stream getriggerd. Deze zal voor elke handler, de onEnd-methode oproepen.

