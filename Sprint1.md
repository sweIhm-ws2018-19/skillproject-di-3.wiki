Inhaltsverzeichnis 
1. [Sprint-Planning-Meeting](#Sprint-Planning-Meeting)
2. [Programm Einstieg](#Programm-Einstieg)
3. [Fachklassendiagramm](#Fachklassendiagramm)
4. [User-Stories](#User-Stories)
5. [User Story: Rezeptkategorien vorlesen](#Rezeptkategorien-vorlesen)
6. [User Story: Kategorie auswählen](#Kategorie-auswählen)
7. [User Story: Direkt eingeben](#Direkt-eingeben)
8. [User Story: Favoriten auswählen](#Favoriten-auswählen)

# Sprint-Planning Meeting
[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/33)

Im Sprint 1 gilt es die aus dem Sprint-Planning Meeting verteilten Aufgaben chronologisch abzuarbeiten. Die Aufgaben umfassen zum einen, die Erstellung eines ersten sehr rudimentären Release, der es ermöglicht, das Programm an Endgeräten zu öffnen. Zum anderen sollen bereits erste funktionale Implementierungen erstellt werden, hierzu wurde ein Teil der User-Stories den Team-Mitgliedern zugewiesen.

**Sprintziel:** Der Einstieg in das Programm an Endgeräten, die Implementierung sowie Testung von 4 User-Stories. Erstellung der zu den User-Stories zugehörigen Sequenzdiagrammen.

## Programm Einstieg
[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/37)

In diesem Teil wurden die Rahmenbedingugen (**Handler**) so angepasst, dass wir den Alexa Skill für unser später vollständiges Programm starten können.

## Fachklassendiagramm

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/36)

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint1/AnalyseKlassenmodell.png)
      
Das überarbeite Fachklassendiagramm wird als Orientierung für die funktionale Implementierung der User-Stories genutzt.

## User-Stories

Im Folgenden sind die einzelnen User-Stories beschrieben, Ideen und Anregungen wurden jedoch zuvor und währenddessen besprochen.

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/34)

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/35)

---

### Rezeptkategorien vorlesen

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/20)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Rezeptkategorien vorlesen|Als User will ich das mir der Skill die vorhandenen Kategorien vorliest, um daraus eine auswählen zu können.|* Vorlesen aller vorhandenen Kategorien|

Samples: 
* "welche Kategorien gibt es"
* "was für Kategorien stehen zur Auswahl"
* "sag mir alle Kategorien"

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint1/TellMeCategoriesIntent_sequence%20diagram.png)

### (Kategorie auswählen)

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/28)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Kategorie auswählen|Als User will ich ein Rezept anhand gegebener Kategorien auswählen.|* Rückgabe des gewählten Rezepts|

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint1/SelectCategory_sequenceDiagram.png)

*Diese User-Story wurde bedauenswerterweise im Rahmen des Sprint 1 nicht vollständig implementiert, zwar wurde der interne Code, ein Sequenzdiagramm sowie eine Testabdeckung geschrieben, jedoch fehlen die zugehörigen Intenthandler sowie die JSON Implementierung. Infolgedessen wandert das zugehörige Issue zurück in den Product-Backlog und wird im nächsten Sprint vervollständigt* 

### Direkt eingeben

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/27)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|direkt eingeben|Als User will ich ein Rezept mittels direkter Eingabe auswählen.|* Rückgabe des gewählten Rezepts|

Samples:
* "Ich möchte das Rezept {Recipe} anhören"
* "Ich hätte gerne das Rezept {Recipe}"
* "Kannst du das Rezept {Recipe} vorlesen"
* "Ich möchte {Recipe} kochen"

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint1/SelectRecipeByName_sequenceDiagram.png)

### Favoriten auswählen

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/26)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Favoriten auswählen|Als User will ich ein Rezept aus meiner Favoritenliste auswählen.|* Rückgabe des gewählten Rezepts|

Samples:
* "ich möchte meine Favoriten vorlesen lassen"
* "welche Favoriten kann ich wählen"
* "lese mir meine Favoriten vor"

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint1/SelectRecipeByFavorite_SequenceDiagram.png)
