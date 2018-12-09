Inhaltsverzeichnis 
1. [Sprint-Planning-Meeting](#Sprint-Planning-Meeting)
2. [Optimierung der Response Sätze](#Optimierung-der-Response-Sätze)
3. [User-Stories](#User-Stories)
4. [User Story: Menge](#Menge (Rezept modifizieren))
5. [User Story: Personenanzahl](#Personenanzahl)
6. [User Story: Kategorie auswählen](#Kategorie-auswählen)


# Sprint-Planning Meeting
[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/33)

Im Sprint 1 gilt es die aus dem Sprint-Planning Meeting verteilten Aufgaben chronologisch abzuarbeiten. Die Aufgaben umfassen weitere User Stories zu implementieren und den Skill zu erweitern.

**Sprintziel:** Der Einstieg in das Programm an Endgeräten, die Implementierung sowie Testung von 4 User-Stories. Erstellung der zu den User-Stories zugehörigen Sequenzdiagrammen.

## Optimierung der Response Sätze
[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/39)

Zur besseren Übersicht und Wartbarkeit der Responsesätze wurde eine Klasse "PhrasesForAlexa" implementiert, die alle Responsesätze für den Skill beinhaltet und somit von einer Stelle aus gewartet werden können.

## Fachklassendiagramm

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/45)

![]() // Grafik folgt
      
Das überarbeite Fachklassendiagramm wird als Orientierung für die funktionale Implementierung der User-Stories genutzt.

## User-Stories

Im Folgenden sind die einzelnen User-Stories beschrieben, Ideen und Anregungen wurden jedoch zuvor und währenddessen besprochen.

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/42)

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/43)

---

### Menge (Rezept modifizieren)

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/30)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Menge|Als User will ich ein Rezept aufgrund einer gegebenen Menge einer Zutat modifizieren, um eine angepasste Zutatenliste zu erhalten.|* Rückgabe des korrekt modifizierten Rezepts|

Samples: 
* "{Zutat} anpassen"
* "kann ich ein Rezept nach Zutaten aendern"

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint2/ModifyRecipeByUnitsIntent_sequence%20diagram.png)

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
* "Ich haette gerne Rezpte der Kategoire {Category}",
* "Sage mir alle Rezepte der Kategorie {Category}",
* "Kannst du die Rezepte der Kategire {Category} vorlesen"