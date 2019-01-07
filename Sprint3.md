Inhaltsverzeichnis 
1. [Sprint-Planning-Meeting](#Sprint-Planning-Meeting)
2. [Abschlusspräsentation](#Abschlusspräsentation)
3. [Mockito Tests](#Mockito-Tests)
4. [Sonarqube](#Sonarqube)
5. [User Stories](#User-Stories)  
5.1 [Personenanzahl](#Personenanzahl)  
5.2 [Kategorie auswählen](#Kategorie-auswählen)  
5.3 [Favoriten auswählen](#Favoriten-auswählen)  
5.4 [Rezept modifizieren](#Rezept-modifizieren)  
5.5 [Rezept favorisieren](#Rezept-favorisieren)  
5.6 [Zutatenliste vorlesen](#Zutatenliste-vorlesen)

# Sprint-Planning Meeting

Im dritten und letzten Sprint gilt es ein abgerundetes Programm zu erstellen, welches ausgiebig getestet wurde und weitestgehend fehlerfrei funktioniert. Dieses wird dann im Rahmen einer Abschlusspräsentation vorgestellt.

**Sprintziel:** Alle übrig geblieben User-Stories vervollständigen, diese Testen und das Ganze bzgl. Konventionen und Funktionalität abrunden.

## Abschlusspräsentation

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/54)

Innerhalb dieser Präsentation werden ein [Anwendunsfalldiagramm](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/45) sowie ein [Fachklassendiagramm](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/58) vorgestellt, welche sowohl die Funktionalität als auch den internen Aufbau zeigen. 

## Mockito Tests

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/52)

Um nicht nur die einzelnen Funktionalitäten des Kochbuchs zu testen, sondern ganze Handler, wurden Mockito Tests hinzugefügt.

## Sonarqube

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/55)

Sonarqube ist eine Plattform für statische Code-Analyse.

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

### Favoriten auswählen

[zum Issue](

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Favoriten auswählen|Als User will ich ein Rezept aus meiner Favoritenliste auswählen.|* Rückgabe des gewählten Rezepts|

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint1/SelectRecipeByFavorite_SequenceDiagram.png)

Samples:
* "ich möchte meine Favoriten vorlesen lassen"
* "welche Favoriten kann ich wählen"
* "lese mir meine Favoriten vor"

### Rezept modifizieren

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/23)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Rezept modifizieren|Als User will ich ein Rezept auswählen, um es zu modifieren.|* Rückgabe des modifizierten Rezepts<br>* Speichern des Rezepts|



### Rezept favorisieren

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/22)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Rezept favorisieren|Als User will ich ein Rezept auswählen, um es zu bewerten.|* Erfolgreiches Speichern eines Rezepts|

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint2/SaveRecipeToFavoriteHandler.png)

* "ich moechte ein Rezept favorisieren"
* "ich habe einen Favoriten"
* "speicherst du einen Favorit fuer mich"


### Zutatenliste vorlesen

*Diese User Story wurde anstelle der Timer-Funktion hinzugefügt*

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Rezept favorisieren|Als User will ich dich Zutatenliste auswählen, um alle Zutaten in ihrer Menge zu erhalten|* Erfolgreiche Rückgabe der Zutatenliste|

* "welche Zutaten brauche ich",
* "was fuer Zutaten werden benoetigt",
* "sag mir alle Zutaten",
* "Zutatenliste vorlesen"