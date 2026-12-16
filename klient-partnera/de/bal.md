# Guthaben & Tarif

Hier sehen Sie, wie viel Geld Sie haben, wofür es ausgegeben wird, und laden das Guthaben auf.

## Was Sie sehen

Die Seite hat vier Reiter.

- **Guthaben und Buchungen.** Vier Zahlen: Guthaben, Reserve für Kampagnen (wird erstattet, wenn eine Nachricht nicht zugestellt wird), Ausgaben im Monat und die nächste Grundgebühr mit Datum. Darunter: **Ausgaben im Monat nach Kanal** (bei Telegram „im Tarif enthalten“, wenn Nachrichten nicht berechnet werden), Grundgebühr, KI und Summe; **„Wie aufladen“** (Rechnung, Karte) und **Buchungen** mit dem Filter „alle / Aufladungen / Abbuchungen“, Kanalsymbol und der Schaltfläche **„Exportieren“** (CSV für Excel: alle Buchungen; „Betrag“ auf Cent gerundet wie auf dem Bildschirm, „Betrag ohne Rundung“ exakt wie im Kontoverlauf). Datenspeicherung, die Gebühr für den Telegram-Bot und Telegram-Nachrichten werden getrennt aufgeführt. „Ausgaben im Monat“ auf der Startseite und hier sind dieselbe Zahl: Erstattungen und die Kursanpassung sind enthalten, manuelle Korrekturen nicht. Ist das Guthaben aufgebraucht, erscheint oben ein roter Balken mit dem Betrag für die Grundgebühr und der Schaltfläche „Aufladen“. Auf dem Telefon ist jede Buchung eine eigene Zeile: Name und Betrag oben, Kanal und Datum darunter, rechts die Schaltfläche **„?“** („Wie berechnet“).
  Rückbuchungen der Kampagnenreserve stehen als eine Zeile pro Stunde, zum Beispiel „…, 09:00–10:00, Nachrichten: 8“. Die Zeit der Zeile ist die erste Rückbuchung in dieser Stunde. Solange die Stunde läuft, trägt die Zeile den Hinweis „Stunde läuft noch“ und kann wachsen; nach Ende der Stunde ändert sie sich nicht mehr, neue Rückbuchungen erscheinen als neue Zeilen. Die Schaltfläche **„▸“** klappt die Zeile auf: Nummer des Empfängers, Nachrichten-ID, Reserve und warum sie zurückging. Der Export enthält dieselben Zeilen wie der Bildschirm.
  Die Abogebühr und andere monatliche Leistungen sind mit Monat und Datum beschriftet, zum Beispiel „Abogebühr für Dezember 2026 (01.12 – 31.12)“. Der erste Monat nach dem Anschluss läuft vom Anschlusstag bis zum Monatsende, zum Beispiel „für November 2026 (20.11 – 30.11)“.
- **Tarif.** Tarifname und ab wann er gilt, Grundgebühr, Zahlungsart. Die Tabelle **„Was enthalten ist und was es kostet“**: wie viele Nummern, Bots, SMS-Anbindungen und Operatoren enthalten sind und wie viele bei Ihnen verbunden sind; Preise über den Tarif hinaus („+ Nummer“, „+ Bot“, „+ SMS-Anbindung“, „+ Operator“); WhatsApp-Preise pro zugestellter Nachricht für Ihr Land und der Link **„Preise nach Ländern“**; Nachrichtenpreise der anderen Kanäle Ihres Tarifs (bei Aitu Service und Werbung getrennt: der Typ hängt von der Vorlage ab); über das Enthaltene hinaus kann „im Tarif enthalten“ oder „nicht mehr möglich“ stehen — dann ist mehr nur über Ihren Manager möglich. Es werden nur die Kanäle Ihres Tarifs angezeigt; Zusatzmodule mit „Aktivieren“ oder „Anfragen“. Darunter: **gebuchte Leistungen**. Wenn Sie eigene Preise laut Vertrag haben, steht neben dem Tarifnamen „individuelle Konditionen“. „Im Tarif enthalten“ steht nur dort, wo der Tarif es so vorsieht. Bei einem Kanal „nach Vertrag“, den Sie noch nicht verbunden haben, steht statt der Preise „nach Vertrag, Ihr Manager klärt das“. „Preis wird geklärt, wir kümmern uns“ bedeutet, dass der Preis noch festgelegt wird: solche Nachrichten werden vorerst nicht gesendet, Ihr Manager weiß Bescheid.
- **Datenspeicherung.** Belegter Platz und was ihn belegt (Fotos und Videos, Dokumente, Sprachnachrichten, Nachrichtentext), wie viele Monate im Tarif gespeichert werden, ob die erweiterte Speicherung aktiv ist, und das Chat-Archiv nach Monaten. In der Karte „Option wählen“ legen Sie fest, wie Sie für die Speicherung zahlen: nach Volumen (pro angefangenes GB) oder in Paketen. Solange keine Option gewählt ist, berechnen wir die günstigere. Ist die Speicherung schon aktiv, gilt die neue Option ab der nächsten Abbuchung am 1. Das Archiv ist ein ZIP mit messages.csv, einer exakten Kopie der Korrespondenz. Öffnen Sie die Datei nicht per Doppelklick in Excel: Eine Kundennachricht wie „=HYPERLINK(…)“ wird als Formel ausgeführt. Öffnen Sie sie über Excel → „Daten“ → „Aus Text/CSV“ und wählen Sie für die Spalten den Typ „Text“.
- **Rechnungen.** Rechnungen und Akte in einer Liste mit dem Filter „alle / Rechnungen / Akte“. Ein Akt wird unter „Dokumente“ gespeichert und unterschrieben; hier öffnet seine Zeile dieselbe Datei.

## Guthaben aufladen

1. Klicken Sie auf **„Aufladen“**. Im Fenster steht bereits ein vorgeschlagener Betrag, daneben weitere Varianten: die Grundgebühr, die Grundgebühr plus Ausgaben wie in diesem Monat und ein Betrag mit Reserve. Sie können auch einen eigenen eingeben.
2. Wählen Sie die Zahlungsart: **Rechnung** oder **Karte** (solange Kartenzahlung nicht verbunden ist, steht dort „demnächst“).
3. Die Plattform erstellt eine Rechnung mit den Bankdaten von {PARTNER_NAME}. Die Mehrwertsteuer ist im Betrag enthalten. Die Rechnung öffnet sich in einem neuen Tab; Sie können sie drucken oder als PDF speichern.
4. Bezahlen Sie die Rechnung per Überweisung vom Firmenkonto.
5. Das Geld wird gutgeschrieben, sobald es auf unserem Konto eingeht. Sie erhalten eine Benachrichtigung.

Unternehmen außerhalb Kasachstans erhalten eine Rechnung (Invoice) auf Englisch und Russisch, mit Bankdaten für eine Auslandsüberweisung (IBAN, SWIFT, Korrespondenzbank) und dem Hinweis, dass der Leistungszeitraum durch monatliche Leistungsnachweise bestätigt wird (eine Monatsrechnung nennt diesen Monat). Braucht Ihr Vertrag eine Vertragsregistriernummer (UNK), senden Sie sie Ihrem Manager – sie erscheint dann auf der Rechnung.

Wird eine Rechnung storniert (z. B. wegen eines Fehlers), trägt das Dokument den Vermerk „Storniert“ — bezahlen Sie sie nicht, Ihr Betreuer stellt eine neue aus.

Ist Kartenzahlung verbunden, wählen Sie im Fenster „Per Karte“: Die Bankgebühr wird zum Betrag addiert, das Geld sofort gutgeschrieben.

## Tarif ändern

Wenn für Ihren Tarif der Baukasten aktiv ist, gibt es im Reiter „Tarif“ die Schaltfläche **„Tarif ändern“**.

1. Klicken Sie **„Tarif ändern“**. Das Fenster „Stellen Sie Ihren Tarif zusammen“ öffnet sich.
2. Die Plattform ist immer enthalten. Wählen Sie mit **−** und **+**, wie viele WhatsApp-Nummern, Bots und Operatoren Sie brauchen. Weniger als jetzt verbunden ist nicht möglich.
3. Schalten Sie Zusatzmodule mit den Schaltern ein oder aus. Module mit dem Vermerk „nach Vertrag“ schaltet Ihr Manager frei: Sie haben die Schaltfläche **„Anfragen“**. Fragen Sie ein solches Modul an, geht der Antrag immer zur Bestätigung an den Manager, auch wenn der Tarif sonst automatisch zugewiesen wird. Der Manager schaltet das Modul nach der Bestätigung frei.
4. Unten sehen Sie, was Sie jetzt zahlen, was der neue Tarif pro Monat kostet und ab wann er gilt.
5. Klicken Sie **„Antrag senden“**. Der Manager bestätigt den Antrag, die Antwort kommt unter „Support“. Wird der Tarif automatisch zugewiesen, heißt die Schaltfläche „Ab … zuweisen“.

Änderungen bis zum 15. gelten ab dem 1. des nächsten Monats, spätere einen Monat danach. Bis der neue Tarif gilt, können Sie den Antrag abbrechen: im Reiter „Tarif“ **„Anfrage stornieren“**. Ab dem 1. entspricht die Grundgebühr dem neuen Tarif; Nummern und Operatoren bis zur gewählten Anzahl sind darin enthalten.

## Vorauszahlung und Nachzahlung

- **Vorauszahlung:** Sie laden zuerst auf und geben dann aus. Ist das Geld aufgebraucht, stoppt der Versand.
- **Nachzahlung:** Sie arbeiten innerhalb eines Kreditlimits und erhalten zu Beginn des nächsten Zeitraums eine Rechnung über den tatsächlichen Verbrauch. Wird diese Rechnung nicht fristgerecht bezahlt, stoppt der Versand bis zur Bezahlung. Eine Vorausrechnung für die Abonnementgebühr und eine Aufladerechnung stoppen den Versand nie. Eine unbezahlte Rechnung sehen Sie auf der Startseite: ein gelber Hinweis mit dem Zahlungsdatum oder ein roter, wenn der Versand bereits gestoppt ist. Darauf die Schaltflächen „Rechnung herunterladen“ und „Alle Rechnungen“. Nach der Zahlung läuft der Versand von selbst wieder. Bei Nachzahlung gibt es keine Reserven: keine Zeilen „Reserve…“ in den Vorgängen und keine Kachel „Reserviert“. „Guthaben“ und „Verbraucht“ zeigen, was bereits abgebucht ist. Während eine Rundsendung versendet wird, belegen ihre Kosten einen Teil des Kreditlimits: unter dem Balken „Verbraucht“ steht „weitere … — Rundsendungen, die gerade versendet werden“. Für nicht zugestellte Nachrichten wird dieser Teil des Limits wieder frei.

Zahlungsart und Limit legt Ihr {PARTNER_NAME}-Betreuer laut Vertrag fest.

<a id="esli-balans-v-minuse"></a>

## Wenn das Guthaben im Minus ist

Reicht das Geld nicht für die Grundgebühr oder eine Lizenz (oder ist bei Nachzahlung das Kreditlimit überschritten), wird der Dienst trotzdem aktiviert und das Guthaben geht ins Minus. Sie und Ihr Betreuer erhalten eine Benachrichtigung mit Zahlungsfrist; auf der Seite „Guthaben & Tarif“ erscheint der Hinweis „Bitte zahlen Sie bis …“. Bis dahin funktioniert alles wie gewohnt, aber Nachrichten und Kampagnen über das Guthaben hinaus sind auf etwa eine monatliche Grundgebühr begrenzt: wie viel noch geht, zeigt der Hinweis. Danach bitte aufladen. Einen Tag vor Fristende kommt eine Erinnerung.

Ohne Zahlung bis zur Frist wird der Versand kostenpflichtiger Nachrichten und Kampagnen gestoppt. Eingehende Nachrichten und Chats funktionieren weiter. Nach der Zahlung wird der Versand automatisch freigegeben.

## Wie abgerechnet wird

- **Nachrichten** — zu Ihren Tarifpreisen, erst nach Zustellung. Der Preis hängt von der Vorlagenkategorie und dem Land des Empfängers ab. Antworten im 24-Stunden-Fenster werden ebenfalls zu Ihrem Tarifpreis berechnet (Kategorie „Antworten im Fenster“). Nachrichten, die Meta nicht berechnet (z. B. innerhalb von 72 Stunden nach einer Anzeige), sind im Tarif enthalten. Eine Abbuchung zählt zum Zustellzeitpunkt aus dem Status: Eine am 31. um 23:50 zugestellte Nachricht gehört zu diesem Monat, auch wenn der Status erst am 1. eintrifft.
- **Grundgebühr, Operator-Lizenzen, KI-Pakete** — nach Kalendermonaten, voll am 1. des Monats. Aktivieren Sie einen Dienst mitten im Monat, zahlen Sie den vollen Monat. Tageweise umrechnen kann nur ein {PARTNER_NAME}-Mitarbeiter und nur die WhatsApp-Grundgebühr.
- **KI über das Paket hinaus** — pro Unterhaltung oder Antwort.
- **Transkription von Sprachnachrichten** — pro Minute (sekundengenau, aufgerundet), getrennt von den Nachrichten.

Beträge in Tenge sind an den Euro-Kurs gebunden: WhatsApp-Preise sind in Euro, daher ändern sich unsere Beträge mit dem Kurs. Die Tarifpreise werden in Euro geführt. Individuelle Preise aus Ihrem Vertrag sind ebenfalls in Euro festgelegt und werden zum selben Kurs umgerechnet. Unter dem Tarif auf der Seite „Guthaben & Tarif“ steht, zu welchem Kurs die Beträge in Tenge berechnet werden.

## Aktive Dienste

Der Block **„Aktive Dienste“** zeigt für jeden Dienst (Grundgebühr, Lizenzen, KI-Pakete), bis wann er bezahlt ist (**„Bezahlt bis“**) und bis wann Sie die Kündigung beantragen können (**„Kündigen bis“**).

Um einen Dienst zu kündigen, klicken Sie auf **„Kündigen“** → **„Antrag stellen“**. Ein Antrag bis einschließlich 15. beendet den Dienst zum 1. des nächsten Monats. Ein Antrag nach dem 15. beendet ihn einen Monat später. Einen gestellten Antrag können Sie mit **„Antrag zurückziehen“** zurücknehmen.

## Verlängerung: Reserve 15 Tage vor dem 1.

15 Tage vor dem 1. des Monats wird der Betrag für den nächsten Monat der Grundgebühr und jeder Operator-Lizenz auf dem Guthaben **reserviert**. Dieses Geld kann nicht für Nachrichten oder Kampagnen ausgegeben werden. Am 1. wird es abgebucht. Den Stand zeigt die Spalte **„Reserve für Verlängerung“**: Reservedatum, „reserviert“, „Rechnung ausgestellt“ oder „Guthaben reicht nicht“.

- Reicht das Guthaben nicht für die Reserve, erhalten Sie täglich die Erinnerung „Guthaben reicht nicht für die Verlängerung“. Laden Sie das Guthaben auf.
- Ist bis zum 1. immer noch kein Geld da, werden Grundgebühr und Lizenzen trotzdem verlängert, und das Guthaben wird negativ — siehe [„Wenn das Guthaben im Minus ist“](bal.md#esli-balans-v-minuse).
- Bei **Nachzahlung** wird statt einer Reserve am selben Tag eine Rechnung für den nächsten Monat ausgestellt. Unter „Rechnungen“ heißt sie „Leistung im Voraus“.
- Wurde bis zum 15. ein Kündigungsantrag gestellt, wird nichts reserviert.

Mehr zu Zeiträumen und Kündigung: [FAQ](faq.md#periody-oplaty).

## Tarifwechsel

Ein neuer Tarif oder neue Preise gelten ab dem Datum, das Ihr Manager festlegt; bis dahin wird zu den alten Preisen abgerechnet. Wird der Tarif mitten im Monat teurer, wird ab diesem Datum ein Aufpreis für die restlichen Tage berechnet: (neuer Preis − alter Preis) × restliche Tage ÷ Tage im Monat. Ein Modul, das in der Grundgebühr enthalten war und kostenpflichtig wird, gilt ebenfalls als Preiserhöhung. Wird der Tarif günstiger, gelten die neuen Preise ab dem 1., zu denselben Fristen wie eine Kündigung, oder ab dem mit Ihrem Manager vereinbarten Datum. Wird der Tarif nach Vereinbarung mitten im Monat günstiger, wird die Differenz für die restlichen Tage dem Guthaben gutgeschrieben, berechnet wie ein Aufpreis. Bei Nachzahlung erscheinen Gutschriften und andere Beträge zu Ihren Gunsten in der Monatsrechnung als eigene Zeile „Gutschrift“ mit Minuszeichen. Sobald eine Preisänderung geplant ist, erhalten Sie eine E-Mail und einige Tage vor dem Datum (in der Regel 3 Tage) eine Erinnerung. Die neuen Preise sehen Sie im Rechner auf dieser Seite.
