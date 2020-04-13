Welcome to the covid19italia_api wiki!
Al momento sono attive qui https://covid19italiahelp.herokuapp.com/

Tutti i dati sono archiviati come JSON [qui](https://raw.githubusercontent.com/emergenzeHack/covid19italia_data/master/issuesjson.json).

Le API sono un modo semplice di interrogare i dataset i cui elementi hanno questo formato.

`
* issue: {
* * body: ".....", -> segnalazione da form con tutti i campi in formato YAML
* * created_at: "2020-04-12T03:32:01+00:00", -> data di ricezione della segnalazione
* * data: { -> tutti i dati della segnalazione
Descrizione: "....",
Email: "...",
Link: "...",
...
},
* id: 598401806, -> id numerico della segnalazione
* image: null, -> immagine della segnalazione
* labels: "["Consegne e commissioni", "accettato", "form"]", -> categorie della segnalazione
* lat: "45.6003909", -> latitudine
* lon: "10.4879152", -> longitudine
* milestone: null,
* provincia: "Brescia", -> Provincia della segnalazione
* regione: "Lombardia", -> Regione della segnalazione
* title: "Trattoria Pegaso specialità di pesce e carne, consegna a domicilio #Gavardo #Brescia", -> Titolo della segnalazione
* updated_at: "2020-04-12T13:38:18+00:00", -> data di aggiornamento della segnalazione
* url: "https://github.com/emergenzeHack/covid19italia_segnalazioni/issues/2414" -> link dell'issue Github alla segnalazione
},
* number: 2414, -> numero dell'issue Github relativo alla segnalazione
* state: "open", -> stato della segnalazione
* title: "Trattoria Pegaso specialità di pesce e carne, consegna a domicilio #Gavardo #Brescia"` -> Titolo della segnalazione

Di seguito i metodi implementati per interrogare i dati. 
## GET
- [https://covid19italiahelp.herokuapp.com/reports/](https://covid19italiahelp.herokuapp.com/reports) Prende tutti i report accettati dal progetto e ne mostra i dati in formato JSON.

- [https://covid19italiahelp.herokuapp.com/reports/](https://covid19italiahelp.herokuapp.com/reports) + "/data_field"
dove "data_field" è uno dei campi che si possono trovare in ogni report [in questo datateset](https://raw.githubusercontent.com/emergenzeHack/covid19italia_data/master/issuesjson.json) mostra i report che hanno "data_field" specificato e tutte le informazioni relative
Ad esempio: [https://covid19italiahelp.herokuapp.com/reports/Provincia](https://covid19italiahelp.herokuapp.com/reports/Provincia) restituisce tutti i report con il campo Provincia.

- [https://covid19italiahelp.herokuapp.com/reports/](https://covid19italiahelp.herokuapp.com/reports) + "/data_field/data_value" dove "data_field" è uno dei campi che si possono trovare in ogni report [in questo datateset](https://raw.githubusercontent.com/emergenzeHack/covid19italia_data/master/issuesjson.json) mostra i report che hanno "data_field"="data_value" tutte le informazioni relative.
Ad esempio: [https://covid19italiahelp.herokuapp.com/reports/Provincia/Bergamo](https://covid19italiahelp.herokuapp.com/reports/Provincia/Bergamo) restituisce tutti i report della provincia di Bergamo.


### Per avviare in locale: python3 app.py
