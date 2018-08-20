# TODO

* Controle prioriteiten van de URLs
* URLs : relatief of absoluut?

## Constructor

Een constructor van een MetadataHandler verwacht **4** argumenten. Als eerste wordt een _callback_ verwacht, deze zal opgeroepen worden op het einde van het programma. Als tweede argument wordt een _instantie_ van een _ApiClient_ verwacht. Als derde argument wordt een _boolean_ verwacht. Deze geeft aan of een eventuele documentatielink, als die gevonden wordt, moet gevolgd worden of niet. Het laatste argument is een stream die moet meegegeven worden.

## stream: _subjectStream

Deze stream wordt gebruikt om links (URLs) die ontdekt worden via een void:subset predicate in de ApiClient naar alle handlers door te sturen. De handlers hebben een 'data' event op deze stream, wanneer dit event getriggerd wordt zal elke handler de nieuwe URL toevoegen aan een array van subjectURLs. Elke URL in deze array kan als subject optreden van een quad. Enkel als dit het geval is, kan de quad tot het resultaat-object behoren.

## onFetch-methode

In deze methode wordt gecontroleerd of er tussen de HTTP headers van de response een `Link` header zit. Als dit het geval is, dan bevat de `Link` header, de URL naar de API documentatie. Deze wordt opgenomen in een tijdelijk object waar quads terechtkomen waar het subject en predicaat van gekend zijn. Indien werd aangegeven dat deze link gevolgd moet worden, dan wordt hij toegevoegd aan de _subjectStream_, zodat andere handlers hem kunnen toevoegen aan hun array, subjectURLs.

## onQuad-methode

Deze methode overloopt alle URLs in de array subjectURLs en gaat na of één van hen gelijk is aan het subject van de quad die is binnengekomen. Als dit het geval is, dan zal de quad verwerkt worden en bij een match zal de data aan het resultaat toegevoegd worden.

Daarnaast kan het ook zijn dat het subject van een quad (nog) niet in de array van subjectURLs zit. De quad wordt verwerkt en bij een match zal de quad toegevoegd worden aan een tijdelijk object, met als key het subject van de quad. In dit tijdelijk object kunnen dus meerdere quads tot dezelfde key behoren. Dit zorgt ervoor dat opzoekingen sneller gaan omdat alles gegroepeerd zit.

Telkens deze methode opgeroepen wordt, wordt ook voor elke URL in subjectURLs gekeken of er quads zijn met een zelfde subject. Indien dit het geval is worden al deze quads verplaatst naar het resultaat-object.

## checkPredicates-methode

Deze methode krijgt als parameters een quad en een callback. De methode controleert de predicaten van de quads. Sommige quads hebben als object geen Literal maar een Blank- of NamedNode. Als er voor één van deze quads een match is, dan zullen we deze quad apart bijhouden, in een array. Teruggeven in de callback is niet nodig, want hij bevat geen waardevolle informatie. Deze quad zal wel nuttig zijn voor andere quads die zich als het ware binnen die quad bevinden, namelijk om te weten tot welke pagina (URL) ze behoren. Quads waarvan hun object een Literal is en een match vormen, worden in de callback teruggegeven.

## onEnd-methode

Deze methode overloopt alle quads in de array waarvan hun object geen Literal is. Voor elk object van zo'n quad wordt gekeken of deze een key is in het object met quads die nog niet geïdentificeerd zijn. Als dit het geval is, dan worden deze toegevoegd aan het tijdelijk object waarin quads zitten waarvan het subject en predicaat is gekend.

Deze methode gaat alle quads in de array, dit zijn dus quads waarvan het object geen Literal is, gaan overlopen. Voor elk object van zo'n quad wordt gekeken of deze een key is in het object met quads die nog niet geïdentificeerd zijn. Als dit het geval is, dan worden deze toegevoegd aan het resultaat-object.

Daarna wordt het resultaat-object opgesteld. Voor elk metadataveld wordt nagegaan welke waarde de hoogste prioriteit heeft (laagste index). Deze waarde zal dan opgenomen worden in het resultaat-object.

Als laatste wordt gekeken of het metadataveld 'apiDocumentation' is ingevuld. Als dit het geval is, dan bevat deze een link naar de api documentatie. Als in de constructor `true` werd meegegeven als waarde voor `followDocumentationLink`, dan zal deze link een de array subjectURLs toegevoegd worden en zal deze URL ook in de fetch-methode gestoken worden. Als de documentatielink niet dient gevolgd te worden of als er geen waarde voor is, dan wordt de callback opgeroepen en het resultaat-object daarin meegegeven.