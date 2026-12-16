# Chats

Hier schreiben Operatoren mit Kunden. Neue Nachrichten erscheinen sofort, die Seite muss nicht neu geladen werden.

Auf dem Telefon sehen Sie zuerst die Liste der Dialoge mit Ordnern. Tippen Sie auf einen Dialog, um ihn zu öffnen; der Pfeil **←** oben führt zurück zur Liste. Auf einem schmalen Bildschirm öffnet sich die Kontaktkarte (Einwilligung, Tags, Notizen) über die Schaltfläche **„Kontakt“** im Dialogkopf.

## Ordner

- **Neu** — Unterhaltungen, die noch niemand übernommen hat.
- **Meine** — Unterhaltungen, die Sie führen.
- **Alle** — alle offenen Unterhaltungen des Kontos.
- **KI** — Unterhaltungen, in denen gerade ein KI-Agent antwortet.
- **Geschlossen** — beendete Unterhaltungen.

Die Suche funktioniert nach Name, Nummer und Nachrichtentext. Hat der Inhaber Kundennummern vor Ihnen verborgen, zeigt die Liste sie maskiert, und einen Kunden findet man nur über die vollständige Nummer. Die Zahl ungelesener Nachrichten steht neben „Chats“ im Menü. Dieselbe Zahl erscheint als rotes Abzeichen auf dem Symbol des Browser-Tabs und im Tab-Titel, zum Beispiel „(3)“: So sehen Sie neue Nachrichten auch, wenn ein anderer Tab geöffnet ist.

Das Abzeichen am Avatar zeigt den Kanal: grün für WhatsApp, hellblau für Telegram. Wenn mehrere Kanäle verbunden sind, gibt es im Kopf von „Chats“ den Schalter **„Alle Kanäle / WhatsApp / Telegram“** mit der Zahl offener Unterhaltungen je Kanal: Er lässt in der Liste und in den Ordnerzählern nur Unterhaltungen dieses Kanals. Sie können auch nach dem Telegram-@Benutzernamen suchen.

Hat Ihre Firma eine **gemeinsame Nummer** mit Abteilungswarteschlangen, sehen Sie darauf nur die Dialoge Ihrer Abteilung. Die Bereitschaft sieht zusätzlich den Tab **„Ohne Abteilung“** und schaltet den Status **„Im Dienst · Bereitschaft“** selbst ein. Dialog an eine andere Abteilung übergeben: **„Übergeben“ → „An Abteilung“**. Mehr: Hilfe „Abteilungen“.

Die Liste der Unterhaltungen lädt in Portionen zu 50: Die nächsten erscheinen von selbst, wenn Sie bis zum Ende der Liste scrollen, oder über die Schaltfläche **„Mehr anzeigen“**. In einer geöffneten Unterhaltung sehen Sie die neuesten Nachrichten; ältere werden geladen, wenn Sie nach oben scrollen.

## Verteilung der Unterhaltungen

Neue Unterhaltungen werden automatisch an Operatoren verteilt.

Ein **Operator** wählt seinen Status oben in „Chats“: **„Im Dienst“**, **„Pause“** oder **„Nicht im Dienst“**. Unterhaltungen erhalten nur Operatoren, die „Im Dienst“ sind, gerade im Konto, innerhalb der Arbeitszeit und unter ihrem Limit. Sind alle beschäftigt, wartet die Unterhaltung in „Neu“.

Die Schaltfläche **„⚙ Einstellungen“** in der Kopfzeile von „Chats“ öffnet die Seite **„Chat-Einstellungen“** mit vier Reitern. Operatoren sehen nur „Schnellantworten“, den Rest ändert der Inhaber.

1. **Verteilung**: wie neue Dialoge zu den Operatoren gelangen (**„Manuell“**, **„An den am wenigsten Ausgelasteten“** oder **„Reihum“**), wie viele offene Dialoge ein Operator haben darf (standardmäßig 10), Status und eigenes Limit jedes Operators.
2. **KI und Autoantwort**: wer dem Kunden antwortet, bis die Operatoren antworten: **niemand**, die **Autoantwort** (ein festgelegter Text, zum Tarifpreis wie eine normale Antwort, höchstens einmal alle 12 Stunden pro Dialog) oder der **KI-Agent** (kostenpflichtig, pro Antwort; wird unter [KI-Agenten](ai.md) eingeschaltet). Hier legen Sie auch fest, wann geantwortet wird, und schreiben den Text der Autoantwort. Schaltflächen fügen den Platz in der Warteschlange `{queue}`, die Wartezeit `{wait}` und den Kundennamen `{name}` ein; darunter sehen Sie, was der Kunde erhält.
3. **Schnellantworten**: suchen, bearbeiten, löschen und neue Antworten anlegen. Die Schaltfläche **„+ Kundenname“** fügt `{имя}` ein, im Chat wird dort der Name eingesetzt. **„Wer sieht es“**: „Alle Operatoren“ oder „Nur ich“. Eine persönliche Antwort sieht, bearbeitet und löscht nur, wer sie angelegt hat. Die Spalte „Sichtbar für“ zeigt, wer die Antwort sieht.
4. **Arbeitszeit**: **„Rund um die Uhr“** oder **„Nach Zeitplan“** (Arbeitstage markieren und für jeden Tag die Zeiten angeben, zum Beispiel Mo–Fr 09:00–19:00 und Sa 10:00–15:00; ein nicht markierter Tag zeigt „frei“; „Montag auf alle Werktage kopieren“ übernimmt die Zeiten von Montag für Dienstag bis Freitag), die Zeitzone des Unternehmens und eigene Zeiten der Operatoren. Außerhalb seiner Zeiten erhält ein Operator keine neuen Dialoge, auch wenn er „Im Dienst“ ist.

Ist ein CRM verbunden, erhält zuerst der zuständige Betreuer aus dem CRM die Unterhaltung. Wer eine Unterhaltung in die Warteschlange zurückgegeben hat, bekommt sie nicht automatisch zurück.

## Eine Unterhaltung führen

1. Eine neue Unterhaltung kommt meist von selbst zu Ihnen (siehe unten). Wartet sie in „Neu“, öffnen Sie sie und klicken Sie auf **„Übernehmen“**. Sie wandert zu „Meine“.
2. Schreiben Sie Ihre Antwort und klicken Sie auf „Senden“.
3. Um die Unterhaltung an einen Kollegen zu geben, klicken Sie auf **„Weitergeben“** und wählen den Kollegen. Übergeben können Sie nur an jemanden im Dienst. Der Kollege erhält eine Benachrichtigung, öffnet den Dialog und klickt **„Annehmen“** oder **„Ablehnen“**. Bis er annimmt, bleibt der Dialog bei Ihnen; wenn Sie es sich anders überlegen, klicken Sie **„Übergabe abbrechen“**. Dialoge, die Ihnen übergeben werden, stehen unter „Meine“ mit der Markierung „an Sie übergeben“.
4. **„Zurück in die Warteschlange ‚Neu‘“** — wenn Sie nicht selbst weitermachen können.
5. Ist die Frage geklärt, klicken Sie auf **„Schließen“**. Schreibt der Kunde erneut, öffnet sich dieselbe Unterhaltung wieder, der bisherige Verlauf bleibt erhalten.

Eine Unterhaltung, die ein Operator übernommen hat, führt nur dieser: nur er kann dem Kunden antworten, sie weitergeben, zurückgeben oder schließen, bis er sie übergibt. Die anderen sehen den Verlauf und können Notizen für Kollegen hinterlassen. Antworten Sie in einer freien Unterhaltung aus „Neu“, geht sie an Sie über. Der Kontoinhaber kann auf **„Dialog übernehmen“** klicken (z. B. wenn der Operator gegangen ist): die Unterhaltung geht an den Inhaber, der Operator wird benachrichtigt.

## Kanäle der Person

In der Karte rechts zeigt der Block **„Kanäle“**, wo die Person erreichbar ist: WhatsApp, Aitu, Telegram. Die Schaltfläche **„Schreiben“** in einer Zeile öffnet einen Chat mit ihr in diesem Kanal. Gibt es diesen Chat schon, öffnet er sich einfach.

- WhatsApp und Aitu: Die Nummer der Person wird benötigt. Solange sie Ihnen in diesem Kanal nicht geschrieben hat, ist die erste Nachricht nur eine Vorlage; die Vorlagenauswahl öffnet sich von selbst.
- Telegram: nur wenn die Person Ihren Bot selbst geöffnet hat.
- Bei mehreren Nummern oder Business-Chats wählen Sie, von welchem Sie schreiben.

## 24-Stunden-Fenster

Mit normalen Nachrichten können Sie antworten, solange seit der letzten Nachricht des Kunden weniger als 24 Stunden vergangen sind. Danach wird das Antwortfeld durch die Schaltfläche **„Vorlage senden“** ersetzt: Wählen Sie eine freigegebene Vorlage, füllen Sie die Variablen aus und prüfen Sie die Vorschau. Antwortet der Kunde, öffnet sich das Fenster wieder. Mehr in den [FAQ](faq.md#okno-24-chasa).

Um einen Kunden zuerst anzuschreiben, klicken Sie auf **„+ Schreiben“**, wählen den Kanal, geben die Nummer ein und senden eine Vorlage. Der geöffnete Bereich, WhatsApp oder Aitu, ist automatisch gewählt. Bei mehreren Nummern oder Business-Chats wählen Sie, von welchem Sie schreiben. Auch in Aitu ist die erste Nachricht nur eine mit Aitu abgestimmte Vorlage. In Telegram können Sie nicht per Telefonnummer zuerst schreiben: Der Bot kann nicht zuerst schreiben, der Chat entsteht, wenn die Person den Bot öffnet und „Start“ tippt.

## Dateien und Sprachnachrichten

- Hängen Sie eine Datei über die Büroklammer an oder ziehen Sie sie in den Chat. WhatsApp-Limits: Fotos bis 5 MB, Video und Audio bis 16 MB, Dokumente bis 100 MB.
- Sprachnachrichten lassen sich mit 1×, 1,5× und 2× abspielen.
- Die Schaltfläche **„Transkribieren“** wandelt eine Sprachnachricht in Text um. Die Transkription ist kostenpflichtig: pro Minute vom Guthaben, getrennt von den Nachrichten. Reicht das Guthaben nicht, startet sie nicht.

## Notizen und Schnellantworten

- **Notiz für Kollegen** (Alt+Enter) sehen nur Mitarbeiter, sie geht nie an den Kunden.
- **Schnellantworten** fügen einen vorbereiteten Text in das Antwortfeld ein:
  1. Klicken Sie auf **⚡** neben 📎 oder geben Sie **„/“** im Antwortfeld ein. Über dem Feld öffnet sich eine Liste; oben stehen die am häufigsten verwendeten Antworten.
  2. Schreiben Sie nach „/“ weiter, zum Beispiel „/liefer“, oder geben Sie ein Wort in die Suche ein: gesucht wird in Titel und Text der Antworten.
  3. Wählen Sie eine Antwort mit den Pfeilen ↑ ↓ und drücken Sie **Enter** (oder klicken Sie darauf). **Esc** schließt die Liste.
  4. Die Antwort wird an der Cursorposition eingefügt; bereits getippter Text bleibt erhalten. `{имя}` wird durch den Namen des Kunden ersetzt. Prüfen Sie den Text und senden Sie ihn.
- Schnellantworten werden unter „⚙ Einstellungen“ → „Schnellantworten“ angelegt, bearbeitet und gelöscht (Link „Liste bearbeiten →“ unten in der Liste). Aus dem Chat lässt sich eine Antwort nicht löschen, damit sie nicht versehentlich verschwindet.

## Kontaktkarte

Rechts: Name, Tags, eine Notiz zum Kunden, Werbeeinwilligung und Sperrliste. Ist ein CRM verbunden, stehen dort auch dessen Daten und die Schaltfläche „Aus CRM aktualisieren“. Für Telegram stehen dort außerdem Benutzername oder Nutzer-ID, „aktiv“ oder „hat den Bot blockiert“ und die Quelle: der Bot-Link, über den die Person kam. Schreibt eine Person sowohl in WhatsApp als auch in Telegram, sind beide Kanäle in derselben Karte zu sehen. Telegram hat kein 24-Stunden-Fenster, daher steht im Kopf der Unterhaltung „Schreiben jederzeit möglich“.

<a id="id-dlya-podderzhki"></a>
**IDs für den Support.** Unten in der Kontaktkarte gibt es den Block „Für den Support“ mit der Dialog-ID (`cnv_…`) und der Schaltfläche „Dialog-ID kopieren“. Jede Nachricht hat neben der Uhrzeit eine Schaltfläche „ID“ (am Computer erscheint sie beim Darüberfahren): Sie zeigt die Nachrichten-ID und die Kampagnen-ID, wenn die Nachricht aus einer Kampagne stammt. Stimmt mit einer Nachricht etwas nicht, kopieren Sie die ID und fügen Sie sie in Ihre Supportanfrage ein; daran finden wir die Nachricht. Codes in Bestätigungsvorlagen sieht nur der Kontoinhaber vollständig; andere Mitarbeitende sehen statt des Codes `****`.

Alle Aktionen in der Karte sind eindeutige Schaltflächen:

- **„Ändern“** neben dem Namen: ein eigener Name für den Kontakt statt des Namens aus dem Messenger-Profil.
- **„Einwilligung erfragen“** öffnet ein Fenster mit dem genauen Fragetext und zwei Schaltflächen, so wie der Kunde sie sieht, im Kanal dieses Chats (WhatsApp oder Telegram). Die Frage geht erst nach **„Frage senden“** raus, die Antwort wird automatisch in der Karte gespeichert. Sie wird zum Tarifpreis wie eine normale Antwort berechnet. Die Schaltfläche erscheint, solange keine Einwilligung vorliegt und Sie dem Kunden schreiben können (bei WhatsApp bei offenem 24-Stunden-Fenster). Den Fragetext ändern Sie unter Kontakte → Ohne Einwilligung → Einrichten; `{channel}` im Text wird durch den Kanal des Chats ersetzt.
- **„+ Tag“** öffnet die Tags Ihres Unternehmens: Tag anklicken, um es hinzuzufügen oder zu entfernen, oder ein neues eingeben.
- **„+ Notiz“**: eine Notiz zum Kunden, die nur Ihre Mitarbeiter sehen.

## KI im Chat

Ist im Bereich „KI-Agenten“ eine KI aktiviert, zeigt die Unterhaltung „KI-Agent antwortet“ oder „Meta-KI antwortet“.

- Nehmen Sie eine Unterhaltung vom KI-Agenten an, sehen Sie oben eine **Zusammenfassung des Gesprächs**.
- **„Von KI übernehmen“** — die Unterhaltung geht an Sie, die KI schweigt darin.
- **„An KI zurückgeben“** — die KI antwortet wieder.
- Die Schaltfläche **✨ „KI-Vorschlag“** schlägt eine Antwort vor, die Sie vor dem Senden anpassen können.

Sobald ein Operator selbst schreibt, antwortet die KI in dieser Unterhaltung nicht mehr.

## Chats exportieren

Die Schaltfläche **„Exportieren“** im Kopf des Dialogs lädt ein ZIP herunter: die Nachrichtentabelle `messages.csv` und alle Fotos, Videos, Dokumente und Sprachnachrichten. Das Archiv enthält den gesamten Verlauf mit diesem Kontakt auf dieser Nummer, auch geschlossene Dialoge. In der Tabelle stehen Status, Richtungen und Nachrichtentypen als Wörter in der Sprache Ihres Kontos, die Zeit in Ihrer Zeitzone, die Spalten sind durch Semikolons getrennt.

Um nach Zeitraum, Nummer, Operator oder Kontakt zu exportieren, öffnen Sie **„Guthaben & Tarif“ → „Datenspeicherung“ → „Chats exportieren…“**.

Exportieren dürfen Inhaber und Buchhalter: Das Archiv enthält den gesamten Verlauf des Unternehmens. Enthalten ist nur, was nach der Aufbewahrungsfrist noch nicht gelöscht wurde.
