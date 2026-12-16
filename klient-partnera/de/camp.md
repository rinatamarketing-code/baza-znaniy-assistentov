# Kampagnen

Eine Kampagne sendet eine freigegebene Vorlage an alle Kontakte eines Adressbuchs. Vor dem Start prüft die Plattform die „Gefahrenzonen“ und zeigt eine „Ampel“.

## Kampagne erstellen

1. Öffnen Sie den Tab **„Kampagne erstellen“** und geben Sie einen Namen ein, zum Beispiel „Winterschlussverkauf“.
2. Wenn Sie mehrere Kanäle verbunden haben, wählen Sie oben in der Zeile **„Kanal“** den gewünschten: WhatsApp, Telegram oder Aitu. Die Zeile zeigt nur verbundene Kanäle. Wählen Sie dann eine freigegebene Vorlage und ein Adressbuch.
3. Füllen Sie die Variablen aus («Variable 1», «Variable 2» usw.): mit Text oder einem Feld aus dem Buch (zum Beispiel «Variable 1» = Kontaktname). Hat die Vorlage ein Bild, Video oder Dokument in der Kopfzeile, klicken Sie auf **«Datei wählen»** oder fügen Sie einen https://-Link ein.
4. Legen Sie den Start fest: Datum und Uhrzeit im Format `25.11.2026, 10:00` eintragen oder auf **«Datum und Uhrzeit wählen»** klicken. Leer — die Kampagne geht sofort raus. Die Uhrzeit gilt in der Zeitzone Ihres Unternehmens, sie steht unter dem Feld (die Uhr Ihres Computers spielt keine Rolle). Eine Uhrzeit in der Vergangenheit wird nicht angenommen. Die Geschwindigkeit ist die Zahl der Nachrichten pro Sekunde; über die Grenze des Kanals lässt sie sich nicht setzen.
5. Rechts sehen Sie die **Vorschau**: die Nachricht so, wie der Empfänger sie sieht, mit Daten aus dem Buch (mit den Pfeilen blättern Sie durch die Empfänger). Darunter steht die **Prognose**: Anzahl Empfänger, wie viele ausgeschlossen sind, Kosten und Reservebetrag. Hindert etwas den Start, erscheint unter den Tasten der Block **«Vor dem Start noch zu tun»** mit einem Punkt pro Aufgabe (Variable ausfüllen, Bild hinzufügen, Guthaben aufladen — mit der Taste «Aufladen»).
6. Klicken Sie auf **„Starten“** oder **„Planen“**.

Eine Kampagne wird mit etwa 40 Nachrichten pro Sekunde von einer Nummer versendet: 10.000 Nachrichten dauern etwa 4 Minuten. Den Fortschritt sehen Sie in der Kampagnenkarte.

## Ampel

Vor dem Start prüft die Plattform:

- die Vorlage ist aktiv, die Nummer funktioniert;
- das Guthaben reicht (oder das Kreditlimit bei Nachzahlung);
- Qualität der Nummer und das 24-Stunden-Limit von Meta. Gibt es mehr Empfänger als das restliche Limit für heute, zeigt die Zeile „Versandzeit“, wie viele heute rausgehen und in wie vielen Tagen der Rest folgt;
- Abmeldungen der letzten 7 Tage: über 2 % ist Gelb;
- Versand an die gesamte Basis ohne Testteil;
- erlaubte Uhrzeiten für Werbung;
- Variablen sind für alle Empfänger ausgefüllt.

Grün heißt alles in Ordnung. Gelb heißt, Sie können starten, aber es gibt ein Risiko. Rot heißt, der Start ist gesperrt, bis Sie die Ursache beheben.

Automatisch ausgeschlossen werden die Sperrliste (bei Werbung), Kontakte ohne Einwilligung und Kontakte ohne Daten für die Variablen. Die Sperrliste selbst kann nicht als Empfänger gewählt werden.

## Testteil

Die Nachricht geht zuerst an einen kleinen Teil der Basis. Die Plattform wartet und beobachtet die Abmeldungen. Liegen sie unter 2 %, läuft die Kampagne von selbst weiter. Liegen sie darüber, pausiert sie mit Begründung, und Sie entscheiden, ob es weitergeht.

## Große Werbekampagne

Geht eine Werbekampagne an mehr als 1.000 Empfänger, müssen Sie zum Start den Firmennamen eingeben. Das schützt vor versehentlichen Klicks.

## Geld

Beim Start werden die geschätzten Kosten auf dem Guthaben **reserviert**. Berechnet werden nur zugestellte Nachrichten. 24 Stunden nach Ende der Kampagne kehrt die ungenutzte Reserve auf das Guthaben zurück, und Sie erhalten eine Benachrichtigung mit dem Ergebnis.

Konnte eine Nachricht nicht gesendet werden, geht ihre Reserve sofort aufs Guthaben zurück. Im Bericht zeigt der Block **„Geld“**, wie viel schon **zurück auf dem Guthaben** ist und wie viel noch **reserviert** ist: bei einem laufenden Versand wird der Rest nach der Zustellung frei, bei einem pausierten wartet er, bis Sie fortsetzen oder abbrechen. Die Zeit **„Angehalten“** im Block „Versand“ ist der Moment der Pause. Steht bei der Pause „kein Zugriff auf die Nummer“, schreiben Sie dem Support: Wir prüfen die Anbindung der Nummer.

## Steuerung

- **Pause** und **Fortsetzen** — jederzeit.
- **Kampagne abbrechen** — nicht gesendete Nachrichten gehen nicht raus, die Reserve kehrt auf das Guthaben zurück.
- Pausiert Meta die Vorlage, pausieren alle Kampagnen mit ihr von selbst.

## Liste der Versände

Über der Liste: Kanalumschalter (**„Alle Kanäle · WhatsApp · Telegram“**, wenn es mehr als einen Kanal gibt) und Statusumschalter (**alle, pausiert, geplant, läuft, gesendet, Entwürfe, abgebrochen**) mit Zahlen, Suche nach Namen und die Schaltfläche **„Exportieren“** (die gefilterte Liste als CSV für Excel). Der Kanal wird als Symbol angezeigt. **Zugestellt, gelesen und geantwortet** in Prozent der Empfänger. Bei Telegram statt „gelesen“ – Klicks auf Schaltflächen mit Sternchen: Telegram meldet kein Lesen.

Jede Zeile hat eine Hauptschaltfläche: **„Weiter“** beim Entwurf, **„Ändern“** beim geplanten, **„Pause“** beim laufenden, **„Aufladen“** beim wegen Guthaben pausierten, **„Bericht“** beim abgeschlossenen Versand. Alles andere unter **„⋯“**: „Bericht öffnen“, „Pause“, „Weiter“, „Abbrechen“.

## Bericht zum Versand

Im Titel: Kanalsymbol und Status. Darunter 5 Zahlen: **Empfänger** (und Adressbuch), **zugestellt** (bei Telegram: gesendet), **gelesen** (bei Telegram: Schaltfläche geklickt), **geantwortet**, **nicht zugestellt** (und wie viele sich abgemeldet haben). Block **„Versand“**: Vorlage oder Bot mit Text und Schaltflächen, Start, Ende oder Stopp, Geschwindigkeit, Steuerschaltflächen. Block **„Geld“**: Reserve, abgebucht, Restreserve. Block **„Nicht zugestellt und Abmeldungen“** – Gründe in verständlichen Worten mit Anzahl der Empfänger. Ist der Versand pausiert, zeigt ein Hinweis oben den Grund und wie viele gesendet wurden; bei zu wenig Guthaben gibt es die Schaltfläche **„Aufladen“**.

**An Nicht-Leser erneut senden** (nur WhatsApp, nach Abschluss des Versands): Die Schaltfläche im Block „Versand“ zeigt, wie vielen die Nachricht zugestellt, von ihnen aber nicht gelesen wurde. Sie erstellt einen Entwurf „… — повтор“ mit derselben Vorlage und denselben Parametern nur für sie. Prüfen Sie ihn und klicken Sie „Starten“: Sperrliste, Abgemeldete und das WhatsApp-Werbelimit werden wie immer beim Start berücksichtigt. Die Wiederholung ist ein neuer Versand und wird pro Zustellung berechnet.

## Versand in Telegram

Wenn Sie einen Bot verbunden haben, wählen Sie oben in der Zeile „Kanal“ die Schaltfläche „Telegram“. Eine Vorlage ist nicht nötig:

- **Text** mit bis zu 4096 Zeichen (mit Bild oder Datei bis zu 1024). Die Taste **«+ Kundenname»** fügt `{имя}` ein, das durch den Namen des Empfängers ersetzt wird.
- **Bild oder Datei** — ein Anhang.
- **Schaltflächen** — ein Link zur Website oder eine Antwort-Schaltfläche (ein Tippen kommt als Nachricht im Chat an). Wie viele erlaubt sind, steht im Formular.
- **Art: Werbung oder Service.** Werbung erhält eine Person nicht öfter als im Formular angegeben (standardmäßig 3-mal in 7 Tagen) und nur während der Werbezeiten; wer das Limit erreicht hat, bekommt sie nicht. Service-Nachrichten (zu Bestellung, Termin) haben dieses Limit nicht.
- **An mich senden.** Geben Sie Ihren Telegram-@username ein und erhalten Sie die Nachricht wie ein Kunde. Schreiben Sie dem Bot zuerst selbst („Start“ drücken), sonst kann er Ihnen nicht schreiben. Der Test wird als eine Nachricht abgebucht.

Nur wer dem Bot selbst geschrieben hat, erhält den Versand; die übrigen erscheinen in der Prognose als „Haben dem Bot nicht geschrieben“. Telegram hat keinen Status „zugestellt“, daher wird eine Nachricht sofort beim Senden abgebucht. Im Bericht des Versands steht, wie viele danach den Bot blockiert, eine Antwort-Schaltfläche getippt oder dem Bot geschrieben haben. Taps auf Link-Schaltflächen meldet Telegram nicht.

## Versand in Aitu

Aitu-Vorlagen werden von Aitu selbst angelegt und freigegeben, Ihr Manager trägt sie auf der Plattform ein. Für einen Versand in Aitu wählen Sie oben in der Zeile „Kanal“ die Schaltfläche **„Aitu“**. Haben Sie mehrere Business-Chats, wählen Sie zuerst den Business-Chat. Die Liste „Aitu-Vorlage“ zeigt nur die Aitu-Vorlagen dieses Chats, rechts steht „Vorschau in Aitu“. Gibt es noch keine Aitu-Vorlagen, schlägt die Plattform vor, Ihrem Manager zu schreiben. Danach wird der Versand genauso erstellt wie in WhatsApp:

- **Empfänger** — ein Adressbuch. Die Vorlage geht an eine 11-stellige Telefonnummer, auch wenn die Person dem Business-Chat noch nie geschrieben hat. Kontakte ohne Nummer erscheinen in der Prognose als „Keine Telefonnummer“.
- **Variablen** heißen wie in der Aitu-Vorlage, zum Beispiel number in doppelten geschweiften Klammern. In Aitu darf ein Variablenwert höchstens 20 Zeichen lang sein; Kontakte mit längerem Wert werden übersprungen.
- **Werbung** geht nur an Personen mit Einwilligung, nicht öfter als das Werbelimit und nur zu den Werbezeiten. **Service**-Nachrichten (Codes, Bestellungen) gehen an alle mit Nummer.

Aitu kennt keinen Status „zugestellt“, deshalb wird eine Nachricht sofort beim Senden abgebucht. Ist eine Person nicht in Aitu oder hat sie den Chat blockiert, wird die Nachricht nicht gesendet und nicht abgebucht, die Reserve dafür geht auf das Guthaben zurück. Wer den Chat blockiert hat, kommt auf die Stoppliste für Aitu. Ein Tageslimit von Meta und eine Nummernqualität gibt es bei Aitu nicht.

## SMS-Versand

SMS werden nur per Versand gesendet. Wenn SMS verbunden ist (Bereich „Kanäle“), wählen Sie oben in der Zeile „Kanal“ die Schaltfläche **„SMS“**:

- **SMS-Plattform**, falls Sie mehrere haben, und den **Absendernamen** aus denen, die der Manager verbunden hat.
- **Empfänger**: ein Adressbuch. Die SMS geht an die Telefonnummer; Kontakte ohne Nummer werden übersprungen.
- **SMS-Text.** Unter dem Feld sehen Sie die Zahl der Zeichen und Teile. Eine lange SMS geht in Teilen: bis 160 lateinische Zeichen pro Teil, bis 70 kyrillische. Zu langen Text lässt die Plattform nicht senden. „+ Kundenname“ fügt `{имя}` ein.
- **Typ: Werbung oder Service.** Werbung geht nur an Personen mit Einwilligung und nur zu den Werbezeiten.
- **Wer die SMS bekommt (optional) → „Alle außer der Sperrliste“.** Mit Häkchen geht Werbung an alle mit Telefonnummer außer der Sperrliste. Für die Einwilligung zur Werbung sind Sie verantwortlich.
- **An mich senden.** Die SMS kommt auf Ihre Nummer wie bei den Empfängern; die Weiterleitung wird als eine SMS berechnet.

Die SMS selbst bezahlen Sie auf Ihrer SMS-Plattform, bei uns nur die Weiterleitung. Auf eine SMS kann man nicht antworten: Eingehende SMS gibt es nicht. Im Bericht sehen Sie, wie viele SMS die SMS-Plattform angenommen hat, wie viele zugestellt und nicht zugestellt wurden. „Nicht zugestellt“ heißt: Die SMS-Plattform hat die SMS nicht angenommen, einen solchen Status geschickt, oder der Status kam nicht rechtzeitig; kommt später „zugestellt“, ändert sich der Status.

## Kaskade „falls nicht zugestellt“

Wird eine Kampagnennachricht nicht zugestellt, sendet die Plattform sie selbst an den nächsten Kanal: zum Beispiel WhatsApp → Aitu → SMS. Die Kaskade funktioniert in Kampagnen mit einer WhatsApp- oder Aitu-Vorlage und für API-Nachrichten. In „Schreiben“ und in Chats gibt es keine Kaskade.

**Ketten.** „Kampagnen“ → Registerkarte **„Kaskade“**. Es kann mehrere Ketten geben:

- **Reihenfolge der Kanäle.** Der erste Schritt ist WhatsApp oder Aitu (Vorlage der Kampagne), danach Aitu und SMS, nur verbundene. Für SMS wählen Sie einen Absendernamen.
- **Wann weiterschalten:** der Kanal hat sofort abgelehnt (kein WhatsApp oder Aitu auf der Nummer, die Person hat blockiert), kein „zugestellt“ innerhalb von N Minuten, kein „gelesen“ innerhalb von N Minuten. Vor dem Weiterschalten prüft die Plattform den Status erneut: Ist „zugestellt“ eingegangen, senden wir nicht weiter.
- **Wo sie gilt:** Kampagnen, API-Nachrichten oder beides.
- **Wer die SMS erhält (optional) → „Alle außer der Sperrliste“.** Ohne Häkchen geht eine Werbe-SMS nur an Personen mit Einwilligung.

**In einer Kampagne.** Das Formular „Kampagne erstellen“ hat den Block **„4. Falls nicht zugestellt“**: Häkchen setzen, Kette wählen und festlegen, was bei den nächsten Schritten gesendet wird: Aitu-Vorlage und Variablenwerte, SMS-Text (`{имя}` ist der Name des Empfängers).

Die Sperrliste wird bei jedem Schritt geprüft. Jeder Kanal wird zu seinem eigenen Preis abgerechnet: WhatsApp — bei Zustellung, SMS — Weiterleitung. Die Reserve wird nach dem teuersten Weg berechnet, als ob alle Empfänger den letzten Schritt erreichten; der Überschuss kommt nach dem Ende der Kaskade zurück. Im Kampagnenbericht zeigt der Block **„Kaskade“**, wie viele bei jedem Schritt zugestellt wurden. In „Details“ tragen Kaskadennachrichten die Beschriftung „Kaskade К-… · Schritt N“, die Suche nach „К-…“ zeigt alle Schritte.
