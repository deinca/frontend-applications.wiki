# Aantekeningen

## Arrow function =>
Een arrow function is een simpele manier om een functie aan de maken zonder de keyword "function",  acolades {} en de `Return` te gebruiken.

Voorbeeld:

**Geen => Function**
`var magic = function() {
  "use strict";
  return new Date();
};`

**Wel => Function**
`const magic = () => new Date()

magic();`