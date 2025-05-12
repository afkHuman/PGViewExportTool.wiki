# Sovelluksen vaatimat kirjastot ja moduulit

Sovellus käyttää Qt:n työkaluja käyttöliittymän muodostamiseen. Ne asennetaan komennolla: `pip install PySide6`.

Tietokantayhteyksien muodostmaiseen ja transaktioihin käytetään Psycopg-kirjastoa, joka asennetaan komennolla: `pip install psycopg2`.
Sovelluksen vaatimat kirjastot voidaan myös asentaa `requirements.txt`-tiedoston avulla komennolla: `pip install -r requirements.txt`

```
psycopg2==2.9.10
PySide6==6.9.0
PySide6_Addons==6.9.0
PySide6_Essentials==6.9.0
shiboken6==6.9.0
```

Sovellus käyttää TiVi20Oa:n aiemmain luomia moduuleja. Ne ilmenevät seuraavasta taulukosta:

| Moduuli | Käyttötarkoitus |
|---|---|
`dbOperations.py` | Tietokantaobjektien käsittely
`uiTemplate.py` | Malline pääohjelmalle

## Sovelluksen kirjastot, moduulit ja tiedostot
Sovellus koostuu seuraavista tiedostoista ja hakemistoista:

| Hakemisto tai tiedosto | Käyttötarkoitus |
|---|---|
`exportTool.py` | Varsinainen sovellus
`exportTool.ui` | Sovelluksen käyttöliittymä qml-pohjainen käyttöliittymä
`exportTool.ui.py` | Käyttöliittymä python-kielellä