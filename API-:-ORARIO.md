# Orario

    Request URL: https://redignus.it/api/v1/orario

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

_*<sup>1</sup> Questo tipo di dati sono obbligatori poiché quando si va a eseguire una richiesta su i server Axios, essi si rifiutano di rispondere almeno che questi dati non siano presenti._

_*<sup>2</sup> Il parametro sarà rappresentato da un array con all'interno presenti i parametri dello studente scelto  <br>
`{"num": "0", "qualcosa": "0", "id": "0002344", "name": "Rossi Mario"}`_ [Referenza getstudentid](https://github.com/REDignus/web-server/wiki/API-:-LOGIN#getstudentid)


***
# RISPOSTA

```
[
   {
      "schedule":[ ... ],
      "date":{ ... }
   },
   {
      "schedule":[ ... ],
      "date":{ ... }
   }
]
```

## Significato

### Intero JSON:
 Variabile |  Descrizione | Tipo 
--|--|--
 `schedule` |  Array contenente i dettagli del giorno | `array` 
 `date` | Informazioni sul giorno e data della settimana | `array` 

## 

### Date:
```
"date":{
   "day":"Venerdi",
   "date":"13\/12\/2019"
}
```


 Variabile |  Descrizione | Tipo 
--|--|--
 `date` |  data del giorno della settimana| `string` 
 `day` | giorno della settimana | `string` 


## 

### Schedule:
```
"schedule":[
  {
    "schedule":[
      {
        "teachers":"ANGUGGIO MAROLLI",
        "subject":"SISTEMI E RETI"
      }
      ],
     "info":{
        "start":"00:00 ",
        "end":" 00:00 "
      }
  },
```

 Variabile |  Descrizione | Tipo 
--|--|--
 `schedule` |  data del giorno della settimana| `array` 
 `info` | giorno della settimana | `array` 

## 

### Schedule:
```
"schedule":[
  {
    "schedule":[
      {
        "teachers":"ANGUGGIO MAROLLI",
        "subject":"SISTEMI E RETI"
      }
      ],
     "info":{ ... }
  },
```

 Variabile |  Descrizione | Tipo 
--|--|--
 `teachers` |  Professore | `string` 
 `subject` | Materia | `string` 

## 

### Info:
```
"schedule":[
  {
    "schedule":[
      { ... }
      ],
     "info":{
        "start":"00:00 ",
        "end":" 00:00 "
      }
  },
```

 Variabile |  Descrizione | Tipo 
--|--|--
 `start` |  Inizio lezione | `string` 
 `end` | Fine lezione| `string` 

