# API & Webhooks

Alles, was Sie im Konto tun, geht auch über die API: Nachrichten und Vorlagen senden, Kontakte und Kampagnen verwalten, Status und Einzelnachweis abrufen.

## API-Schlüssel erstellen

1. Öffnen Sie **„API & Webhooks“** (für den Inhaber).
2. Klicken Sie im Reiter **„API-Schlüssel“** auf **„+ Schlüssel erstellen“**.
3. Legen Sie einen **Namen** fest (zum Beispiel „Website“ oder „Buchhaltung“), die **Rechte** und optional ein Datum **„Gültig bis“**. Die Rechte eines Schlüssels entsprechen einer Rolle: Inhaber, Operator, Buchhaltung oder Analyst. Was jede Rolle darf, steht in der Tabelle «Rollen» unter [«Benutzer»](users.md); das Schlüsselfenster nutzt dieselben Beschreibungen. Geben Sie einem Schlüssel nur die Rechte, die das System braucht.
4. Klicken Sie auf **„Erstellen“** und **kopieren Sie den Schlüssel sofort**: Er wird nur einmal angezeigt.
5. Senden Sie den Schlüssel im Header der Anfrage: `Authorization: Bearer wa_…`.

Alle Methoden sind mit Beispielen über die Schaltfläche **„📘 API-Beschreibung“** oben auf der Seite beschrieben. Dort können Sie Anfragen ausprobieren: Klicken Sie auf **Authorize**, fügen Sie den Schlüssel ein und dann bei der gewünschten Methode auf **Try it out**.

Über die API gesendete Nachrichten sehen Sie im **Einzelnachweis** im Bereich **API** mit Status und Preis. In den Chats erscheinen sie nicht. Antwortet der Kunde, öffnet sich der Dialog in den Chats im Ordner „Neu“, und Ihre Nachricht ist im Verlauf zu sehen.

## Vorlage über die API senden

Eine Vorlage wird per **Name** angegeben, wie im Bereich «Vorlagen». Eine Anfrage `POST /api/messages` enthält immer vier Felder:

- `channel` — der Kanal: `whatsapp`;
- `from` — Ihre Absendernummer in beliebiger Form, z. B. `+7 701 327 08 71`;
- `template_name` — der Vorlagenname, z. B. `kod_na_saite`;
- `language` — die Vorlagensprache, z. B. `ru`.

```json
{ "channel": "whatsapp", "from": "+7 701 327 08 71", "phone": "+77011234567", "template_name": "kod_na_saite", "language": "ru", "params": ["4821"] }
```

Fehlt ein Feld, nennt die API genau welches. Hat die Nummer keine Vorlage mit diesem Namen oder dieser Sprache, listet die Antwort die vorhandenen Sprachen auf. Kampagnen über die API (`POST /api/broadcasts`) geben die Vorlage genauso an.

## Datei per Link senden

Ein Bild, Dokument, Video oder Audio muss nicht vorab hochgeladen werden: Sie können einen Link dazu angeben. Die Plattform lädt die Datei selbst herunter, prüft sie und sendet sie. Eine Kopie der Datei bleibt im Nachrichtenverlauf.

1. Schalten Sie beim Schlüssel **«Dateien per Link»** ein: das Häkchen im Fenster des neuen Schlüssels oder den Link **«einschalten»** in der Spalte «Von wo er funktioniert». Standardmäßig ist es bei Schlüsseln ausgeschaltet. Steht neben «ja» **«aber auf der Plattform noch nicht eingeschaltet»**, sind Dateien per Link bei uns noch nicht eingeschaltet: wenden Sie sich an Ihren Manager und laden Sie die Datei bis dahin über `POST /api/media` hoch und übergeben Sie `media_id`.
2. Übergeben Sie in der Anfrage `POST /api/messages` statt `media_id` das Feld `media_url` — einen direkten `https://`-Link zu einer Datei, die sich ohne Anmeldung öffnet. Geben Sie Kanal und Absendernummer an: `channel` und `from` (oder `channel_id`).
3. Die Bildunterschrift ist das optionale Feld `caption`. Der Dokumentname wird aus dem Link übernommen; einen eigenen Namen können Sie in `filename` und den Dateityp in `mime` übergeben.

```json
{ "channel": "whatsapp", "from": "+7 701 327 08 71", "phone": "+77011234567", "media_url": "https://shop.kz/files/check-1024.pdf", "caption": "Ihr Beleg" }
```

Konnte die Datei nicht heruntergeladen werden, wird die Nachricht nicht gesendet und nicht berechnet; die Antwort enthält einen verständlichen Grund und seinen Code im Feld `code`:

| Code | Was ist passiert |
| --- | --- |
| `media_url_invalid` | der Link ist nicht `https://`, enthält Login und Passwort oder führt zu einer geschlossenen Adresse |
| `media_url_unreachable` | die Website antwortete mit einem Fehler, die Datei öffnete sich nicht oder wurde nicht rechtzeitig heruntergeladen |
| `media_too_large` | die Datei ist größer als erlaubt (WhatsApp: Bild 5 MB, Video und Audio 16 MB, Dokument 100 MB) |
| `media_type_unsupported` | eine solche Datei kann nicht in den Kanal gesendet werden, oder unter dem Link öffnete sich eine Webseite |
| `media_blocked` | die Datei hat die Virenprüfung nicht bestanden |
| `media_url_busy` | bei Ihnen werden bereits viele Dateien gleichzeitig heruntergeladen: etwas später wiederholen |
| `media_url_key_off` | beim Schlüssel sind «Dateien per Link» ausgeschaltet |
| `media_url_off` | Dateien per Link sind auf der Plattform noch nicht eingeschaltet: wenden Sie sich an Ihren Manager |

Die Regeln der Kanäle ändern sich nicht: In WhatsApp geht eine normale Nachricht mit Datei nur innerhalb von 24 Stunden nach der letzten Nachricht der Person; außerhalb dieses Fensters — nur eine Vorlage. Bei einer Vorlage mit Bild im Kopf wird der Dateilink wie bisher in `header_media.link` übergeben.

## Schlüssel und Webhooks einer Abteilung

Ist das Modul „Abteilungen“ aktiv, wählen Sie für einen neuen API-Schlüssel und einen neuen Webhook **„Für wen“**: das ganze Unternehmen oder eine Abteilung. Ein Abteilungsschlüssel arbeitet nur mit den Nummern der Abteilung: deren Dialogen, Vorlagen und Kampagnen. Ein Abteilungs-Webhook erhält nur Ereignisse der Nummern der Abteilung. Die Nummern werden bei jeder Anfrage aus der Abteilung genommen: eine neu zugeordnete Nummer ist sofort verfügbar. Wird die Abteilung archiviert, haben ihr Schlüssel und Webhook keine Nummern mehr. Nummern lassen sich bei Abteilungsschlüssel und -Webhook nicht manuell markieren.

## Schlüssel verwalten

Oben auf der Seite gibt es die Reiter **„API-Schlüssel · N“** und **„Webhooks · N“**. Die Tabelle „Ihre Schlüssel“ zeigt Name und Ersteller, Anfang des Schlüssels, **was er darf** (Rechte der Rolle), **von wo er funktioniert** (erlaubte Adressen und Nummern), die **letzte Anfrage** (wann und was) sowie Status und Laufzeit: „aktiv“, „abgelaufen“ oder „widerrufen“.

Klicken Sie auf **„Widerrufen“**, wenn ein Schlüssel nicht mehr gebraucht wird oder in fremde Hände geraten sein könnte. Anfragen mit diesem Schlüssel funktionieren sofort nicht mehr.

## Sicherheit

- Senden Sie den Schlüssel nicht per E-Mail oder Chat und speichern Sie ihn nicht im Website-Code.
- Legen Sie für jedes System (Website, CRM, Buchhaltung) einen eigenen Schlüssel an, dann können Sie einen widerrufen, ohne die anderen anzufassen.

## SMS-Schutz und „Schutzprotokoll“

SMS über die API sind gegen Pumping-Betrug geschützt: wenn ein Angreifer über ein Formular auf Ihrer Website Tausende SMS an fremde Nummern sendet.

- **Ein Schlüssel für SMS braucht eine Adressliste.** Tragen Sie die Adresse Ihres Servers unter „Erlaubte Adressen“ des Schlüssels ein. Kommen oft Anfragen von fremden Adressen, sperrt die Plattform den Schlüssel vorübergehend.
- **Limits.** SMS pro Nummer, Pause zwischen SMS an eine Nummer, Anzahl verschiedener Nummern pro Stunde, Tag, Woche und Monat, erlaubte Länder. Ein neuer Schlüssel hat in den ersten Tagen niedrigere Limits. Bei 80 % eines Limits erhalten Sie eine „Sicherheit“-Benachrichtigung. Ihr Manager kann die Limits erhöhen.
- **Die Nummer wird vor dem Versand geprüft.** Nummern ohne Ländervorwahl, +7-Nummern mit anderer Länge als 11 Ziffern und Nummern, die mit 8 beginnen, werden nicht gesendet.
- **Schlüssel selbst sperren**, z. B. bei Verdacht auf ein Leck: Schaltfläche **„Sperren“** beim Schlüssel. Ihre eigene Sperre heben Sie dort auch auf. Die Sperre ist vorübergehend, der Schlüssel wird nicht widerrufen. Eine Sperre durch die Plattform oder den Manager hebt Ihr Manager auf.
- **Das „Schutzprotokoll“** (Tab auf dieser Seite) zeigt, was ausgelöst wurde, was die Plattform getan hat und was aufgehoben wurde. Wenn der Verkehr von Ihnen stammt, klicken Sie **„Verkehr ist legitim“**: die Regel löst einen Tag lang nicht aus. Eine vom Schutz gestoppte SMS ist in „Details“ als „Vom Schutz nicht gesendet“ markiert.

**Das Modul Shield** (schaltet Ihr Manager frei) ergänzt Betrugsanzeichen (aufeinanderfolgende Nummern, gleicher Text, Spitzen, wenig Zustellung, wiederholte Codes), die Prüfung riskanter Ziele, manuelle Bestätigung verdächtiger SMS, geplante Aktionen (Spitzen in diesen Stunden gelten nicht als verdächtig), CSV-Export des Protokolls und den Webhook „SMS-Schutz“. Mit Shield sehen Sie auch nicht erreichbare Nummern: eine Markierung in „Kontakte“ und das Kästchen „Nicht erreichbare Nummern entfernen“ in einer SMS-Kampagne. Wie viel diesen Monat abgefangen wurde, steht im „Schutzprotokoll“. Ohne Shield zeigen das Protokoll und die SMS-Kampagne, wie viele SMS an nicht erreichbare Nummern gingen oder gehen würden und wie viel Sie sparen könnten.

## Telegram über die API

Ein Telegram-Bot funktioniert über dieselbe API wie eine WhatsApp-Nummer. Der Bot hat eine eigene Kanal-ID (`chn_…`), sichtbar in der Kanalliste (`GET /api/channels`, Feld `kind: telegram`).

- **Nachricht senden:** dieselbe Sendemethode, mit Bot-ID und Kontakt-ID. Eine Telefonnummer reicht für Telegram nicht: Die Person teilt sie dem Bot womöglich nicht mit.
- **Die Person schreibt zuerst.** Solange sie im Bot nicht auf „Start“ getippt oder ihm geschrieben hat, können Sie ihr in Telegram nicht schreiben.
- **Kein 24-Stunden-Fenster, keine Vorlagen.** Sie können jederzeit schreiben, solange die Person den Bot nicht blockiert hat.
- **Status:** nur „gesendet“ oder „Fehler“. Telegram meldet weder Zustellung noch Lesen.
- **Preis** laut Ihrem Tarif, abgebucht direkt nach dem Senden. Eingehende Nachrichten sind im Tarif enthalten. Der Nachrichtenzähler pro Bot ist ebenfalls über die API abrufbar.
- **Das Bot-Token** wird nie über die API übertragen: Ein neuer Bot wird über einen Link erstellt, das Token eines bestehenden Bots trägt Ihr Manager ein.

Details und Beispiele im Abschnitt **Telegram** der API-Beschreibung (Link **Swagger**).

## Aitu und SMS über die API

**Aitu.** Ein Aitu-Business-Chat hat eine eigene Kanal-ID (`chn_…`, in der Kanalliste `kind: aitu`). Eine Aitu-Vorlage wird mit derselben Methode gesendet wie eine WhatsApp-Vorlage: `channel` — `aitu`, `from` — Name des Business-Chats, `template_name`, `language` und die Werte der Variablen. Die Vorlage geht an die Telefonnummer, Sie können also zuerst schreiben. Normaler Text geht nur in einen offenen Dialog: Die Person muss zuerst in den Business-Chat schreiben. Aitu-Vorlagen trägt Ihr Manager ein.

**SMS.** Eine einzelne SMS kann nicht mit der Methode zum Senden von Nachrichten verschickt werden. Über die API geht eine SMS als Kampagne (mit der ID des SMS-Kanals, dem Text und dem Absendernamen) oder als Kaskadenschritt (siehe unten). SMS-Anbindung und Absendernamen finden Sie unter „Kanäle“ → SMS.

Ausführlich mit Beispielen — in den Abschnitten **Aitu**, **SMS** und **Kaskade** der API-Beschreibung (Link **Swagger**).

## Kaskade über die API

Eine Vorlagennachricht über die API kann eine Kaskade haben: Wird WhatsApp nicht zugestellt, sendet die Plattform selbst den nächsten Schritt der Kette (Aitu, SMS). Ketten werden unter „Kampagnen“ → „Kaskade“ eingerichtet, bei der Kette muss „API-Nachrichten“ markiert sein. Fügen Sie der Anfrage `POST /api/messages` hinzu:

- `cascade` — Name der Kette, zum Beispiel `"Акции"`, oder `true` für die Standardkette;
- `sms_text` — Text des SMS-Schritts, `{имя}` ist der Name des Empfängers;
- `aitu_template` und `aitu_params` — Name der Aitu-Vorlage und Variablenwerte, wenn die Kette Aitu enthält.

```json
{ "channel": "whatsapp", "from": "+7 701 327 08 71", "phone": "+77011234567", "template_name": "sale_weekend", "language": "ru", "cascade": "Акции", "sms_text": "{имя}, скидка 20% до воскресенья!" }
```

Die Antwort enthält `cascade.id`, die Kaskadennummer. Bei welchem Schritt sie ist: `GET /api/cascade-runs/{id}`. Das Ergebnis kommt mit dem Webhook „Kaskade beendet“ (`cascade.finished`): bei welchem Schritt und in welchem Kanal zugestellt oder nicht. Ist für einen Schritt nichts festgelegt (kein `sms_text`), wird er übersprungen.

## Webhooks: Ereignisse an Ihren Server

Ein Webhook ist eine Adresse Ihres Systems (CRM, Buchhaltung, Analytik), an die die Plattform Ereignisse sofort sendet: eine Nachricht ist eingegangen, ein Status hat sich geändert, ein Dialog wurde geöffnet oder geschlossen usw. Sie können mehrere Adressen anlegen, jede mit eigenen Ereignissen.

1. Öffnen Sie **„API & Webhooks“** → Tab **„Webhooks“**.
2. Klicken Sie auf **„+ Adresse hinzufügen“**, geben Sie einen **Namen** und die **Adresse** ein — nur `https://`. Interne Adressen werden nicht angenommen: `localhost`, `10.x`, `192.168.x` und Namen, die auf solche Adressen verweisen.
3. Wählen Sie die **Ereignisse**. Bei mehreren Nummern oder Bots können Sie **Kanäle** wählen; leer bedeutet alle.
4. Klicken Sie auf **„Speichern“** und **bewahren Sie das Geheimnis** `whsec_…` auf: Jedes Ereignis ist damit signiert. Erneut anzeigen — **„Anzeigen“** in den Einstellungen der Adresse.
5. Klicken Sie auf **„Testereignis senden“** und prüfen Sie, dass Ihr Server mit einem 2xx-Code geantwortet hat.

**Welche Ereignisse es gibt.** Nachrichten: eingehend, Status ausgehender Nachricht, ausgehend aus dem Konto, Transkript der Sprachnachricht, Kaskade beendet. Dialoge: neu, zugewiesen oder übergeben, geschlossen, 24-h-Fenster schließt bald. Kontakte: neu, Antwort auf die Einwilligungsanfrage, abgemeldet, von der Sperrliste entfernt. Kampagnen und Vorlagen: Statuswechsel der Kampagne mit Ergebnissen, Vorlagenstatus. Nummer, Bot, Geld: Qualität und Limit der Nummer, Nummer oder Bot verbunden oder getrennt, wenig Guthaben, Aufladung gutgeschrieben. Der Inhalt jedes Ereignisses steht in der API-Beschreibung (Swagger). Das Feld `channel.name` ist der Name des Kanals: bei einer WhatsApp-Nummer der Name, den Kunden in WhatsApp sehen (von Meta bestätigt), oder eine Bezeichnung Ihres Managers; bei einem Telegram-Bot der Name des Bots.

**Signatur prüfen.** Der Header `X-Webhook-Signature` enthält `t=<Zeit>,v1=<Signatur>`. Berechnen Sie HMAC-SHA256 mit dem Geheimnis über die Zeichenkette `<Zeit>.<Request-Body>` und vergleichen Sie mit `v1`. Der Header `X-Webhook-Event-Id` ist die Ereignis-ID: Damit verwerfen Sie Wiederholungen. Die bisherigen Header `X-Devino-Signature` und `X-Devino-Event-Id` kommen weiterhin mit denselben Werten, eine bestehende Prüfung funktioniert also weiter. Das Webhook-Geheimnis lässt sich nicht mit einem API-Schlüssel anzeigen oder ändern: nur hier im Kundenbereich.

**Wenn Ihr Server nicht antwortet.** Wir wiederholen mit wachsender Pause, mehrmals innerhalb eines Tages. Die Schaltfläche **„Protokoll“** zeigt, was gesendet wurde, was Ihr Server geantwortet hat und wie viele Versuche es gab; ein fehlgeschlagenes Ereignis lässt sich **„Wiederholen“**. Nimmt eine Adresse lange keine Ereignisse an, deaktivieren wir sie und benachrichtigen den Inhaber; Sie können sie in den Einstellungen der Adresse wieder aktivieren.

Der Tab gehört zum Modul „API“. Wenn Sie ihn nicht sehen, wenden Sie sich an Ihren Manager.
