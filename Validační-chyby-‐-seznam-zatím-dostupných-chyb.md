Při validační chybě obdržíme po provolání endpointu objekt se zprávou obsahující chybu a kod chyby např.: 
{
  "error": "Entity not found with Id: A7D8F8A",
  "code": "EntityNotFound"
}

Seznam možných chybových kódu a jejich HTTP kodu:
* EntityNotFound - 404
* UnprocessableException - 422
* NotImplemented - 501