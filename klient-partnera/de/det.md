# Einzelnachweis

Der Einzelnachweis zeigt jede ausgehende Nachricht: an wen, wann, mit welcher Vorlage, aus welcher Kampagne, Status, Fehler, Kategorie und berechneter Betrag.

Bleibt eine ausgehende WhatsApp-Nachricht lange „in der Warteschlange“ (standardmäßig länger als 10 Minuten), steht statt des Status „kein Status erhalten“. Das heißt, WhatsApp hat noch nicht gemeldet, ob die Nachricht zugestellt wurde. Für eine solche Nachricht wird nichts abgebucht; kommt später „zugestellt“, wird in diesem Moment abgebucht. Telegram hat keine Zustellstatus.

Unter dem Nachrichtentyp steht der **Text** vollständig, wie er gesendet wurde: bei einer Vorlage mit eingesetzten Werten, bei einer Nachricht mit Schaltflächen mit den Schaltflächen in [Klammern]. Den Text sehen der Kontoinhaber und alle mit Zugriff auf „Chats“; im CSV-Export steht er in einer eigenen Spalte „Nachrichtentext“. Codes in Bestätigungsvorlagen sieht nur der Kontoinhaber vollständig; andere Mitarbeitende sehen statt des Codes `****`.


## So nutzen Sie ihn

1. Wählen Sie einen Zeitraum: Heute, 7 Tage, Dieser Monat, Letzter Monat oder eigene Daten (im Format 01.11.2026).
2. Filtern Sie bei Bedarf nach Kampagne, Status oder Kategorie. In der Suche können Sie eine Nummer, einen Namen oder eine ID eingeben: Nachricht (`msg_…`), Dialog (`cnv_…`) oder Kampagne (`bcs_…`).
3. **„CSV exportieren“** — es öffnet sich ein Fenster, in dem Sie wählen, was in die Datei kommt (siehe unten). Die Datei öffnet sich in Excel.

<a id="vygruzka-csv"></a>
## CSV-Export: nur die nötigen Felder

Im Fenster „CSV exportieren“:

- **Felder** — markieren Sie die nötigen: Zeit, Empfänger, Status, Kampagne, Preis und andere. Felder, die Ihrer Rolle nicht zur Verfügung stehen, sind mit einem Schloss 🔒 markiert und kommen nicht in die Datei.
- **Status und Kategorie** stehen in der Datei als Wörter in der Sprache des Exports: „angenommen“, „zugestellt“, „gelesen“, „nicht zugestellt“, „Marketing“, „Service“. Der **Preis** wird ausgefüllt, sobald die Nachricht abgebucht ist: bei WhatsApp nach „zugestellt“. Bei einer angenommenen oder gesendeten, noch nicht zugestellten Nachricht ist der Preis leer.
- **Reihenfolge und Namen** — ändern Sie die Reihenfolge der Spalten mit den Pfeilen; den Spaltennamen können Sie an Ihr Buchhaltungssystem anpassen (zum Beispiel „Preis“ → „Betrag“).
- **Optionale Felder** (standardmäßig aus): **Kanal** (WhatsApp oder Telegram), **Absender** (Operator, Kampagne, KI-Agent, API, Autoantwort, eingehend) und **Nachrichtentext**, was die Person erhalten hat; bei einer Vorlage der Haupttext mit eingesetzten Werten, ohne Kopfzeile und Schaltflächen. Text ist nur mit Zugriff auf die Chats verfügbar, Exporte mit Texten werden im Protokoll vermerkt.
- **IDs für den Support** (standardmäßig an): **Nachrichten-ID**, **Dialog-ID**, **Kampagnen-ID**, in derselben Form wie auf dem Bildschirm.
- **Vollständige Bestätigungscodes**: nur für den Kontoinhaber. Beim Inhaber ist das Häkchen standardmäßig gesetzt und kann entfernt werden; dann werden Codes in Bestätigungsvorlagen durch `****` ersetzt. Exporte mit Codes werden im Protokoll vermerkt. Andere Mitarbeitende haben dieses Häkchen nicht, Codes sind immer `****`.
- **Format** — Excel oder Google Tabellen, Komma oder Punkt bei Dezimalzahlen, Datumsformat, Sprache der Überschriften.
- **Vorlage** — speichern Sie die Auswahl unter einem Namen, um sie beim nächsten Mal mit einem Klick zu wählen. „Nur mir“ — für sich selbst; „Dem ganzen Unternehmen“ — kann der Inhaber speichern. Es kann auch fertige Vorlagen der Plattform geben.

In die Datei kommen die Zeilen nach den Filtern auf der Seite. Wie viele Zeilen in eine Datei passen, zeigt das Fenster; sind es mehr, exportieren Sie in Teilen, zum Beispiel nach Monaten. Ihre letzte Auswahl wird gespeichert.

Per API: an `GET /api/reports/detail.csv` können Sie `cols=at,to,status` oder `preset=Vorlagennummer` anhängen. Details in der API-Dokumentation.

<a id="id-dlya-podderzhki"></a>
## IDs für den Support

Jede Nachricht hat eine Schaltfläche **„ID“**. Sie zeigt die Nachrichten-ID, die Dialog-ID und die Kampagnen-ID (wenn die Nachricht aus einer Kampagne stammt). Jede lässt sich kopieren, **„Alles kopieren“** kopiert IDs, Zeit und Status als einen Text. Stimmt mit einer Nachricht etwas nicht, fügen Sie diesen Text in Ihre Supportanfrage ein: Anhand der IDs finden wir die Nachricht und klären, was passiert ist. **„Dialog öffnen“** führt zum Chat mit dieser Person.

Dieselben IDs gibt es in den Chats (Schaltfläche „ID“ an einer Nachricht und „Für den Support“ in der Kontaktkarte) und im CSV-Export.

## Status

Gesendet → Zugestellt → Gelesen. „Fehler“ heißt, Meta hat die Nachricht nicht zugestellt; der Grund steht in verständlicher Sprache. Häufige Fehler erklären die [FAQ](faq.md#oshibki-dostavki).

## Wer Nummern sieht

Die vollständige Nummer sehen der Inhaber und Operatoren mit gesetztem Häkchen „Kundennummern sehen“ (siehe [Benutzer und Rollen](users.md#nomera-klientov)). Buchhaltung, Analysten und Operatoren ohne dieses Häkchen sehen sie maskiert, zum Beispiel `+7 701 *** 40`.

 Läuft eine Kampagne noch, steht oben der reservierte Betrag: Er wird für zugestellte Nachrichten abgerechnet, der Rest geht zurück auf das Guthaben.

## Telegram

Wenn Sie einen Bot haben, erscheint oben der Reiter **„Telegram“**. Wählen Sie einen Monat.

- Oben stehen die Summen: Nachrichten der Operatoren, Versände, KI, eingehende und insgesamt abgebucht. Hat sich der Preis im Monat geändert, zeigt die Formel jeden Preis: „3 × 1.081 ₸ + 1 × 2,7025 ₸ = 3.245,70 ₸“. Bei SMS zählt die Formel Teile: Eine lange SMS aus 3 Teilen zu 1,0810 ₸ ergibt „3 × 1,0810 ₸“.
- Darunter die **Liste der Nachrichten** wie bei WhatsApp: wer, wann, Text, Status, Absender (Operator, Kampagne, KI-Agent, eingehend), der tatsächlich abgebuchte Preis und die Schaltfläche „ID“. Eingehende Nachrichten stehen auch in der Liste, weil Ihr Tarif dafür einen Preis haben kann. Filter „Alle / Operatoren / Kampagnen / KI-Agent / Eingehend“, Suche nach Nutzername, Name oder ID und „CSV exportieren“.
- **„Nach Tagen und Preise“**: der Zähler nach Tagen (Klick auf einen Tag zeigt jeden Versand, jeden Operator und die KI), **was in Telegram kostet** in Ihrem Tarif, **„So wurde gerechnet“** und **„Excel herunterladen“** mit dem Monat nach Tagen.

## Nach Abteilungen

Ist das Modul „Abteilungen“ aktiv, erscheint über der Tabelle eine Abteilungsauswahl: „Alle Abteilungen“, „Unternehmensnummern“ oder eine Abteilung. Die Tabelle zeigt dann nur Nachrichten dieser Nummern. Im Export können Sie die Spalte „Abteilung“ hinzufügen. Die Abteilung ergibt sich aus der Nummer: wird eine Nummer in eine andere Abteilung verschoben, erscheinen ihre früheren Nachrichten im Bericht der neuen Abteilung.
