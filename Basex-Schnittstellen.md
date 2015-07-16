# REST (HTTP)

## Nützliche Funktionen für die REST Calls:

* Inhalte der 
 * Datenbank via db:list()
 * speziellen Ordner (z.B. "repo") via file:list()
* Allgemeine Pfadinformationen via db:system()
* Pfad-Umwandlung via  resolve-uri()

## Beispiel

[list-db-entries.xq](https://gist.github.com/mgaerber/4ae5a1c3d9bda19437fa)

[list-restxq-entries.xq](https://gist.github.com/mgaerber/d9a2d77ccfbe070a5c73)

## Doku

* http://docs.basex.org/wiki/Database_Module#db:system
* http://docs.basex.org/wiki/REST#POST_Method


# JAVA

## Links
https://github.com/BaseXdb/basex/blob/master/basex-examples/src/main/java/org/basex/examples/local/

## Beispiel

[ListDBEntries.java](https://gist.github.com/mgaerber/988a50ca64fb73c7c4c6)


## Infos von Christian:

Im Anhang findest du zwei etwas ausführlichere XQueries, die du
verwenden könntest, um alle Files einer Datenbank oder von RESTXQ auf
jeweils einer Ebene von BaseX anzufordern. Er sollte auch
längerfristig stabil bleiben und somit gut für die API eingesetzt
werden können (die relative Pfadauflösung ist aber noch etwas "iffy"
(gibt's wirklich), daher werde ich unsere file:resolve-path-Funktion
vielleicht mit einem $base-Argument erweitern. Im list-db-entries-Code
rufe ich außerdem count() und file:size() für jede Resource auf; das
könnte sich auch noch als zu langsam herausstellen


  

