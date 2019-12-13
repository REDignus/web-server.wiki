# Orario

    Request URL: https://redignus.it/api/v1/orario

Tipo di richiesta:

    POST

Tipo di risposta:

    JSON

## Parametri

 Variabile | Obbligatoria | Descrizione | Tipo | Esempio 
--|--|--|--|--
 `postREFamilyData` | Si | Dati necessari per il funzionamento* | `Base64` | `"postREFamilyData": "eyWyI8...G5hbWJfX1="` 
 `QuadrimestreFT` | Si | Indica il quadrimestre a cui si vuole fare riferimento | `string` | `"QuadrimestreFT": "FT01"` 
 `StudentId` | Si |  | `Base64` | `"password":"yourpass"` 
 `cookies` | Si | | `Base64` | `""`

_*Questo tipo di dati sono obbligatori poiché quando si va a eseguire una richiesta su i server Axios, essi si rifiutano di rispondere almeno che questi dati non siano presenti._
   