Inhaltsverzeichnis 
1. [Sprint-Planning-Meeting](#Sprint-Planning-Meeting)
2. [Optimierung der Response Sätze](#Optimierung-der-Response-Sätze)
3. [User-Stories](#User-Stories)
4. [User Story: Menge](#Menge (Rezept modifizieren))
5. [User Story: Rezeptschritte vorlesen](#Rezeptschritte-vorlesen)
6. [User Story: Personenanzahl](#Personenanzahl)
7. [User Story: Kategorie auswählen](#Kategorie-auswählen)


# Sprint-Planning Meeting
[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/33)

Im Sprint 2 gilt es die aus dem Sprint-Planning Meeting verteilten Aufgaben chronologisch abzuarbeiten. Die Aufgaben umfassen weitere User Stories zu implementieren und den Skill zu erweitern.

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

Die aktuell geringe Testabdeckung bei Sonarqube lässt sich dadurch erklären, dass das übliche Testen  mithilfe von JUnit Tests, die alle unsere Teammitglieder gut beherrschen, bei den meisten Issues unmöglich war. Die Grundlage unserer Implementierung bilden die Handler-Klassen, die sich mithilfe von JUnit Tests nicht testen lassen. Die Arbeit mit Mock-Objekten, die es ermöglichen, Handler zu testen, wurde zwar angefangen,  aber es bleiben immer noch ungeklärte Problemstellen, die leider auch in der Praktikumsstunde nicht vollständig behoben werden konnten. 
 Des Weiteren sind wir zu der Schlussfolgerung gekommen, dass die Aufgabe, gute Testmethoden mithilfe von Mockobjeckten zu implementieren, viel Zeit in Anspruch nimmt, weil dafür viel neuer Stoff bearbeitet werden muss. Da diese Aufgabe von uns als ziemlich aufwändig eingeschätzt wurde, sind wir zu der Schlussfolgerung gekommen, dass sie sich parallel mit den von uns für den zweite nSprint gestellten Programmieraufgaben nicht erfüllen lässt. Für den nächten Sprint möchten wir daher ein separates Issue erstellen, der ausschließlich dem Testen mithilfe von Mockobjekten gewidmet ist. 
Nichtdestotrotz wurden die Issues selbstverständlich getestet. Das Testing wurde aber meist dynamisch über die Alexa Seite implementert und wird deswegen bei der Statischen Analyse bei Sonarcube nicht mitberücksichtigt.

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/42)

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/43)

---

### Menge (Rezept modifizieren)

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/30)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Menge|Als User will ich ein Rezept aufgrund einer gegebenen Menge einer Zutat modifizieren, um eine angepasste Zutatenliste zu erhalten.|* Rückgabe des korrekt modifizierten Rezepts|

Samples: 
* "{Zutat} auf {Menge} anpassen"
* "kann ich ein Rezept nach Zutaten aendern"

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint2/ModifyRecipeByUnitsIntent_sequence%20diagram.png)


### Rezeptschritte vorlesen

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/24)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Rezeptschritte vorlesen|Als User will ich das mir der Skill die Schritte eines Rezepts vorliest.|* Vorlesen der Schritte in richter Reihenfolge|

Samples: 
* "weiter"
* "kannst du mir die Rezeptschritte sagen"
* "welche Schritte muss ich befolge"
* "was fuer Schritte sind wichtig"

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint2/Sequenzdiagramm_Rezeptschritte_vorlesen.png)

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

Leider blieb diese UserStory in diesem Sprint unerledigt.

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint2/SetNumberOfPeopleIntentHandler.png)

### Kategorie auswählen

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/28)

|Name der User Story|User Story|Akzeptanzkriterien|
|---|---|---|
|Kategorie auswählen|Als User will ich ein Rezept anhand gegebener Kategorien auswählen.|* Rückgabe des gewählten Rezepts|

Leider blieb diese UserStory in diesem Sprint unerledigt.

![](https://github.com/sweIhm-ws2018-19/skillproject-di-3/blob/master/sprint_ressources/sprint1/SelectCategory_sequenceDiagram.png)

Samples:
* "Filter nach Kategorie {Category}",
* "Ich haette gerne Rezpte der Kategorie {Category}",
* "Sage mir alle Rezepte der Kategorie {Category}",
* "Kannst du die Rezepte der Kategorie {Category} vorlesen"

*Diese User-Story wurde bedauernswerterweise genauso wie die User-Story "Personenanzahl" nicht erfolgreich während des zweiten Sprints abgeschlossen, da es im Rahmen der Toolchain derartige Ausfälle gab, dass bis kurz vir Ende nicht getestet werden konnte und daher die Implementierung dieser Methode vorerst auf dem Branch bleibt*