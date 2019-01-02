Inhaltsverzeichnis 
1. [Sprint-Planning-Meeting](#Sprint-Planning-Meeting)
2. [Abschlusspräsentation](#Abschlusspräsentation)
3. [User Stories](#User-Stories)  
3.1 [Personenanzahl](#Personenanzahl)  
3.2 [Kategorie auswählen](#Kategorie-auswählen)

# Sprint-Planning Meeting

Im dritten und letzten Sprint gilt es ein abgerundetes Programm zu erstellen, welches ausgiebig getestet wurde und weitestgehend fehlerfrei funktioniert. Dieses wird dann im Rahmen einer Abschlusspräsentation vorgestellt. Bei den Tests kommen im dritten Sprint vor allem die [Mockito-Tests](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/52) hinzu, mit welchem die Handler als Ganzes getestet werden können. 

**Sprintziel:** Alle übrig geblieben User-Stories vervollständigen, diese Testen und das Ganze bzgl. Konventionen und Funktionalität abrunden.

## Abschlusspräsentation

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/54)

Innerhalb dieser Präsentation werden ein [Anwendunsfalldiagramm](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/45) sowie ein [Fachklassendiagramm](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/58) vorgestellt, welche sowohl die Funktionalität als auch den internen Aufbau zeigen. 

## User Stories

### Personenanzahl

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/29)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Personenanzahl|Als User will ich ein Rezept aufgrund abweichender Anzahl an Personen modifizieren, um eine angepasste Zutatenliste zu erhalten.|* Rückgabe des korrekt modifizierten Rezepts|

Samples:
* "Ich moechte das Rezept fuer {Number} Leute kochen",
* "Kannst du das Rezept fuer {Number} Personen vorlesen",
* "Sage mir das Rezept fuer {Number} Personen",
* "Sage mir das Rezept fuer {Number} Person",
* "Ich möchte das Rezept fuer {Number} alleine kochen"

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint2/SetNumberOfPeopleIntentHandler.png)

### Kategorie auswählen

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/28)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Kategorie auswählen|Als User will ich ein Rezept anhand gegebener Kategorien auswählen.|* Rückgabe des gewählten Rezepts|

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint1/SelectCategory_sequenceDiagram.png)

Samples:
* "Filter nach Kategorie {Category}",
* "Ich haette gerne Rezpte der Kategorie {Category}",
* "Sage mir alle Rezepte der Kategorie {Category}",
* "Kannst du die Rezepte der Kategorie {Category} vorlesen"

