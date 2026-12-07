---
title: "Praxisphasenbericht"
#subtitle: "From Markdown to LaTeX to PDF"
author: "Fayez Sohaila"

studentnumber: "1303146"
date: "30. November 2026"

reviewer:  "Prof.Dr.Robin Rasch, HSBI"

#keywords: [Markdown, Example]
lang: de-DE


## The behaviour of headers and footers in Eisvogel is a bit ... unusual. The following
## metadata variables change the format to the standard format. Please adjust as needed.
##
## When using Eisvogel, very long titles may require (multiple) line breaks in the page
## headers. In this case, please define a shortened one-line version of your long title
## to be used in the page headers.
### Example: header-left: "Shortened version of title for running page headers ..."
##
header-left:   "\\hspace{1mm}"  # off
header-center: "\\headmark"     # chapter name
header-right:  "\\hspace{1mm}"  # off
footer-left:   "\\hspace{1mm}"  # off
footer-center: "\\pagemark"     # page number
footer-right:  "\\hspace{1mm}"  # off


nocite: |
  @*
---





# Einleitung

Dieser Bericht beschreibt den Ablauf und die Inhalte meiner Praxisphase, die ich im Zeitraum vom 17.08.2026 bis zum 30.11.2026 bei der ecomify GmbH am Standort Bielefeld absolviert habe. Die ecomify GmbH ist ein IT-Beratungsunternehmen, das sich auf E-Commerce-Lösungen, Systemintegration sowie die Entwicklung von Open-Source-Software spezialisiert hat.
Die Tätigkeit während der Praxisphase fand überwiegend im Bereich der Softwareentwicklung statt. Zu Beginn erfolgte eine Einführung in das Unternehmen, das Team sowie die bestehenden organisatorischen und technischen Arbeitsabläufe. Dazu gehörten unter anderem die Einrichtung der erforderlichen Zugänge und Arbeitsmittel sowie die Erläuterung der Vorgehensweise bei der Bearbeitung von Entwicklungsaufgaben.
Ein wesentlicher Bestandteil der praktischen Tätigkeit war die Arbeit mit Apache OFBiz. Dabei handelt es sich um ein Open-Source-Framework, das unter anderem zur Entwicklung von Unternehmensanwendungen und E-Commerce-Lösungen eingesetzt wird. Im Verlauf der Praxisphase wurden Kenntnisse über den Aufbau und die Funktionsweise des Frameworks erworben und bei der Entwicklung sowie Anpassung von Anwendungen angewendet. Zum Einsatz kamen insbesondere die Programmiersprachen und Technologien Java, SQL, Groovy, FreeMarker (FTL) und HTML. Für die Versionsverwaltung wurde Git verwendet. Die Organisation der Entwicklungsaufgaben erfolgte über ein Ticketsystem. Die einzelnen Aufgaben wurden anhand der zugehörigen Tickets bearbeitet und die vorgenommenen Änderungen anschließend in das entsprechende Git-Repository übertragen.
Ein zentraler Bestandteil der Praxisphase war die Entwicklung einer Wetterstations-Anwendung innerhalb von Apache OFBiz. Das zugehörige Ausarbeitungsprojekt umfasste insgesamt zehn aufeinander aufbauende Aufgaben, in denen die Anwendung schrittweise entwickelt und erweitert wurde. Dazu gehörten zunächst die Erstellung einer Benutzeroberfläche zur Erfassung von Temperaturwerten und die Implementierung der zugehörigen Verarbeitungslogik. Im weiteren Verlauf wurde die Anwendung um eine Datenbankanbindung, statistische Berechnungen, Services, Worker und eine REST-API erweitert.
Neben diesem Projekt umfassten die Tätigkeiten weitere Anpassungen innerhalb bestehender Plugins. Dazu gehörten unter anderem die Verschiebung und Anpassung von Klassen und Methoden, die Verbesserung der Wartbarkeit des Quellcodes sowie die Hinterlegung von Allgemeinen Geschäftsbedingungen (AGB) einschließlich der zugehörigen englischen Übersetzungen.
Ein weiterer Schwerpunkt lag auf dem Softwaretesting. Nach einer selbstständigen Einarbeitung in die Grundlagen des Testens erfolgte die Analyse der Klasse EcsPartyWorker. Auf dieser Grundlage wurden geeignete Testfälle geplant, dokumentiert und anschließend in Form von Integrationstests umgesetzt. Zusätzlich wurden benötigte Testdaten mithilfe von XML-Konfigurationsdateien bereitgestellt.
Während der Bearbeitung der verschiedenen Aufgaben spielte auch die Fehleranalyse und Fehlerbehebung eine wichtige Rolle. Auftretende Probleme wurden untersucht, ihre Ursachen ermittelt und entsprechende Lösungen umgesetzt. Dadurch konnten Kenntnisse über die systematische Fehlersuche sowie über das Zusammenspiel der verschiedenen Komponenten innerhalb von Apache OFBiz vertieft werden.
Ziel der Praxisphase war es, theoretische Kenntnisse aus dem Studium auf praktische Problemstellungen der Softwareentwicklung anzuwenden und die Arbeitsabläufe in einem professionellen Entwicklungsumfeld kennenzulernen. Der vorliegende Bericht stellt daher die bearbeiteten Aufgaben, die eingesetzten Technologien und die jeweiligen Lösungsansätze dar. Darüber hinaus werden die dabei gewonnenen fachlichen Kenntnisse und praktischen Erfahrungen erläutert.


# Einführung in Apache OFBiz und die Entwicklungsumgebung

Zu Beginn der Praxisphase erfolgte eine Einführung in Apache OFBiz, da dieses Framework die technische Grundlage für einen Großteil der Entwicklungsaufgaben bildete. Apache OFBiz ist ein Open-Source-Framework zur Entwicklung von Unternehmensanwendungen. Es stellt verschiedene Komponenten und Funktionen bereit, die zur Umsetzung geschäftlicher Anwendungen genutzt und erweitert werden können. Dazu gehören unter anderem die Verarbeitung von Geschäftsprozessen, die Verwaltung von Daten und die Kommunikation zwischen einzelnen Anwendungskomponenten [@ofbizDeveloperManual].
Die Entwicklungsarbeit während der Praxisphase fand überwiegend innerhalb einer bestehenden Apache-OFBiz-Umgebung statt. Da zunächst keine praktischen Erfahrungen mit diesem Framework vorlagen, war eine Einarbeitung in dessen Struktur und Funktionsweise erforderlich. Im Verlauf der Praxisphase wurden die verschiedenen Bestandteile des Frameworks schrittweise kennengelernt und bei der Entwicklung neuer sowie bei der Anpassung bestehender Funktionen angewendet.

## Aufbau und Funktionsweise von Plugins

Ein wesentlicher Bestandteil der Entwicklungsstruktur von Apache OFBiz sind Plugins. Sie ermöglichen es, zusätzliche Funktionen zu entwickeln und in die bestehende Anwendung zu integrieren. Dadurch können neue Funktionalitäten unabhängig von anderen Bereichen organisiert und bestehende Anwendungen erweitert werden.
Im Rahmen des Wetterstationsprojekts wurde ein eigenes Plugin erstellt. Dabei wurden die für die Anwendung benötigten Dateien und Komponenten innerhalb der Plugin-Struktur angelegt und miteinander verbunden. Diese Vorgehensweise ermöglichte eine übersichtliche Organisation der entwickelten Funktionalitäten.
Neben der Entwicklung des eigenen Plugins gehörte auch die Arbeit mit bereits vorhandenen Plugins zu den Aufgaben der Praxisphase. Beispielsweise mussten Klassen und Methoden zwischen verschiedenen Plugins verschoben werden. Dabei war es erforderlich, die bestehenden Abhängigkeiten zu berücksichtigen und gegebenenfalls betroffene Stellen im Quellcode anzupassen. Auf diese Weise wurden praktische Kenntnisse über die Struktur der Plugins und deren Zusammenspiel innerhalb von Apache OFBiz erworben.

## Verwendete Programmiersprachen und Technologien

Für die Umsetzung der Entwicklungsaufgaben kamen verschiedene Programmiersprachen und Technologien zum Einsatz. Diese erfüllten unterschiedliche Aufgaben innerhalb der Anwendungen und ergänzten sich bei der Implementierung der Funktionalitäten.
Java wurde insbesondere für die Entwicklung von Klassen und die Implementierung von Anwendungslogik verwendet. Innerhalb des Wetterstationsprojekts wurde beispielsweise eine Java-Eventklasse zur Verarbeitung von Benutzeranfragen erstellt. Darüber hinaus gehörte die Analyse bestehender Java-Klassen zu den Aufgaben. Ein Beispiel hierfür war die Klasse EcsPartyWorker, deren Aufbau und Funktionsweise zunächst untersucht wurden, bevor darauf aufbauend Integrationstests entwickelt werden konnten.
Groovy wurde innerhalb der Apache-OFBiz-Umgebung zur Verarbeitung von Anwendungslogik eingesetzt. Im Wetterstationsprojekt kam Groovy unter anderem dazu zum Einsatz, die benötigten Daten für die Darstellung der Anwendung aufzubereiten und an die Vorlagen weiterzugeben.
SQL dient zur Abfrage und Verwaltung relationaler Datenbanken. Während der Praxisphase wurde SQL insbesondere im Zusammenhang mit der Speicherung und dem Abruf von Daten relevant. Bei der Entwicklung der Wetterstations-Anwendung wurde zunächst eine Speicherung innerhalb einer Session verwendet. In einem späteren Entwicklungsschritt wurde diese durch eine dauerhafte Speicherung in einer Datenbank ersetzt. Dadurch konnten die erfassten Daten auch nach dem Ende einer Sitzung weiterhin abgerufen werden.
HTML wurde zur Strukturierung der Benutzeroberfläche verwendet. Für die dynamische Darstellung der Anwendungsinhalte kam zusätzlich FreeMarker (FTL) zum Einsatz. Dabei handelt es sich um eine Template-Engine, mit der dynamische Inhalte in HTML-Vorlagen eingebunden werden können. Im Wetterstationsprojekt wurden beide Technologien genutzt, um Eingabemöglichkeiten für Temperaturwerte sowie die Darstellung der gespeicherten Daten und Berechnungsergebnisse umzusetzen.

## Versionsverwaltung mit Git

Für die Verwaltung des Quellcodes wurde Git eingesetzt. Git ist ein Versionsverwaltungssystem, mit dem Änderungen an Dateien dokumentiert und verschiedene Entwicklungsstände nachvollzogen werden können.
Während der Praxisphase war Git ein fester Bestandteil des Entwicklungsprozesses. Nach der Bearbeitung einer Aufgabe wurden die vorgenommenen Änderungen mit einem Commit dokumentiert. Anschließend wurden diese in das entsprechende Repository übertragen. Bei bestimmten Aufgaben erfolgte die Übertragung auf einen separaten Feature-Branch. Dadurch konnten Änderungen unabhängig vom übrigen Entwicklungsstand bearbeitet und nachvollzogen werden.
Durch die regelmäßige Verwendung von Git wurden praktische Erfahrungen im Umgang mit Repositories, Commits und Feature-Branches gesammelt. Außerdem wurde deutlich, welche Bedeutung eine nachvollziehbare Versionsverwaltung für die Zusammenarbeit und die strukturierte Entwicklung innerhalb eines Teams hat.

## Organisation der Entwicklungsaufgaben

Die Entwicklungsaufgaben während der Praxisphase wurden über ein Ticketsystem organisiert. Für jede Aufgabe wurde ein eigenes Ticket angelegt, in dem die jeweilige Aufgabenstellung und die erforderlichen Änderungen festgehalten wurden.
Die Bearbeitung begann mit der Analyse der Anforderungen und der Untersuchung der betroffenen Komponenten. Anschließend wurden die notwendigen Anpassungen geplant und im Quellcode umgesetzt. Während der Implementierung wurden die Änderungen überprüft und gegebenenfalls auftretende Fehler untersucht und behoben.
Nach erfolgreicher Bearbeitung wurden die Änderungen mit Git dokumentiert und in das entsprechende Repository übertragen. Je nach Aufgabe erfolgte dies auf dem dafür vorgesehenen Branch. Die Zuordnung der Arbeiten zu einzelnen Tickets ermöglichte eine strukturierte Bearbeitung und erleichterte die Nachvollziehbarkeit der durchgeführten Änderungen.
Diese Vorgehensweise vermittelte einen Einblick in typische Arbeitsabläufe der Softwareentwicklung und zeigte, wie Aufgabenplanung, Implementierung, Fehlerbehebung und Versionsverwaltung innerhalb eines Entwicklungsteams miteinander verbunden sind.

# Entwicklung einer Wetterstations-Anwendung

Eine der zentralen Aufgaben während der Praxisphase bestand in der Entwicklung einer eigenen Wetterstations-Anwendung innerhalb von Apache OFBiz. Die Anwendung wurde als eigenständiges Plugin umgesetzt. Das zugehörige Ausarbeitungsprojekt umfasste insgesamt zehn aufeinander aufbauende Aufgaben, durch die die Anwendung schrittweise entwickelt und erweitert wurde.
Das Ziel bestand darin, eine Anwendung zu erstellen, über die Temperaturwerte erfasst, gespeichert und ausgewertet werden können. Dazu sollte der Benutzer zunächst einen Tag und die dazugehörige Temperatur eingeben können. Die eingegebenen Werte sollten anschließend gespeichert und auf der Benutzeroberfläche angezeigt werden. Zusätzlich sollte die Anwendung verschiedene statistische Kennzahlen berechnen. Dazu gehörten der Durchschnitt, die minimale und maximale Temperatur sowie die Differenz zwischen dem höchsten und niedrigsten erfassten Temperaturwert.
Für die Umsetzung kamen mehrere Technologien zum Einsatz. Die Benutzeroberfläche wurde mit HTML und FreeMarker (FTL) erstellt. Groovy wurde für die Verarbeitung der Anwendungslogik und die Bereitstellung der Daten verwendet. Zusätzlich wurde eine Java-Klasse zur Verarbeitung der benötigten Events entwickelt. Im weiteren Verlauf wurde die Anwendung um eine Datenbankanbindung, Services, Worker und eine REST-API erweitert.

## Implementierung der Benutzeroberfläche mit FreeMarker und HTML

Zu Beginn der Implementierung wurde die Benutzeroberfläche der Wetterstations-Anwendung erstellt. Dafür kamen HTML und FreeMarker zum Einsatz. HTML diente zur Strukturierung der einzelnen Elemente, während FreeMarker die dynamische Darstellung der von der Anwendung bereitgestellten Daten ermöglichte.
Die Oberfläche wurde so gestaltet, dass Temperaturwerte über entsprechende Eingabefelder erfasst werden konnten. Dazu gehörten ein Feld für den Tag und ein weiteres Feld für die Temperatur. Über eine Schaltfläche konnten die eingegebenen Werte an die Anwendungslogik übermittelt werden.
Zusätzlich wurde ein Bereich zur Darstellung der bereits erfassten Temperaturwerte erstellt. Dort wurden die gespeicherten Einträge sowie die berechneten statistischen Ergebnisse angezeigt. Durch die Verwendung von FreeMarker konnten die von der Anwendungslogik bereitgestellten Informationen dynamisch in die HTML-Vorlage eingebunden werden.
Damit bildete die Benutzeroberfläche die Grundlage für die weitere Implementierung. Sie ermöglichte die Eingabe der Daten und stellte die Ergebnisse der Verarbeitung für den Benutzer dar.

## Verarbeitung und Validierung der Benutzereingaben mit Groovy und Java

Nach der Erstellung der Benutzeroberfläche wurde die Verarbeitung der Benutzereingaben implementiert. Dafür mussten die über das Formular übermittelten Informationen entgegengenommen, überprüft und für die weitere Verwendung bereitgestellt werden.
Für die Verarbeitung innerhalb der Apache-OFBiz-Umgebung kamen Groovy und Java zum Einsatz. Groovy wurde unter anderem verwendet, um die benötigten Daten für die Darstellung aufzubereiten und an die FreeMarker-Vorlage weiterzugeben.
Zusätzlich wurde eine Java-Eventklasse mit der Bezeichnung WeatherstationEvents erstellt. Diese enthielt unter anderem die Methode addTemperatureValue, die für die Verarbeitung der übermittelten Temperaturwerte vorgesehen war. Die Methode las die benötigten Requestparameter aus und speicherte die Werte zunächst in der vorgesehenen Datenstruktur innerhalb der Session. Nach erfolgreicher Verarbeitung wurde ein entsprechender Status zurückgegeben.
Ein weiterer Bestandteil der Implementierung war die Überprüfung der Benutzereingaben. Fehlerhafte beziehungsweise ungültige Eingaben sollten erkannt werden, damit diese nicht unkontrolliert gespeichert wurden. Außerdem wurde überprüft, ob für ein Datum bereits ein Temperaturwert vorhanden war. Wurde ein doppelter Eintrag erkannt, erhielt der Benutzer die Möglichkeit, das Überschreiben des bisherigen Wertes zu bestätigen. Dabei wurden der vorhandene und der neu eingegebene Wert zum Vergleich berücksichtigt.
Damit die Benutzeroberfläche die Java-Methode aufrufen konnte, musste die Anfrage in Apache OFBiz entsprechend eingebunden werden. Dazu wurde die zugehörige Request-Zuordnung in der Datei controller.xml definiert. Über diese Zuordnung konnte die Formularanfrage an die entsprechende Eventmethode weitergeleitet werden.
Durch die Verbindung der HTML- und FreeMarker-Oberfläche mit Groovy und der Java-Eventklasse wurde die Verarbeitungskette zwischen Benutzereingabe und Anwendungslogik hergestellt.

## Speicherung der Temperaturwerte in der Session

In der ersten Entwicklungsstufe wurden die eingegebenen Temperaturwerte innerhalb einer Session gespeichert. Eine Session ermöglicht es, Informationen einem Benutzer über mehrere HTTP-Anfragen hinweg zuzuordnen und vorübergehend verfügbar zu halten.
Nach dem Absenden des Formulars wurden die übermittelten Werte durch die Eventmethode entgegengenommen und in der Session abgelegt. Dadurch konnten neben dem neu eingegebenen Wert auch die zuvor erfassten Temperaturwerte erneut abgerufen werden.
Anschließend wurden die gespeicherten Informationen für die Darstellung auf der Benutzeroberfläche bereitgestellt. Auf diese Weise konnten die erfassten Temperaturwerte nach jeder Eingabe angezeigt werden.
Die Session-Speicherung diente zunächst dazu, die grundlegende Funktionalität der Anwendung umzusetzen. Sie ermöglichte die Erfassung und Anzeige mehrerer Temperaturwerte, ohne bereits eine dauerhafte Speicherung in einer Datenbank vorauszusetzen.

## Berechnung statistischer Temperaturwerte

Neben der Speicherung und Darstellung der Temperaturwerte sollte die Anwendung verschiedene statistische Auswertungen durchführen. Diese Berechnungen bildeten einen weiteren Bestandteil der Wetterstations-Anwendung.
Dazu wurden folgende Kennzahlen implementiert:
- Durchschnitt (Average): Berechnung der durchschnittlichen Temperatur aller erfassten Werte.
- Minimum: Ermittlung der niedrigsten eingegebenen Temperatur.
- Maximum: Ermittlung der höchsten eingegebenen Temperatur.
- Maximale Differenz: Berechnung der Differenz zwischen dem höchsten und dem niedrigsten gespeicherten Temperaturwert.
Die Berechnungen sollten nach der Erfassung neuer Temperaturwerte durchgeführt werden. Zusätzlich wurde eine separate Möglichkeit vorgesehen, die Berechnungen über eine eigene Schaltfläche manuell auszulösen.
Für die Umsetzung wurde die Java-Eventklasse um die Methode calcTemperatureValues erweitert. Die berechneten Ergebnisse wurden anschließend für die weitere Verarbeitung bereitgestellt und auf der Benutzeroberfläche dargestellt.
Damit wurde die Anwendung nicht nur zur Erfassung und Speicherung von Temperaturwerten verwendet, sondern ermöglichte auch deren statistische Auswertung.

## Erweiterung um eine Datenbankspeicherung

Nachdem die grundlegende Funktionalität mit einer Session-Speicherung umgesetzt worden war, wurde die Anwendung um eine dauerhafte Datenbankspeicherung erweitert. Die bisherige Speicherung innerhalb der Session war nur vorübergehend verfügbar. Für eine langfristige Nutzung sollten die erfassten Temperaturwerte daher unabhängig von der jeweiligen Benutzersitzung gespeichert und später erneut abgerufen werden können.
Für diese Erweiterung musste zunächst die Datenstruktur für die Speicherung in der Datenbank eingerichtet werden. Dazu wurde das Datenmodell des Wetterstations-Plugins angepasst. Die Definition der benötigten Datenbankentitäten erfolgte in der Datei entitymodel.xml innerhalb des Plugin-Verzeichnisses.
Anschließend wurde die bisherige Verarbeitungslogik angepasst. Die eingegebenen Temperaturwerte sollten nun nicht mehr ausschließlich in der Session abgelegt, sondern in der Datenbank gespeichert werden. Für die Speicherung und den Abruf der Datensätze wurden die Entity-Funktionen von Apache OFBiz verwendet. Dadurch konnte auf die vorhandenen Datenbankfunktionen des Frameworks zurückgegriffen werden, ohne die Datenbankabfragen selbst mit SQL implementieren zu müssen.
Auch das erneute Auslesen der Temperaturwerte wurde angepasst. Die Anwendung bezog die für die Anzeige benötigten Daten nun aus der Datenbank. Die bisherige Session-Speicherung wurde damit als zentrale Datenquelle abgelöst.
Mit der Umstellung auf eine Datenbank änderte sich ebenfalls die Grundlage für die statistischen Berechnungen. Die benötigten Temperaturwerte mussten nun aus der Datenbank gelesen werden. Die Berechnungen sollten weiterhin den Durchschnitt, das Minimum, das Maximum und die maximale Differenz ermitteln.
Darüber hinaus musste die Darstellung der gespeicherten Einträge angepasst werden. Die Temperaturwerte sollten anhand ihres Datums sortiert angezeigt werden, damit die zeitliche Reihenfolge der Messungen nachvollziehbar blieb.
Nach dieser Erweiterung konnten die erfassten Temperaturwerte dauerhaft gespeichert und unabhängig von der ursprünglichen Session erneut abgerufen werden. Die Datenbank übernahm damit die zentrale Rolle bei der Speicherung und Bereitstellung der Temperaturdaten.

## Fehleranalyse und Fehlerbehebung

Während der Entwicklung der Wetterstations-Anwendung traten verschiedene Fehler auf, die untersucht und behoben werden mussten. Da die Arbeit mit Apache OFBiz zunächst neu war, bestand eine besondere Herausforderung darin, die Zusammenhänge zwischen den einzelnen Komponenten des Frameworks zu verstehen.
Bei der Fehlersuche wurden die betroffenen Codeabschnitte untersucht und die Verarbeitungsschritte innerhalb der Anwendung nachvollzogen. Dabei war es wichtig, die einzelnen Bestandteile wie Benutzeroberfläche, Eventverarbeitung, Session und Datenbank getrennt zu betrachten, um mögliche Fehlerursachen einzugrenzen.
Nach der Analyse wurden die erforderlichen Anpassungen im Quellcode vorgenommen. Anschließend wurde die Anwendung erneut ausgeführt und überprüft, um festzustellen, ob die Fehler behoben waren und die vorgesehenen Funktionen korrekt arbeiteten.
Durch diese Vorgehensweise konnten praktische Erfahrungen bei der systematischen Fehlersuche gesammelt werden. Gleichzeitig wurde das Verständnis für das Zusammenspiel der verschiedenen Komponenten innerhalb von Apache OFBiz vertieft.

## Abschluss der Wetterstations-Anwendung

Nach der Umsetzung der vorgesehenen Funktionalitäten und der Behebung der aufgetretenen Fehler wurde die Wetterstations-Anwendung überprüft. Dabei standen insbesondere die Erfassung und Validierung der Temperaturwerte, die Behandlung doppelter Einträge, die dauerhafte Speicherung sowie die Anzeige der gespeicherten Daten und der berechneten Kennzahlen im Mittelpunkt.
Nach Abschluss der Entwicklungsarbeiten wurden die vorgenommenen Änderungen mithilfe von Git in das entsprechende Repository übertragen.
Mit der Entwicklung der Wetterstations-Anwendung konnten verschiedene Bestandteile von Apache OFBiz praktisch angewendet und miteinander verbunden werden. Dazu gehörten die Erstellung eines eigenen Plugins, die Implementierung einer Benutzeroberfläche mit HTML und FreeMarker, die Verarbeitung von Anwendungslogik mit Groovy und Java sowie die Speicherung und Auswertung von Daten mithilfe der Entity-Funktionen des Frameworks. Die Aufgabe bildete außerdem die Grundlage für die anschließende Beschäftigung mit Services, Workern und REST-Schnittstellen.

# Entwicklung von Services, Workern und einer REST-API

Nach der Entwicklung der grundlegenden Wetterstations-Anwendung folgte eine weitere Aufgabe, bei der die bestehende Anwendungslogik überarbeitet und erweitert werden sollte. Im Mittelpunkt standen die Erstellung von Services und Workern innerhalb von Apache OFBiz sowie die anschließende Entwicklung einer REST-API.
Ziel dieser Aufgabe war es, die bisher direkt in den Eventklassen implementierten Funktionen so umzustrukturieren, dass sie unabhängig von einer bestimmten Benutzeranfrage wiederverwendet werden können. Dadurch sollte die Anwendungslogik nicht ausschließlich über die Weboberfläche erreichbar sein, sondern auch von anderen Komponenten innerhalb des Frameworks aufgerufen werden können.
Im ersten Schritt wurden die benötigten Funktionen in Services und Worker ausgelagert. Anschließend wurde eine REST-API entwickelt, über die die vorhandenen Services angesprochen werden können. Dadurch wurde die Wetterstations-Anwendung um eine zusätzliche Schnittstelle erweitert.

## Einarbeitung in Services und Worker

Zu Beginn der Aufgabe war eine Einarbeitung in die Funktionsweise von Services und Workern innerhalb von Apache OFBiz erforderlich. Beide Konzepte dienen dazu, bestimmte Funktionalitäten strukturiert auszulagern und an verschiedenen Stellen wiederzuverwenden.
Services ermöglichen es, Anwendungsfunktionen unabhängig von einer konkreten Benutzeranfrage auszuführen. Sie können beispielsweise von Events, anderen Services oder externen Schnittstellen aufgerufen werden. Dadurch wird die eigentliche Geschäftslogik von der Verarbeitung der Benutzeroberfläche getrennt.
Worker dienen dazu, wiederkehrende Operationen und Hilfsfunktionen in separaten Methoden zusammenzufassen. Auf diese Weise können häufig benötigte Verarbeitungsschritte an einer zentralen Stelle implementiert und von unterschiedlichen Programmteilen verwendet werden.
Für die Entwicklung innerhalb von Apache OFBiz war es außerdem notwendig, die vorhandene Service-Struktur des Frameworks zu verstehen. Dazu gehörte insbesondere die Definition von Services und deren Zuordnung zu den entsprechenden Java-Methoden.
Durch die Einarbeitung wurde deutlich, dass die Auslagerung von Funktionen die Struktur des Quellcodes verbessern und die Wiederverwendung einzelner Programmteile erleichtern kann.

## Auslagerung der Anwendungslogik in Services

Im nächsten Schritt wurde die bestehende Logik der Wetterstations-Anwendung überarbeitet. Zuvor befanden sich wesentliche Verarbeitungsschritte direkt in den Eventmethoden. Diese sollten nun in eigenständige Services ausgelagert werden.
Für die Umsetzung wurde die Java-Klasse WeatherStationServices erstellt. In dieser Klasse wurden die benötigten Servicemethoden implementiert. Dazu gehörten insbesondere die Verarbeitung und Speicherung neuer Temperaturwerte sowie die Berechnung der statistischen Kennzahlen.
Die Definition der Services erfolgte in der Datei services.xml innerhalb des Plugin-Verzeichnisses. In dieser Datei werden die verfügbaren Services einschließlich ihrer Implementierung und der benötigten Ein- und Ausgabeparameter festgelegt. Dadurch kann Apache OFBiz die entsprechenden Methoden zuordnen und über seine Service-Verwaltung aufrufen.
Bei der Implementierung mussten die besonderen Anforderungen der OFBiz-Service-Struktur berücksichtigt werden. Die Servicemethoden verwenden einen DispatchContext als Bestandteil ihrer Methodensignatur. Über diesen Kontext können die für die Ausführung benötigten Informationen und Parameter verarbeitet werden.
Nach der Auslagerung wurde die bisherige Eventlogik angepasst. Die Eventmethoden sollten die entsprechenden Services aufrufen, anstatt die vollständige Verarbeitungslogik selbst auszuführen. Dadurch wurde die Zuständigkeit zwischen der Entgegennahme einer Benutzeranfrage und der eigentlichen Verarbeitung der Daten klarer getrennt.
Diese Umstrukturierung verbesserte die Wiederverwendbarkeit der Funktionen. Die Services konnten nun auch von anderen Komponenten aufgerufen werden, ohne dass die Verarbeitung erneut implementiert werden musste.

## Erstellung von Worker-Methoden

Neben den Services wurden auch Worker-Methoden entwickelt. Während die Services vollständige Anwendungsfunktionen bereitstellen, dienen Worker vor allem dazu, wiederkehrende Verarbeitungsschritte innerhalb des Quellcodes auszulagern.
Dafür wurde die Java-Klasse WeatherstationWorker erstellt. In dieser Klasse wurden wiederverwendbare Hilfsfunktionen zusammengefasst. Ein Beispiel für eine solche Funktionalität war das wiederholte Auslesen der benötigten Daten aus der Datenbank.
Durch die Auslagerung dieser Operationen mussten entsprechende Codeabschnitte nicht an mehreren Stellen erneut implementiert werden. Stattdessen konnten die benötigten Methoden von den jeweiligen Services aufgerufen werden.
Die Worker-Methoden wurden als statische Methoden umgesetzt, sodass sie ohne die Erstellung einer zusätzlichen Objektinstanz verwendet werden konnten. Dadurch ließ sich die wiederkehrende Verarbeitung zentral organisieren.
Die Trennung zwischen Services und Workern trug dazu bei, den Quellcode übersichtlicher aufzubauen. Während die Services die eigentlichen Anwendungsfunktionen bereitstellten, übernahmen die Worker einzelne wiederverwendbare Verarbeitungsschritte.

## Entwicklung einer REST-API

Nachdem die benötigten Services und Worker erstellt worden waren, folgte die Entwicklung einer REST-API. Ziel war es, die Funktionen der Wetterstations-Anwendung über eine definierte Schnittstelle zugänglich zu machen.
Eine REST-API ermöglicht die Kommunikation zwischen verschiedenen Anwendungen über HTTP-Anfragen. Dabei können Daten an eine Schnittstelle übermittelt und Verarbeitungsergebnisse zurückgegeben werden. Dadurch lassen sich Anwendungsfunktionen auch unabhängig von der ursprünglichen Weboberfläche verwenden.
Für die Umsetzung wurde innerhalb des Wetterstations-Plugins eine entsprechende REST-Konfigurationsdatei angelegt. Diese befand sich im Verzeichnis api und trug den Namen weatherstation.rest.xml.
In dieser Datei wurden die benötigten API-Operationen definiert. Die Schnittstelle sollte Funktionen zum Hinzufügen und Auslesen von Temperaturwerten sowie zum Ausführen der statistischen Berechnungen bereitstellen.
Bei der Verarbeitung einer API-Anfrage werden die übermittelten Parameter an den entsprechenden Service weitergegeben. Dazu werden die benötigten Informationen im DispatchContext bereitgestellt. Die Ergebnisse der Serviceausführung werden anschließend über eine Ergebnisstruktur zurückgegeben.
Ein wesentlicher Bestandteil der Umsetzung bestand darin, die REST-API mit den zuvor erstellten Services zu verbinden. Dadurch konnte auf die bereits implementierte Anwendungslogik zurückgegriffen werden. Die Funktionen zur Speicherung, zum Auslesen und zur Berechnung der Temperaturwerte mussten somit nicht ein zweites Mal für die REST-Schnittstelle entwickelt werden.
Durch diese Verbindung wurde eine zusätzliche Zugriffsmöglichkeit auf die Wetterstations-Anwendung geschaffen. Die vorhandenen Funktionen konnten nun nicht nur über die Weboberfläche, sondern auch über die REST-Schnittstelle angesprochen werden.

# Weitere Entwicklungsaufgaben

Neben der Entwicklung der Wetterstations-Anwendung wurden während der Praxisphase weitere Entwicklungsaufgaben innerhalb der bestehenden Softwareprojekte bearbeitet. Die Aufgaben wurden über das Ticketsystem zugewiesen und umfassten sowohl Anpassungen an der vorhandenen Programmstruktur als auch die Erweiterung und Pflege bestehender Funktionen.

## Verschieben einer Klasse und Methode zwischen Plugins

Eine der Aufgaben bestand darin, eine vorhandene Klasse und eine zugehörige Methode aus einem Plugin in ein anderes zu verschieben. Dabei musste zunächst die bestehende Implementierung untersucht werden, um die Abhängigkeiten und Verwendungsstellen der betreffenden Komponenten zu verstehen.
Nach dem Verschieben waren die entsprechenden Verweise und Aufrufe im Quellcode anzupassen. Ziel war es, die Funktionalität weiterhin sicherzustellen und die betroffenen Komponenten in der vorgesehenen Plugin-Struktur bereitzustellen. Nach der Umsetzung wurden die Änderungen überprüft und über Git in das Repository übertragen.

## Ersetzen hardcodierter Werte

Eine weitere Aufgabe betraf die Verbesserung der Wartbarkeit des bestehenden Quellcodes. In einer vorhandenen Implementierung waren bestimmte Werte direkt im Code hinterlegt. Solche hartcodierten Werte erschweren spätere Anpassungen, da Änderungen an mehreren Stellen vorgenommen werden müssen oder die betreffenden Stellen zunächst gefunden werden müssen.
Im Rahmen der Aufgabe wurden die fest hinterlegten Werte durch geeignete Variablen ersetzt. Anschließend wurde der bestehende Code entsprechend angepasst, sodass die Werte zentraler definiert und bei Bedarf einfacher geändert werden können. Dadurch wurde die Wartbarkeit und Übersichtlichkeit der Implementierung verbessert.

## Hinterlegen von AGB-Inhalten und englischen Übersetzungen

Eine weitere Entwicklungsaufgabe bestand darin, Inhalte aus einer vorhandenen Datei als Inhalt für die Allgemeinen Geschäftsbedingungen (AGB) zu hinterlegen. Dafür mussten die bereitgestellten Inhalte in die vorgesehene Struktur der Anwendung übernommen werden.
Zusätzlich wurden die entsprechenden englischen Übersetzungen ergänzt, damit die Inhalte auch in der englischsprachigen Anwendung verfügbar sind. Nach Abschluss der Anpassungen wurden die Änderungen in einem separaten Git-Feature-Branch bereitgestellt und in das Repository übertragen.

# Softwaretesting

Ein weiterer Bestandteil der Praxisphase war die Einarbeitung in das Softwaretesting. Dazu wurden zunächst grundlegende Informationen zur Erstellung und Durchführung von Tests recherchiert.
Anschließend wurde die Klasse EcsPartyWorker als Grundlage für eine praktische Testaufgabe bereitgestellt. Zunächst wurde die Funktionalität der Klasse analysiert und mögliche Testfälle wurden dokumentiert. Darauf aufbauend wurden Integrationstests implementiert und ausgeführt.
Für die Tests wurden sowohl bereits vorhandene Datenbankdaten als auch zusätzliche Testdaten verwendet. Fehlende Testdaten wurden in XML-Konfigurationsdateien definiert und während der Testausführung zusammen mit der Testklasse erzeugt. Diese zusätzlichen Daten wurden nicht dauerhaft in der Datenbank gespeichert.
Durch diese Aufgabe konnten praktische Erfahrungen mit der Analyse von bestehendem Code sowie der Planung, Implementierung und Durchführung von Integrationstests gesammelt werden.

# Entwicklungsumgebung und Fehlerbehebung

Im Verlauf der Praxisphase war es erforderlich, die Entwicklungsumgebung für die Arbeit mit der ecomify Suite einzurichten. Dazu gehörten die Konfiguration der benötigten Komponenten sowie die Vorbereitung der Umgebung für den Build- und Startvorgang der Anwendung. Während dieser Einrichtung traten mehrere technische Probleme auf, die zunächst analysiert und anschließend behoben werden mussten.
Ein Problem trat während des Build-Prozesses auf. Dieser wurde bei einem bestimmten Schritt abgebrochen, da eine benötigte Abhängigkeit nicht aufgelöst werden konnte. Zur Untersuchung des Fehlers wurde Unterstützung durch eine Kollegin in Anspruch genommen. Dabei stellte sich heraus, dass in der Datei gradle.properties die erforderlichen Zugangsdaten, bestehend aus Benutzername und Passwort, fehlten. Nach Ergänzung der entsprechenden Konfiguration konnte der Build-Prozess erfolgreich fortgesetzt werden.
Ein weiteres Problem trat beim Starten der Anwendung auf. Obwohl der Build-Prozess abgeschlossen werden konnte, ließ sich die Anwendung zunächst nicht ordnungsgemäß ausführen. Im Rahmen der Fehleranalyse wurde festgestellt, dass im Verzeichnis runtime eine leere Datei mit dem Namen gc.log benötigt wurde. Nach dem Anlegen dieser Datei konnte die Anwendung erfolgreich gestartet werden.
Durch die Bearbeitung dieser Probleme konnten praktische Erfahrungen mit der Konfiguration einer komplexeren Entwicklungsumgebung gesammelt werden. Außerdem wurde der Umgang mit Build-Fehlern und Startproblemen vertieft. Die systematische Analyse der Fehlermeldungen und die schrittweise Überprüfung der Konfiguration waren dabei wichtige Bestandteile der Fehlerbehebung.

# Zusammenfassung und Fazit

Die Praxisphase bei der ecomify GmbH bot einen umfassenden Einblick in die praktische Softwareentwicklung und die Arbeit innerhalb eines bestehenden Softwareprojekts. Im Mittelpunkt stand die Arbeit mit Apache OFBiz sowie die Anwendung verschiedener Technologien wie Java, Groovy, FreeMarker und HTML. Darüber hinaus wurden Erfahrungen mit der Versionsverwaltung durch Git und der Organisation von Entwicklungsaufgaben über ein Ticketsystem gesammelt.
Ein wesentlicher Schwerpunkt war die Entwicklung eines eigenen Wetterstations-Plugins. Dabei wurde eine Anwendung zur Erfassung und Auswertung von Temperaturwerten entwickelt, die im Verlauf der Aufgabenstellung um statistische Berechnungen und eine dauerhafte Datenbankspeicherung erweitert wurde. Anschließend wurden die Anwendungsfunktionen durch Services und Worker strukturiert und über eine REST-API zugänglich gemacht.
Weitere Tätigkeiten umfassten die Anpassung bestehender Plugins, die Verbesserung der Wartbarkeit des Quellcodes und die Pflege mehrsprachiger Inhalte. Zusätzlich wurden praktische Erfahrungen im Softwaretesting gesammelt. Dazu gehörten die Analyse der Klasse EcsPartyWorker, die Planung von Testfällen und die Implementierung von Integrationstests. Auch die Einrichtung der Entwicklungsumgebung und die Behebung technischer Probleme waren Bestandteil der Praxisphase.
Rückblickend ermöglichte die Praxisphase, theoretische Kenntnisse aus dem Studium in einem realen Entwicklungsumfeld anzuwenden und zu vertiefen. Besonders wertvoll war die Arbeit an unterschiedlichen Aufgabenstellungen, durch die verschiedene Aspekte der Softwareentwicklung kennengelernt wurden. Dabei wurde deutlich, dass neben der eigentlichen Programmierung auch die Analyse bestehender Systeme, die Planung, das Testen und die Fehlerbehebung eine wichtige Rolle spielen.
Die gesammelten Erfahrungen haben die fachlichen und praktischen Kenntnisse erweitert und bilden eine wertvolle Grundlage für das weitere Studium sowie die zukünftige berufliche Entwicklung im Bereich der Softwareentwicklung.






## Markdown und -Erweiterungen durch Pandoc

Für eine Einführung in (Pandoc-) Markdown vgl. [pandoc.org/MANUAL.html](https://pandoc.org/MANUAL.html).

Da als Backend \LaTeX{} zum Einsatz kommt, können alle entsprechenden Befehle und Umgebungen ebenfalls
genutzt werden (ggf. muss noch das jeweilige Paket importiert werden).

**Tipp**: Für eine schnelle Übersicht einfach den Quelltext dieser Datei ansehen ([thesis.md](./thesis.md)).


## Zitieren

Einfach den Bibtex-Key mit einem `@` davor in eckigen Klammern schreiben: Aus `[@Dietz2018]` wird [@Dietz2018] ...
Mit Seiten- oder Kapitelangabe: Aus `[@Dietz2018, Seite 111]` oder `[@Dietz2018, Kapitel 111]` wird
[@Dietz2018, Seite 111] oder [@Dietz2018, Kapitel 111] ...

Pandoc (bzw. `pandoc-citeproc`) nutzt per Default den *Chicago Manual of Style*-Stil^[vgl.
[pandoc.org/MANUAL.html#citations](https://pandoc.org/MANUAL.html#citations)].
Für andere Zitierstile (etwa numerisch oder als Fußnote) sind auf [zotero.org/styles](https://www.zotero.org/styles)
die passenden CSL-Dateien zum Download zu finden. Die Aktivierung erfolgt über die Option
`--csl=XXX.csl` in der Datei `Makefile`.

**Tipp**: Unter [editor.citationstyles.org/searchByName/](https://editor.citationstyles.org/searchByName/)
können Sie sich die Wirkung der jeweiligen Zitierstile/CSL-Definitionen anschauen.


## Abbildungen

![Hier steht die Bildunterschrift, Quelle: [@Dietz2018] \label{fig:foo}](figs/wuppie.png){width=80%}


## Source-Code

```{.python caption="The preprocessing step, cf. [@Dietz2018]" #lst:huh}
def foo():
  """ Wuppie! """
  pass
```

## Mathe

Display-Math geht wie in \LaTeX{} mit einem doppelten Dollarzeichen (entspricht der `equation`-Umgebung):

$$
    \label{eq:wuppie}
    \nabla E(\mathbf{w}) = \left( \frac{\partial E}{\partial w_{0}}, \frac{\partial E}{\partial w_{1}}, \ldots, \frac{\partial E}{\partial w_{n}} \right)^T
$$

Inline-Math geht mit einem einfachen Dollar-Zeichen: $\mathbf{w} \gets \mathbf{w} + \Delta\mathbf{w}$ ...


## Tabellen

| Rechtsbündig | Linksbündig | Default | Zentriert |
|-------------:|:------------|---------|:---------:|
|          foo | foo         | foo     |    foo    |
|          123 | 123         | 123     |    123    |
|          bar | bar         | bar     |    bar    |

: Tabelle als Markdown-Pipe-Table, vgl. [@Dietz2018] \label{tab:ugh}


Leider gibt es derzeit einen Bug (siehe [github.com/Wandmalfarbe/pandoc-latex-template/issues/29](https://github.com/Wandmalfarbe/pandoc-latex-template/issues/29)
bzw. [github.com/jgm/pandoc/issues/3929](https://github.com/jgm/pandoc/issues/3929)), wodurch die Breite beim Einfärben der
Tabellenzeilen etwas zu breit wird. Wenn das stört, kann man immer noch normale \LaTeX{}-Tabellen nutzen (siehe
Tabelle \ref{tab:ieks}).

\begin{longtable}[]{rllc}
\caption{Tabelle als \LaTeX{}-Table \label{tab:ieks}} \\
\toprule
Rechtsbündig & Linksbündig & Default & Zentriert \tabularnewline
\midrule
\endhead
foo & foo & foo & foo \tabularnewline
123 & 123 & 123 & 123 \tabularnewline
bar & bar & bar & bar \tabularnewline
\bottomrule
\end{longtable}


## Querverweise

Querverweise funktionieren in Markdown leider nicht so richtig wie von \LaTeX{} gewohnt.

Hier kann aber einfach auf die entsprechenden \LaTeX{}-Pendants ausgewichen werden:

*   Definieren einer Referenz mit `\label{<id>}`{.latex} (beispielsweise in den jeweiligen Unterschriften
    unter einer Abbildung/Tabelle/Code-Schnipsel), und
*   Bezugnahme auf eine Referenz im Text mit `\ref{<id>}`{.latex}.

Vgl. Abbildung \ref{fig:foo} oder Tabelle \ref{tab:ugh} oder Listing \ref{lst:huh} ...

Wer mehr braucht, kann sogenannte Filter^[vgl. [pandoc.org/filters.html](https://pandoc.org/filters.html)
bzw. [pandoc.org/lua-filters.html](https://pandoc.org/lua-filters.html)] einsetzen, beispielsweise
[github.com/lierdakil/pandoc-crossref](https://github.com/lierdakil/pandoc-crossref).





# Stand der Technik/Forschung, vergleichbare Arbeiten

*   Darstellung relevanter Ansätze aus der Praxis bzw. Forschung
*   Einordnung und Bewertung der Konzepte und Lösungen in Bezug auf die Ziele der Arbeit

Umfang: typisch ca. 15% ... 20% der Arbeit





# Eigene Ideen, Konzepte, Methoden

*   Darstellung der eigenen Ideen und Konzepte zur Lösung der Fragestellung
*   Vergleich mit bekannten Lösungen: Worin unterscheiden sich die eigenen Ansätze von den bekannten? Wo liegen mögliche Vor- oder Nachteile?
*   Wie soll das Konzept umgesetzt werden? Beschreibung der zur Umsetzung eingesetzten Methoden

Umfang: typisch ca. 20% ... 30% der Arbeit





# Realisierung, Evaluation

*   Beschreibung der Umsetzung des Lösungskonzepts
*   Darstellung der aufgetretenen Probleme sowie deren Lösung bzw. daraus resultierende Einschränkungen des Ergebnisses (falls keine Lösung)
*   Auswertung und Interpretation der Ergebnisse
*   Vergleich mit der ursprünglichen Zielsetzung (ausführlich): Was wurde erreicht, was nicht (und warum)? (inkl. Begründung/Nachweis)

Umfang: typisch ca. 30% ... 40% der Arbeit





# Zusammenfassung

*   Fazit: Vergleich mit der ursprünglichen Zielsetzung (komprimiert/zusammengefasst)
*   Ausblick: Darstellung ungelöster Probleme und weiterer relevanter Ideen

Umfang: typisch ca. 5% ... 10% der Arbeit


## Fazit

Lorem ipsum dolor sit amet, consectetur adipisici elit, sed eiusmod tempor incidunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquid ex ea commodi consequat. Quis aute iure reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint obcaecat cupiditat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.


## Ausblick

Lorem ipsum dolor sit amet, consectetur adipisici elit, sed eiusmod tempor incidunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquid ex ea commodi consequat. Quis aute iure reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint obcaecat cupiditat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.





<!-- ==============  DO NOT EDIT THE SECTION BELOW  ============== -->

# Quellen {.unnumbered}

\markboth{Quellen}{Quellen}

<!--
References are automatically generated from the BibTex file (references.bib)
... which you should create/maintain using a reference manager.
-->

::: {#refs}
:::


\appendix

<!-- ==============  DO NOT EDIT THE SECTION ABOVE  ============== -->





# Appendix 1: Some extra stuff

Platz für *wichtige* Materialien, die zu umfangreich für den eigentlichen Textteil sind.

Der Anhang gehört *nicht* zum Textteil (wird nicht zum Seitenumfang hinzugerechnet).
Der Umfang des Anhangs sollte möglichst klein sein!


## Bilder

wuppie!

## Code

fluppie?

## Tabellen

foo! bar!

# Wuppie
