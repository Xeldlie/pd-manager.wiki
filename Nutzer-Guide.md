Dieser Guide soll eine Übersicht über alle Funktionalitäten des Projekttage-Managers geben.

# Beschreibung

Dieses Tool soll Lehrkräfte bei der Organisation und Planung von Projekttagen unterstützen. Aktuell befindet es sich in einer Prototyp-Phase, in der ein Großteil der geplanten Funktionalitäten noch nicht implementiert wurde. In der unteren Liste bekommen Sie eine kurze Übersicht aller geplanter und existierender Funktionen.

# Liste geplanter und implementierter Funktionalitäten

| Funktionalität | Status |
| --- | --- |
| Registrierung als Lehrkraft | TBD |
| [Login](#login) | Fertig |
| [Navigation](#navigation) | Fertig |
| [Projekte erstellen und aktualisieren](#projekte) | WIP |
| [Schüler:innen in Projekte einteilen](#schülerinnen-einteilen) | WIP |
| Kalender erstellen und aktualisieren | TBD |
| Aufgaben erstellen und aktualisieren | TBD |
| Ein Dashboard, um eine schnelle Übersicht zu bekommen | TBD |
| Übersichten als PDF exportieren | TBD |
| Kalender als ics exportieren | TBD |
| Deutsche Lokalisierung | TBD |

# Funktionalitäten

## Login

Bevor der Manager genutzt werden kann, muss man sich einloggen:

![Login](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_login.png)

Aktuell gibt es auf der Website keine Möglichkeit, sich zu registrieren. Der Systemadministrator muss neue Nutzer direkt in die Datenbank einfügen.

Es ist geplant, Registrierungen zu ermöglichen, die durch Administratoren via Mail bestätigt werden müssen.

## Navigation

Nach dem Login wird man zu dem Dashboard weitergeleitet, von welchem man dann zu verschiedenen Seiten über die Sidebar und ein Drop-Down-Menü navigieren kann:

![Navigation](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_navigation-overview.png)

![Sidebar](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_navigations-sidebar.png)

![Profile Navigation](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_navigations-profile.png)

## Projekte

Projekte sind Veranstaltungen, die im Rahmen von Projekttagen an einer Schule angeboten werden.

In dieser Anwendung können neue Projekte erstellt, existierende Projekte aktualisiert und Schüler:innen abhängig von ihren Präferenzen eingeteilt werden.

Die aktuelle Implementation beinhaltet die Möglichkeiten, neue Projekte zu erstellen, eine Übersicht über alle existierende Projekte zu bekommen und Schüler:innen Präferenzen auswählen zu lassen.

### Übersicht

Auf der Übersicht findet man eine Tabelle mit allen existierenden Projekten. Um mehr Informationen zu sehen, kann man auf ein Projekt in der Liste klicken. Dies öffnet eine Seite mit Details des ausgewählten Projekts (Detailseite noch nicht implementiert).

Zusätzlich kann hier die [Einteilung von Schüler:innen](#schülerinnen-einteilen) gemanaged und [neue Projekte](#neues-projekt-erstellen) erstellt werden.

![Project Overview](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_overviews-projects.png)

### Neues Projekt erstellen

Um ein neues Projekt zu erstellen, muss man den Knopf in der Übersicht klicken. Dies öffnet folgendes Fenster:

![Add Project](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_add-project-room.png)

![Add Teacher to Project](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_add-project.png)

Es muss ein Raum gewählt werden, in welchem das Projekt normalerweise stattfindet. Zusätzlich muss man dem Projekt mindestens eine Lehrkraft zuweisen.

Folgende Felder sind geplant, aber noch nicht implementiert:
- Mindestzahl an Schüler:innen
- Voraussetzungen zur Teilnahme
- Externe Personen
- Kosten für Schüler:innen

### Schüler:innen einteilen

Folgende Schritte beschreiben die Einteilung von Schüler:innen:

1. Registrierung öffnen

Um die Registrierungsseite für Schüler:innen zu öffnen, muss man den Knopf "Open Registration" klicken. Danach sollte die Seite wie folgt aussehen:

![Open Registration](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-open-registration.png)

2. Schüler:innen via "/registration" registrieren lassen

Schüler:innen können sich nun für Projekte eintragen, indem sie zuerst ihren Namen und ihre Klasse angeben und danach ihre Präferenzen angeben.
Sie erhalten einen Zugangscode, den sie danach verwenden können, um ihre Präferenzen zu aktualisieren:

![Registration Step 1](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-student-view1.png)

![Registration Step 2](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-student-view2.png)

![Registration Selecting Preferences](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-student-view3.png)

Sollte ein:e Schüler:in den Zugangscode vergessen, kann der Administrator diesen Code in der Schüler:innen-Übersicht anzeigen lassen.

3. Registrierung schließen

Während die Registrierung geöffnet ist, kann man sehen, wie viele Schüler:innen an welchen Projekten interessiert sind. Um Schüler:innen dann in Projekte einteilen zu können, muss man die Registrierung über den "Close Registration"-Knopf schließen.

![Projectlist during registration](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-projectlist.png)

4. Schüler:innen einteilen

Um die Schüler:innen einzuteilen, muss man nun den "Sort Students"-Knopf klicken. Dieser sendet ein Signal an den Server, der dann automatisch die Schüler:innen abhängig von ihren Präferenzen einteilt. Nach der Einteilung sieht die Übersichtsseite wie folgt aus:

![Projectlist after sorting](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-aftersorting.png)

# Was ist noch geplant:

- Die Administratoren können die Anzahl an Präferenzen, die Schüler:innen angeben können, manuell festlegen (min. 3)
- Lehrkräfte können Schüler:innen von ihrem Projekt entfernen und hinzufügen
- Wenn ein Projekt nicht stattfinden kann, können Schüler:innen automatisch oder manuell neu verteilt werden
- Lehrkräfte können Listen erstellen, um Notizen für ihre Projekte zu machen
- Eine Aufgabenliste über welche Lehrkräfte sehen, welche Aufgaben noch offen sind, wer an welcher Aufgabe arbeitet, etc.
- Ein Kalender, um zu planen, welcher Lehrer wann welches Projekt beaufsichtigt
- Eine Anwesenheitsliste für jedes Projekt, in welcher Lehrkräfte Schüler:innen als abwesend, krank oder anwesend markieren können
- Ein Dashboard, um eine schnelle Übersicht über offene Aufgaben, eigene Projekte und die nächsten Veranstaltungen zu bekommen
- Einstellungen, in denen Administratoren die verschiedenen Tools (Kalender, Aufgabenliste, ...) aktivieren und deaktivieren können

Bei Fragen, Anmerkungen, etc. kontaktieren Sie gerne ct276@stud.uni-heidelberg.de