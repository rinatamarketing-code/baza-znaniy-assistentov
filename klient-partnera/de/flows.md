# Szenarien

## Was „Szenarien“ sind

Ein Szenario antwortet Kunden in WhatsApp und Telegram selbst: es begrüßt sie, zeigt Schaltflächen, stellt Fragen, speichert Antworten in der Kontaktkarte und übergibt den Dialog an einen Operator oder den KI-Agenten. Sie bauen es aus Blöcken wie ein Schema zusammen, ohne Programmierer.

**Wie Sie es bekommen.** Der Bereich „Szenarien“ erscheint im Menü des Kundenbereichs, wenn das Modul in Ihrem Tarif enthalten ist. Fehlt der Bereich, schreiben Sie Ihrem Manager oder an den „Support“.

**Wer mit Szenarien arbeitet.** Der Inhaber des Kundenbereichs erstellt und ändert sie. Ein Analyst kann nur ansehen. Operatoren sehen den Bereich nicht, aber in den Chats sehen sie die Markierung „vom Szenario geführt“.

## Wie Sie ein Szenario erstellen

Ein Szenario arbeitet erst nach „Veröffentlichen“. Bis dahin können Sie es ruhig ändern: Kunden sehen nichts.

### Schritt 1. Szenario anlegen

1. Öffnen Sie im Menü **„Szenarien“** und klicken Sie auf **„+ Neues Szenario“**.
2. Geben Sie einen Namen ein, zum Beispiel „Bestellannahme“.
3. Wählen Sie eine Vorlage und klicken Sie auf **„Als Vorlage nehmen“**:
   - **„Menü mit Schaltflächen“** — Begrüßung und Auswahlschaltflächen;
   - **„Anfrage erfassen“** — Fragen und Übergabe an einen Manager;
   - **„Neu beginnen“** — nur der Block „Start“, das Schema bauen Sie selbst.

### Schritt 2. Schema aufbauen

1. Klicken Sie auf der Registerkarte **„Schema“** auf einen Block — rechts öffnen sich seine Einstellungen.
2. Um einen Block hinzuzufügen, wählen Sie ihn links in der Liste: er wird sofort nach dem ausgewählten Block angeschlossen.
3. Im Text können Sie `{name}` für den Namen des Kunden und `{Feldname}` für den Wert eines Kontaktfelds schreiben. Zum Beispiel: „Guten Tag, {name}!“.
4. Änderungen werden automatisch gespeichert, Kunden sehen sie aber erst nach der Veröffentlichung.

**Wie Sie einen Pfeil ziehen.** Pfeile werden nicht mit der Maus gezeichnet: das Schema baut sie selbst aus den Einstellungen des Blocks.

1. Klicken Sie auf den Block, von dem der Pfeil ausgehen soll.
2. Wählen Sie rechts in der Liste, wohin es weitergeht:
   - bei einer Schaltfläche — die Liste neben ihrer Beschriftung;
   - bei einer Nachricht ohne Schaltflächen und bei „Tag und Feld“ — „Weiter“;
   - bei einer Frage — „Antwort angenommen“ und „Zweimal unpassend“;
   - bei einer Bedingung — „Ja“ und „Nein“;
   - bei einer Nachricht mit Schaltflächen zusätzlich „Ohne Schaltfläche geantwortet“.
3. In der Liste stehen alle Blöcke des Schemas, „— Ende des Szenarios —“ und die Gruppe „Neuer Block“: wählen Sie dort einen Eintrag, wird ein neuer Block gleich mit Pfeil angelegt.

Noch einfacher: wählen Sie einen Block im Schema und klicken Sie links in der Liste auf einen neuen Block — der Pfeil dorthin erscheint von selbst. Um einen Pfeil zu entfernen, wählen Sie „— Ende des Szenarios —“.

| Block | Was er macht |
| --- | --- |
| Nachricht | Text und bis zu 3 Schaltflächen in WhatsApp (Beschriftung bis 20 Zeichen). Jede Schaltfläche führt zu einem eigenen Block. |
| Frage | Stellt eine Frage und speichert die Antwort in einem Kontaktfeld. Die Antwort kann geprüft werden: Zahl, Telefonnummer, E-Mail. Passt sie nicht, fragt das Szenario einmal nach. |
| Bedingung | Teilt den Weg in „ja“ und „nein“: nach Feld oder Tag des Kontakts, Nummer, Arbeitszeit, Nachrichtentext. |
| Tag und Feld | Setzt oder entfernt Tags und schreibt einen Wert in ein Feld. |
| KI-Agent | Ab hier antwortet der KI-Agent aus dem Bereich „KI-Agenten“. |
| An Operator | Sendet eine letzte Nachricht und verschiebt den Dialog nach „Neu“. Sie können eine Notiz für den Operator hinterlassen. |
| Beenden | Letzte Nachricht; der Dialog kann sofort geschlossen werden. |

Blöcke mit der Markierung „Demnächst“ funktionieren noch nicht, sie kommen später.

### Schritt 3. Start einrichten

1. Öffnen Sie die Registerkarte **„Start und Regeln“** und wählen Sie, wann das Szenario startet:
   - **„Erste Nachricht im Dialog“** — der Kunde schreibt zum ersten Mal oder nach einem geschlossenen Dialog;
   - **„Schlüsselwörter“** — Wörter durch Komma getrennt (Bestellung, Lieferung, Preis);
   - **„Beliebige Nachricht“** — wenn der Dialog weder bei einem Operator noch beim KI-Agenten ist.
2. Markieren Sie unter **„Nummern & Bots“**, wo das Szenario arbeitet.
3. **„Reihenfolge“** ist wichtig, wenn Sie mehrere Szenarien haben: es startet das mit der kleineren Zahl.
4. Klicken Sie unten in der Karte auf **„Speichern“**.

### Schritt 4. Veröffentlichen

1. Klicken Sie auf **„Veröffentlichen“**. Es erscheint „Version 1 veröffentlicht: das Szenario läuft“.
2. Ist die Schaltfläche blass, enthält das Schema Fehler: die Liste über dem Schema und der rote Rahmen zeigen, was zu korrigieren ist.
3. Szenario vorübergehend anhalten — **„Deaktivieren“**, wieder einschalten — **„Aktivieren“**.
4. Nach Änderungen steht in der Liste „aktiv · mit Änderungen“: klicken Sie erneut auf „Veröffentlichen“.

### Schritt 5. Ergebnis verfolgen

- **„Statistik“** — wie viele Starts es in 30 Tagen gab, wie viele bis zum Ende kamen, an einen Operator oder den KI-Agenten gingen und wie viele Kunden jeden Block erreichten.
- **„Versionen“** — alle Veröffentlichungen. **„Diese Version wiederherstellen“** veröffentlicht das alte Schema erneut.
- In den Chats ist ein Dialog, den ein Szenario führt, mit „vom Szenario geführt“ markiert. Ein Operator kann „Vom Szenario übernehmen“ klicken oder einfach schreiben — das Szenario stoppt.

## Kosten und Grenzen

Oben im Bereich „Szenarien“ sehen Sie, wie viele Starts verbraucht und wie viele Szenarien aktiv sind. Die genauen Zahlen hängen von Ihrem Tarif ab, den Sie unter „Guthaben & Tarif“ sehen.

### Abrechnung

- **Ein Start** bedeutet: ein Kunde hat das Szenario von Anfang an durchlaufen. Ihr Tarif enthält eine bestimmte Zahl von Starts pro Kalendermonat.
- **Über dem Limit** wird entweder jeder Start zum Tarifpreis berechnet, oder neue Starts pausieren bis zum 1. des Monats. In der Detailansicht und in der Rechnung ist das die Zeile „Szenario-Starts über dem Tarif“.
- **Nachrichten und KI-Antworten** im Szenario werden wie üblich berechnet, getrennt von den Starts.
- Reicht das Guthaben für einen kostenpflichtigen Start nicht, beginnt kein neuer Start.

### Grenzen

- Wie viele Szenarien gleichzeitig aktiv sein dürfen, legt der Tarif fest („Aktive Szenarien: 1 von 3“).
- Schaltflächen in WhatsApp: höchstens 3 pro Nachricht, Beschriftung bis 20 Zeichen.
- Für einen Kunden startet ein Szenario höchstens einmal in 24 Stunden.
- Antwortet der Kunde lange nicht, endet das Szenario und der Dialog geht an einen Operator.
- Solange ein Szenario läuft, schweigen KI-Agent und automatische Antwort, und der Dialog ist nicht unter „Neu“.
- In WhatsApp antwortet ein Szenario nur auf Nachrichten des Kunden, im offenen 24-Stunden-Fenster.

## Wenn etwas nicht funktioniert

| Was Sie sehen | Was zu tun ist |
| --- | --- |
| Im Menü fehlt der Bereich „Szenarien“ | Das Modul ist nicht enthalten, oder Sie haben die Rolle Operator. Schreiben Sie Ihrem Manager oder melden Sie sich als Inhaber des Kundenbereichs an |
| Der Bereich ist sichtbar, aber es gibt keine Schaltflächen | Ein Analyst kann nur ansehen. Melden Sie sich als Inhaber des Kundenbereichs an |
| „Veröffentlichen“ ist blass | Das Schema enthält Fehler: siehe die Liste über dem Schema und die roten Blöcke |
| „Ihr Tarif erlaubt höchstens N aktive Szenarien“ | Deaktivieren Sie ein anderes Szenario oder schreiben Sie Ihrem Manager |
| Das Szenario ist veröffentlicht, antwortet aber nicht | Prüfen Sie „Start und Regeln“: ist die Nummer markiert, passt die Startbedingung. Der Dialog darf nicht bei einem Operator sein; derselbe Kunde durchläuft das Szenario einmal in 24 Stunden |
| Die Starts haben mitten im Monat aufgehört | Die Starts im Tarif sind verbraucht oder das Guthaben reicht nicht. Laden Sie das Guthaben auf oder schreiben Sie Ihrem Manager |
| Änderungen wirken nicht | Der Status ist „mit Änderungen“: klicken Sie auf „Veröffentlichen“ |
