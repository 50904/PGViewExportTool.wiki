# DBOPERATIONS-module

`dbOperations.py` on moduuli, joka tarjoaa perustyökalut tietokannan objektien käyttämiseen. Se sisältää seuraavat luokat:

| Luokka | Käyttötarkoitus |
|---|---|
`DbConnection` | Muodostaa yhteyden tietokantaan ja mahdollistaa datan CRUD (Create, Read, Update, Delete)

## DbConnection-luokka
Luokan avulla luodaan yhteysolio, jonka metodien avulla voidaan lisätä, lukea, muokata ja poistaa tietokannan tauluista.

### Muodostin

Konstruktorimetodi: `dbconnection = DbConnection(settingsDictionary)`, jossa _settingsDictionary_ on tietokannan yhteysmerkkijonoon tarvittavat tiedot avain-arvo-pareina.


```python
   settingsDictionary = {'server': 'localhost',
                      'port': '5433',
                      'database': 'testaus',
                      'userName': 'postgres',
                      'password': 'Q2werty'}
   dbconnection = DbConnection(settingsDictionary)
```
Palvelimen nimenä `server` voi käyttää palvelimen nimeä tai IP-osoitetta.

### Ominaisuudet

### Metodit 