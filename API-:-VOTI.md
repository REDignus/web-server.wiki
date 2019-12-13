# Voti

Request url:

    https://redignus.it/api/v1/voti

Tipo di richiesta:

    POST

Tipo di risposta:

    JSON

## Parametri

 Variabile | Obbligatoria | Descrizione | Tipo | Esempio 
--|--|--|--|--
 `postREFamilyData` | Si | Dati necessari per il funzionamento _*<sup>1</sup>_ | `Base64` | `"postREFamilyData": "eyWyI8...G5hbWJfX1="` 
 `QuadrimestreFT` | Si | Indica il quadrimestre a cui si vuole fare riferimento | `string` | `"QuadrimestreFT": "FT01"` 
 `StudentId` | Si | Indica l'array dello studente a cui si vuole fare riferimento _*<sup>2</sup>_ | `Array` | Vedi punto *<sup>2</sup> 
 `cookies` | Si | Cookies generati nella sessione | `Base64` | `"cookies": "eyJAe8...AHEeghae="`
 `materia` | No | Filtra per materia | `string` | `"materia": "MATEMATICA"`

_*<sup>1</sup> Questo tipo di dati sono obbligatori poiché quando si va a eseguire una richiesta su i server Axios, essi si rifiutano di rispondere almeno che questi dati non siano presenti._

_*<sup>2</sup> Il parametro sarà rappresentato da un array con all'interno presenti i parametri dello studente scelto  <br>
`{"num": "0", "qualcosa": "0", "id": "0002344", "name": "Rossi Mario"}`_ [Referenza getstudentid](https://github.com/REDignus/web-server/wiki/API-:-LOGIN#getstudentid)



***
# RISPOSTA

```
[
   {
      "date":"05\/12\/2019",
      "topic":"MATEMATICA",
      "type":"Orale",
      "realVote":"7,00",
      "vote":"7",
      "target":"",
      "comment":"",
      "teacher":"ARCIBALDO MAROTTI"
   },
   { }
]
```

 Variabile |  Descrizione | Tipo 
--|--|--
 `date` | Data in cui è stato assegnato il voto | `string` 
 `topic` | Materia | `string` 
 `type` | Tipologia di voto (orale, scritto..) | `string` 
 `realVote` | Voto senza caratteri speciali (+,-) | `float`
 `vote` | Voto assegnato | `string`
 `target` | Obiettivo | `string`
 `comment` | Commento | `string`
 `teacher` | Professore | `string`