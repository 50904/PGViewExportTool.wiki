# Sovelluksen vaatimat kirjastot ja moduulit

Sovellus käyttää Qt:n työkaluja käyttöliittymän muodostamiseen. Ne asennetaan komennolla: `pip install PySide6`.

Tietokantayhteyksien muodostaminen ja transaktioihin käytetään Psycopg-kirjastoa, joka asennetaan komennolla: `pip install psycopg2`.
Sovelluksen vaatimat kirjastot voidaan myös asentaa `requirements.txt`-tiedoston avulla kommennolla `pip instaal -r requirements.txt`.

Tiedosto näyttää suraavalta:
```
psycopg2==2.9.10
PySide6==6.9.0
PySide6_Addons==6.9.0
PySide6_Essentials==6.9.0
shiboken6==6.9.0

```

Sovellus käyttää TiVi20Oa:n aiemmin luomia moduuleja. Ne ilmenevät seuraavasta taulukosta:

| Moduuli | Käyttötarkoitus | 
|---|---|
`dbOperations.py` | Tietokantaobjektien käsittely
`ui.template.py` | Mallinne pääohjelmalle

## Sovelluksen kirjastot, moduulit ja tiedostot
Sovellus koostuu seuraavista tiedostoista ja hakemistoista:

| Hakemisto tai tiedosto | Käyttötarkoitus |
|---|---|
`exportTool.py` | Varsinainen sovellus
`exportTool.ui` | Sovelluksen käyttöliittymä qml-pohjainen käyttöliittymä
`exportTool_ui.py` | Käyttöliittymä python-kielellä

## Sovelluksen käyttämät kyselyt
Sovellus hakee tietokannan `information_schema`-nimiavaruudesta tietoja tietokantaan kuuluvista objekteista. Tietokanna taulut ja näkymät on listattu järjestelmätauluun `tables`. 

Käyttäjätaulut (user tables) ja näkymät (user view) saadaan selville seuraavalla kyselyllä:

```sql
SELECT table_name, table_type
	FROM information_schema.tables
		WHERE table_schema NOT IN ('information_schema', 'pg_catalog');
```
Järjestelmätaulut (system tables) ja -näkymät sijaitsevat `information_schema` ja `pg_catalog` nimiavaruuksissa eli skeemoissa. Ne on rajattu kyselyn ulkopuolelle alikyselyllä NOT IN
Tietokannassa olevien taulujen ja näkymien tyypit saadaan selvitettyä seuraavalla kyselyllä:

```sql
SELECT DISTINCT table_type
	FROM information_schema.tables
		WHERE table_type NOT IN ('information_schema', 'pg_catalog');
```
`DISTINCT`-määre näyttää arvon vain kerran.

# CSV-tiedostojen muodostaminen

CSV-tiedostot (Comma Separated Values) ovat yksi tärkeimmistä siirtomuodoista, kun tietoja viedään tietokannoista muihin ohjelmiin tai tuodaan
muista soveluksista tietokantaa. Koska maailmassa on kaksi desimaalierotin järjestelmää: desimaalipilkku `,` tai desimaalipiste `.`, CSV-tiedostossa
erotin merkkinä arvojen välillä on joko pilkku `,` (kun käytetään desimaalipistettä) tai puolipiste `;` (kun käytetään desimaalipilkkua). Joissakin
yhteyksissä käytetään erottimena sarkainta `\t` tai jotain aivain muuta merkkiä, kuten pystyviivaa `|`.

Tietokannasta luettu data on yleensä listamuotoista, josta on helppo muodostaa CSV-tiedostoja käyttämällä **for-in**-silmukoista. Seuraavassa esimerkissä
muodostetaan CSV-tiedoston otsikot:

```python

    def createCSVdata(self, separator=';', textIdentifier='"'):

        # Luodaan CSV-tiedoston otsikot
        headerRow = ''
        for item in self.columnNamesList:
            headerRow = headerRow + item + separator

        # Poistetaan ostsikkorivin viimeinen erotinmerkki
        headerRow = headerRow [:-1] # Poistetaan viimeisen sarakkeen jälkeen tuleva erotinmerkki
        headerRow = headerRow + '\\n' # Lisätään rivinvaihto

        # Luodaan datarivit
        dataRows = ''
        dataRow = ''
        for row in self.resultSet:
            for columnValue in row:
                print('Sarake', columnValue)
                columnValue = str(columnValue)
                dataRow = dataRow + columnValue + separator 
            dataRows = dataRows[:-1] # Poistetaan viimeinen erotimerkki
            dataRows = dataRows + dataRows + '\\n' # Lisätään rivinvaihtomerkki

       

        print('Otsikot:', headerRow)
        print('Data', dataRows) 

```