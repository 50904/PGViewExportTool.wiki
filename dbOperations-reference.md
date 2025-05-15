# DBOPERATIONS-module

`dbOperations.py` on moduuli, joka tarjoaa perustyökalut tietokannan objektien käyttämiseen. Moduuli perustuu `PsycoPG2`-kirjastoon se sisältää seuraavat luokat:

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

| Ominaisuudet (kenttä) | Sisältö |
|---|---|
`self.server` | Palvelimen nimi tai IP-osoite
`self.port` | Palvelimen käyttämä porttinumero
`self.databaseName`  | Tietokannan nimi
`self.userName` | Käyttäjätunnus
`self.password` | Tunnukseen liiitetty salasana
`self.connectionString` | Edellisistä tiedoista muodostettu yteysmerkkijono

### Metodit 

Luokasta muodostetuilla olioilla on seuraavat metodit

Metodit
Luokasta muodostetuilla olioilla on seuraavat metodit

Metodit:

* `addToTable(self, table: str, data: dict) -> None` : Lisää tauluun table tiedot sanakirjasta _dict_

* `deleteRowsFromTable(self, table, criteriaColumn, criteriaValue) -> None` : Poistaa taulusta table rivit , joissa sarakkeen criteriaColumn arvo on _criteriaValue_

* `filterColumsFromTable(self, table: str, columns: list, filter:str) -> list | None` : Lukee taulusta _table_ ehdot _criteria_ täyttävät rivit _columns_

* `getPgTimestamp(self) -> str` : Hakee tietokantapalvelimelta aikaleiman ja muuntaa sen Python-muotoon

* `modifyTableData(self, table: str, column: str, newValue, criteriaColumn: str, criteriaValue) -> None` : Muokataan taulun _table_ sarakkeen _colunm_ 
arvoksi _newValue_, kun ehtosarkkeen _criteriaColumn_ arvona on _criteriaValue_

* `readAllColumnsFromTable(self, table: str) -> list | None` : Lukee taulun _table_ kaikkien sarakkeiden tiedot

* `readColumsFromTable(self, table: str, columns: list) -> list` : Lukee taulusta _table_ listana _columns_ annettujen sarakkeiden tiedot

* `updateBinaryField(self, table: str, column: str, criteriaColumn: str, criteriaValue, data) -> None` : Päivitetään taulun _table_ binäärisaraketta _column_, kun ehtosarakkeen _criteriaColumn_ arvona on _criteriaValue_, binääritieto on data-argumenttina
 
### addToTable
`addToTable(self, table: str, data: dict)`-metodilla lisätään sanakirjan tiedot taulun uudeksi tietueeksi. Sanakirjan avaimet ovat samat, kuin taulun sarakkeiden nimet. Seuraavassa esimerkissä lisätään tauluun `asiakas` sarakkeiden `etunimi` ja `sukunimi` arvot

Esimerkki:

```python
settingsDictionary = {'server': 'localhost',
                      'port': '5432',
                      'database': 'testaus',
                      'userName': 'postgres',
                      'password': 'Q2werty7'}

dbconnection = dbOperations.DbConnection(settingsDictionary)
dbconnection.addToTable('asiakas', {'etunimi': 'Erkki', 'sukunimi': 'Esimerkki'})
```

### readAllColumnsFromTable
Metodi palauttaa taulun rivin monikkona (tuple). Jos tulosjoukossa (resultset) on useita rivejä niistä modostuu lista (list)

```python
dbconnection2 = dbOperations.DbConnection(settingsDictionary)
asiakasLista = dbconnection2.readAllColumnsFromTable('asiakas')
print(asiakasLista)
```

Esimerkin koodi tulostaa seuraavat tiedot: `[('Erkki', 'Esimerkki'), ('Essi', 'Esimerkki')]`
