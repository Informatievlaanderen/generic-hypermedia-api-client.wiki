## Constructor

Een constructor van een CRUDHandler verwacht **1** argument:
* _crudCallback_ **(verplicht)** = een callback die in de onEnd-methode zal worden opgeroepen.

```typescript
const client = new ApiClient(null);
const crud = new CRUDHandler({
        crudCallback: (crud) => { console.log(crud) }
});
```

De _callback_ geeft een array van objecten terug. Het volstaat om `console.log(crud)` te doen om de inhoud van de array te bekijken.

## onFetch-methode

In deze methode wordt gekeken naar de HTTP headers van de respons. Er wordt op zoek gegaan naar de `Allow` header. Als deze aanwezig is, dan worden meteen alle _operaties_ gevonden die worden toegelaten op deze URL.

## onQuad-methode

In deze methode wordt de quad meteen verwerkt. Als de quad data bevat, dan wordt eerst gekeken of het subject van deze quad aanwezig is in de array _nodeQuads_. Op die manier weten we zeker dat we over de juiste data beschikken. Als het subject dus aanwezig is, dan wordt de data van deze quad in een tijdelijk object _crudOperations_ gestoken.

Indien deze niet gevonden wordt, dan wordt de data in een tijdelijk object (_unidentifiedQuads_) gestoken waar data terecht komt waarvan hun subject nog niet gekend is.

## checkPredicates-methode

In deze methode worden het predicaat van elke quad gecontroleerd. Men gaat op zoek naar een `hydra:operation`, `hydra:method` en `hydra:expects` predicaat. Bij het ontdekken van het `hydra:operation` predicaat wordt deze quad in een aparte array opgeslagen, _nodeQuads_.

Indien de andere 2 predicaten ontdekt worden, wordt de callback van deze methode opgeroepen met de _object.value_ van deze quad.

## onEnd-methode

Als eerste wordt nagegaan of er nog data in _unidentifiedQuads_ waarvan hun subject nu wel gekend is en dus in _nodeQuads_ zit. Als dit het geval is, dan wordt het object verplaatst naar het ander tijdelijk object _crudOperations_.

Daarna wordt alle data uit het tijdelijk object _crudOperations_ gehaald en wordt deze teruggegeven naar de client als een array. De array bevat objecten van de volgende vorm:
* `{ expects: '...', method: '...'}`
* `{ method: '...' }`

Immers niet voor iedere methode zal een `hydra:expects` gedefinieerd zijn. De client kan er wel van uitgaan dat in elk object de key `method` aanwezig zal zijn.