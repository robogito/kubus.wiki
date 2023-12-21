Hinweis: Sportart ist einer Produktgruppe ähnlich.  Sportarten werden beim Anlegen der Kurse und bei Vertragserstellung benötigt. 

### FA10: Das System muss eine Liste der Sportarten anzeigen können.

**Spezifikation**  
Der Benutzer klickt im Menü "Einstellungen" auf den Eintrag "Sportarten". Die Seite "Sportarten" mit der Liste der Sportarten als Tabelle wird angezeigt. Es sind 15 Einträge sichtbar, die Tabelle hat einen Paginator. Folgende Elemente sind in der Tabelle sichtbar:
- Checkbox (nur wenn keine Verträge oder Kurse vorhanden)
- Bezeichnung (Fettschrift, klickbar, Klicken öffnet Bearbeitung)
- Grundhonorar (rechtsbündig, z.B. 15,50 €)
- Verträge (mittig, Zahl)
- Aufträge [oder Angebote] (mittig, Zahl)
- Ust.-Pflicht (mittig, Häkchen oder "ja")
- Verantw. (Vorname Nachname, falls mehr als 1, dann "+1")
- Aktionen-Button mit "Bearbeiten" und "Löschen" (nur wenn keine Verträge oder Kurse vorhanden)

Weitere Elemente auf der Seite:
- Suchfeld (Suche ist nur in den Sportarten-Bezeichnungen möglich)
- Button für Excel-Export
- "+" - Button

### FA20: Der Benutzer muss eine Sportart erstellen und bearbeiten können.

**Spezifikation**  
Der Benutzer klickt auf den Button "+" oder "Bearbeiten", ein Modal-Fenster "Sportart" öffnet sich. Der Benutzer kann folgende Daten eingeben oder ändern:
- Bezeichnung (Länge: 254, als Pflichtfeld mit "*" markiert, eindeutig)
- Grundhonorar pro Stunde (€) (Länge: 10, Zahlenfeld, Eingabe 10,25, wird für Verträge als Orientierung benötigt)
- Verantwortlich (Verantwortliche für Sportart Person(en), Mehrfachauswahl möglich, nur User mit Rolle "Hochschulsport-Mitarbeiter" sollen angezeigt werden)
- Ist umsatzsteuerpflichtig

Der Benutzer kann Eingabe abbrechen (er klickt oben rechts auf "X") oder er speichert die Daten mit dem Klick auf den Button "Speichern" unten rechts. Fehlermeldungen: das fehlerhafte Feld wir rot markiert, die Fehlermeldung (Sprache: deutsch) erscheint unter dem markierten Feld.
- Bezeichnung schon vorhanden: "Nicht möglich: ist schon vergeben"
- Bezeichnung zu lang: "Nur 254 Zeichen sind erlaubt"

Falls die Daten korrekt sind, wird das Modal geschlossen, unten erscheint Erfolgsmeldung "Aktion ausgeführt". Dem Benutzer wird wieder die Seite "Sportarten" angezeigt.

Die Verträge müssen im System hinterlegt werden, damit kein Medienbruch entsteht (Digitalisierung). Sie dienen auch als Grundlage für Aufträge. Momentan müssen Verträge für spätere Unterschrift/Versand/Ablage als PDF gespeichert werden.

### FA30: Der Benutzer muss eine Liste aller Verträge anzeigen können.

**Spezifikation**  
Der Benutzer klickt im Menü "Benutzer" auf den Eintrag "Verträge". Die Seite "Verträge" mit der Liste der Verträge als Tabelle wird angezeigt. Es sind 15 Einträge sichtbar, die Tabelle hat einen Paginator. Die Daten sind nach Sportart A-Z sortiert. 
Folgende Elemente sind im Tabellenkopf sichtbar:

- Überschrift "Verträge"
  - links
  - H3
- Suchfeld
  - rechts 
  - (i) Suchen: Sportarten-Bezeichnungen, Personennamen, Vertragsnummern
- Filter-Button
  - rechts  
  - (i) Filtern: Sportart

Folgende Elemente sind in der Tabelle sichtbar:

- Checkbox
  - (i) nur wenn keine Aufträge/Kurse vorhanden
  - wenn angeklickt, wird statt Suchfeld und Filter der Text "10 Ausgewählt" und der Button "Löschen" (rot) angezeigt
- Sportart
  - Fettschrift
  - sortierbar
- Person
  - (i) Vorname Name
  - sortierbar
  - Klick öffnet Personen-Seite
- Laufzeit
  - (i) 06.10.2014 - 06.10.2034
  - sortierbar nach Kündigungsdatum
- Honorar
  - (i) 11,50 €
  - rechts
- Aufträge [oder Angebote]
  - (i) nur laufende oder geplante Aufträge werden gezählt
  - mittig
  - Anzahl
- Vertragsnummer
  - sortierbar
- Aktionen-Button
  - Einträge: "Person anzeigen" und "Löschen" (Farbe: rot, nur wenn keine Verträge oder Kurse vorhanden)

### FA40: Der Benutzer muss eine Liste der Verträge einer Person anzeigen können.

**Spezifikation**  
Der Benutzer öffnet die Profilseite der Person und klickt auf den Tab "Verträge". Eine Liste der Verträge mit Aufträgen wird angezeigt. Vertragsdaten werden im Tabellenkopf angezeigt, in der Tabelle stehen die Auftragsdaten. Tabellen sind nicht sortierbar und haben keinen Paginator. Die Verträge sind nach Laufzeit aufsteigend sortiert. Die Aufträge sind nach Zeitraum absteigend und nach Kursnummer aufsteigend sortiert. Folgende Daten sind im Kopf der Tabelle sichtbar:

Erste Zeile -
- Sportart
  - Fettschrift
  - links
 - Der Aktionen-Button
   - rechts

Zweite Zeile -
- Vertr.-Nr.
- Laufzeit
- Honorar
- Verantw.
  - (i) verantwortliche Personen kommagetrennt

Ab der dritten Zeile beginnt die Tabelle der Aufträge. Folgende Daten sind in der Tabelle sichtbar:

- Status
  - Aktiv (grün), Inaktiv (grau), Geplant (gelb) 
- Auftr.-Nr.
- Kursnummer
- Zeitraum
- Honorar (€)
- Termine
- Rückmeldung
- Stundenabr.
- Notizen
- Aktionen-Button

### FA50: Der Benutzer muss einen Vertrag erstellen und bearbeiten können.

**Spezifikation**  
Neuer Vertrag: Der Benutzer öffnet die Profilseite der Person und klickt auf den Aktionen-Button. Der Benutzer klickt auf den Eintrag "Neuer Vertrag", ein Modal-Fenster "Neuer Vertrag" öffnet sich. Der Benutzer kann folgende Daten eingeben:

- Sportart
  - (i) Auswahlfeld #11 
  - (t) Pflichtfeld mit "*" markiert
  - (t) Fehlermeldung wenn leer: "Pflichtfeld"
- Laufzeit von
  - (i) Datum des Vertragsbeginns
  - (t) Pflichtfeld mit "*" markiert
  - (t) Korrektes Datumformat (dd.mm.yyyy)
  - (t) darf nicht nach "Laufzeit bis" liegen
  - (t) Fehlermeldung wenn leer: "Pflichtfeld"
  - (t) Fehlermeldung wenn nach "Laufzeit bis": "Dieses Datum ist nicht korrekt"
- Laufzeit bis
  - (i) Kündigungsdatum
  - (t) Datum des Vertragsbeginns +20 Jahre ab "Laufzeit von"
  - (t) Pflichtfeld mit "*" markiert
  - (t) Korrektes Datumformat (dd.mm.yyyy)
  - (t) darf nicht vor "Laufzeit von" liegen
  - (t) Fehlermeldung wenn leer: "Pflichtfeld"
  - (t) Fehlermeldung wenn vor "Laufzeit von": "Dieses Datum ist nicht korrekt"
- Honorar pro Stunde (€)
  - (i) Eingabe z.B. 10,25  
  - (t) Länge: 10
  - (t) Zahlenfeld

Vertrag bearbeiten: Der Benutzer öffnet die Profilseite der Person und klickt auf den Tab "Verträge". Eine Liste der Verträge mit Aufträgen wird angezeigt. Vertragsdaten werden im Tabellenkopf angezeigt, in der Tabelle stehen die Auftragsdaten. Tabellen sind nicht sortierbar und haben keinen Paginator. Die Verträge sind nach Laufzeit aufsteigend sortiert. Die Aufträge sind nach Zeitraum absteigend und nach Kursnummer aufsteigend sortiert.

_FA60 noch nicht fertig - Mehraufwand! Zuerst diskutieren!_

### FA60: Der Benutzer muss eine Vertragsvorlage erstellen und bearbeiten können.

**Spezifikation**  
Der Benutzer klickt im Menü "Einstellungen" auf den Eintrag "Druckvorlagen".  Die Seite "Druckvorlagen" mit der Liste der Druckvorlagen als Tabelle wird angezeigt. Es sind 15 Einträge sichtbar, die Tabelle hat einen Paginator. Folgende Elemente sind in der Tabelle sichtbar:

Vertragstext wird in den Editor eingegeben, für Angaben aus der Datenbank sollten Platzhalter (z.B. DB_FIRST_NAME) vorgesehen werden. Das Logo wird aus den Einstellungen übernommen. Das Dokument kann als PDF-Datei heruntergeladen werden.

