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

