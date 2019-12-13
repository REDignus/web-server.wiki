# Login

Request url:

    https://redignus.it/api/v1/login

Tipo di richiesta:

    POST

Tipo di risposta:

    JSON

## Parametri


 Variabile | Obbligatoria | Descrizione | Tipo | Esempio 
--|--|--|--|--
 `cfscuola` | Si | Codice Fiscale della scuola | `int` | `"cfscuola": "97567360587"` 
 `username` | Si | Username dell' account AXIOS | `int` | `"username":"123456"` 
 `password` | Si | Password dell' account AXIOS | `string` | `"password":"yourpass"` 

## ESEMPIO JSON
 `{
  "cfscuola": "97567360587",
  "username": "123456",
  "password": "yourpass"
}`

***

# RISPOSTA 

    {
    "cookies": "eyJfX0FudGlYc3JmVG9r...trrtergdgdU4OTc0ZDJjm1wIn0=",
    "postREFamilyData": "eyJuYW1lIjpbrtyryrhfg...zj1cImhpZGRlblwiIG5hbWU9XCJfX1Z=",
    "QuadrimestreFTAll":{
        "selected": "FT01",
        "0": "FT02"
    },
    "getStudentId":[
    {
        "num": "0",
        "qualcosa": "0",
        "id": "00005132",
        "name": "Rossi Mario"
    }
    ],
    "expire": 1576252753
    }

## Significato

### Intero JSON:
 Variabile |  Descrizione | Tipo 
--|--|--
 `cookies` |  cookies generati nella sessione | `Base64` 
 `postREFamilyData` | Dati necessari per il funzionamento* | `Base64` 
 `QuadrimestreFTAll` |  Contiene i dati del quadrimestre | `Array` 
 `getStudentId` | Contiene i dati alunno | `Array`
 `expire` | Durata della sessione | `int`

_*Questo tipo di dati sono obbligatori poiché quando si va a eseguire una richiesta su i server Axios, essi si rifiutano di rispondere almeno che questi dati non siano presenti._

## 

### QuadrimestreFTAll:
_Indica la lista dei quadrimestri disponibili in questo anno scolastico_

Variabile | Descrizione | Tipo | Esempio
--|--|--|--
`selected` | Il quadrimestre di base | `string` | "FT01"
`0` | Il quadrimestre successivo diponible | `String` | "FT02"
`n` | Il quadrimestre successivo(n) diponible | `String` | "FTn"

## 

### getStudentId:
_Dati relativi agli alunni presenti sull'account_

Variabile | Descrizione | Tipo | Esempio
--|--|--|--
`num` | Identificativo alunno relativo all'account | `int` | "0"
`qualcosa` | Non lo sappiamo (axios lo ha messo) | `int(?)` | "0"
`id` | Identificativo Univoco dell'alunno | `int` | "00004534"
`name` | Nome alunno | `string` | "Rossi Mario"
