# Aitu

Aitu ist ein weiterer Kanal, wie WhatsApp und Telegram. Menschen schreiben Ihrem Business-Chat in Aitu, und Ihre Operatoren antworten in den gemeinsamen „Chats“. Mit Aitu-Vorlagen können Sie Kampagnen senden, und Aitu kann ein Schritt einer Kaskade sein: Wird WhatsApp nicht zugestellt, geht die Nachricht an Aitu.

## So verbinden Sie Aitu

Den Business-Chat in Aitu verbindet Ihr Manager, Sie selbst verbinden ihn nicht.

1. Schreiben Sie an den „Support“, dass Sie Aitu verbinden möchten.
2. Der Manager verbindet Ihren Business-Chat und trägt Ihre Aitu-Vorlagen ein.
3. Sobald der Chat verbunden ist, erscheint er unter „Kanäle“ in der Tabelle „Ihre Kanäle“, und Aitu erscheint in „Chats“ und „Kampagnen“.

Den Namen, den Menschen in Aitu sehen, und die Texte der Vorlagen gibt Aitu selbst frei. Für Änderungen schreiben Sie Ihrem Manager.

## Aitu-Chats

Nachrichten aus Aitu kommen zusammen mit WhatsApp und Telegram in „Chats“ an. Der Chat hat ein Aitu-Symbol. Antworten, den Chat an Kollegen übergeben, ihn schließen, KI-Agent und Szenarien nutzen Sie wie in WhatsApp.

- **Es gibt kein 24-Stunden-Fenster.** Hat die Person Ihnen in Aitu bereits geschrieben und den Chat nicht blockiert, können Sie jederzeit antworten.
- **Status:** „gesendet“ und „gelesen“. Den Status „zugestellt“ gibt es in Aitu nicht.
- **Dateien:** Fotos, Videos, Audio und Dokumente (png, jpg, mp4, mp3, wav, pdf, docx, xlsx) bis 50 MB. Sprachnachrichten können nicht gesendet werden.
- **Schaltflächen:** bis zu 10 pro Nachricht. Link-Schaltflächen gibt es nicht, ein Link geht als Textzeile.
- Korrigiert die Person ihre Nachricht in Aitu, zeigt der Chat den neuen Text.
- Die Telefonnummer sendet Aitu nicht immer. Dann ist der Kontakt mit „Aitu, ohne Nummer“ markiert. Kommt die Nummer und ist sie schon in Ihren Kontakten, landet der Verlauf in einer Karte.

## Zuerst schreiben

Die erste Nachricht an eine Person in Aitu kann nur eine Aitu-Vorlage sein.

1. Klicken Sie in „Chats“ auf **„+ Schreiben“**.
2. Wählen Sie in der Zeile „Kanal“ **Aitu**. Bei mehreren Business-Chats wählen Sie, von welchem Sie schreiben.
3. Geben Sie die Telefonnummer ein, klicken Sie auf **„Chat öffnen und Vorlage wählen“** und wählen Sie die Vorlage.

Hat die Person auf dieser Nummer kein Aitu, wird die Vorlage nicht gesendet, und Sie sehen den Grund sofort. Antwortet die Person, geht der Verlauf im selben Chat weiter.

Aus einem offenen WhatsApp-Chat macht dasselbe die Schaltfläche **„Schreiben“** in der Aitu-Zeile im Block „Kanäle“ rechts. Solange die Person Ihnen in Aitu nicht geschrieben hat, steht unten im Chat statt des Antwortfelds die Schaltfläche „Vorlage senden“.

## Aitu-Vorlagen

Aitu-Vorlagen gibt Aitu frei, und Ihr Manager trägt sie auf der Plattform ein. In Ihrem Konto können Sie keine Aitu-Vorlage anlegen: Zum Hinzufügen, Ändern oder Entfernen schreiben Sie Ihrem Manager.

Ihre Aitu-Vorlagen stehen unter „Vorlagen“ auf dem Reiter **„Aitu“**: Name, Business-Chat, Sprache und Kampagnenpreis laut Ihrem Tarif. Eine Vorlage können Sie sich per Telefonnummer zum Test senden. Mehr dazu unter [Vorlagen](tpl.md).

## Kampagne in Aitu

1. Öffnen Sie „Kampagnen“ → „Kampagne erstellen“.
2. Klicken Sie oben in der Zeile „Kanal“ auf **„Aitu“**. Bei mehreren Business-Chats wählen Sie den Chat.
3. Wählen Sie eine Aitu-Vorlage und ein Adressbuch. Rechts sehen Sie die „Vorschau in Aitu“.
4. Füllen Sie die Variablen aus und senden Sie die Kampagne sofort oder nach Zeitplan.

Gut zu wissen:

- Die Vorlage geht an die Telefonnummer, auch wenn die Person Ihnen in Aitu noch nie geschrieben hat. Kontakte ohne Nummer werden übersprungen.
- Ein Variablenwert darf höchstens 20 Zeichen lang sein. Ein Kontakt mit längerem Wert wird übersprungen.
- Werbung geht nur an Personen mit Einwilligung und nur in den Werbezeiten. Servicenachrichten (Codes, Bestellungen) gehen an alle mit Nummer.
- Der Kampagnenbericht zeigt „Gesendet“ statt „Zugestellt“. „An Nicht-Leser erneut senden“ gibt es in Aitu nicht.

Mehr dazu unter [Kampagnen](camp.md).

## Kaskade mit Aitu

Eine Kaskade sendet die Nachricht selbst an den nächsten Kanal, wenn sie im ersten nicht zugestellt wurde. Zum Beispiel WhatsApp → Aitu → SMS.

- Die Kette richten Sie unter „Kampagnen“ → Reiter **„Kaskade“** ein. Aitu kann der erste oder ein späterer Schritt sein.
- In „Kampagne erstellen“ wählen Sie im Block **„4. Falls nicht zugestellt“** die Kette, die Aitu-Vorlage für den Aitu-Schritt und ihre Variablenwerte.
- Der Aitu-Schritt gilt als zugestellt, sobald Aitu die Nachricht angenommen hat. Nutzt die Kette „kein „gelesen“ innerhalb von N Minuten“, wartet die Plattform auf „gelesen“.
- Die Kaskade funktioniert in Kampagnen und bei API-Nachrichten. In „Chats“ und bei „+ Schreiben“ gibt es keine Kaskade.

Mehr dazu unter [Kampagnen](camp.md), Abschnitt „Kaskade „falls nicht zugestellt““.

## Preise und Abbuchung

- Die Aitu-Preise stehen unter „Guthaben & Tarif“ → Reiter „Tarif“, Block **Aitu**. Steht dort statt eines Preises „im Tarif enthalten“, zahlen Sie für diese Nachrichten nicht extra.
- Aitu hat keinen Status „zugestellt“, daher wird eine Nachricht direkt nach dem Senden abgebucht, nicht nach der Zustellung wie bei WhatsApp.
- Ist die Person nicht in Aitu oder hat sie den Chat blockiert, wird ihr die Kampagnennachricht nicht gesendet und nichts abgebucht. Das für sie reservierte Geld geht auf Ihr Guthaben zurück.
- Eine Kampagne mit Kaskade reserviert Geld für den teuersten Weg. Der Überschuss kommt zurück, wenn die Kaskade endet.
- Antworten des KI-Agenten werden als KI-Antworten bezahlt, nicht als Aitu-Nachrichten.
- Abbuchungen sehen Sie unter „Guthaben & Tarif“ → „Vorgänge“ als Zeile für Aitu-Nachrichten, jede einzelne Nachricht im „Einzelnachweis“.

## Einschränkungen

- Die erste Nachricht kann nur eine Aitu-Vorlage sein.
- Sprachnachrichten können nicht gesendet werden; Dateien bis 50 MB.
- Kampagnenvorlagen sind nur Text; ein Variablenwert hat höchstens 20 Zeichen.
- Ein Tageslimit oder eine Qualitätsbewertung wie bei einer WhatsApp-Nummer gibt es bei Aitu nicht.
- Wer Ihren Business-Chat blockiert, kommt auf die Stoppliste für Aitu. In WhatsApp und Telegram können Sie dieser Person weiterhin schreiben. Schreibt die Person Ihnen in Aitu wieder, wird der Eintrag automatisch entfernt.

Noch Fragen? Schreiben Sie an den „Support“.
