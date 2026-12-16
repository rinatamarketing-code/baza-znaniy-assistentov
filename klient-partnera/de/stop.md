# Sperrliste

Auf der Sperrliste stehen Personen, die von Ihnen keine **Werbung** erhalten möchten. Servicenachrichten (Bestellstatus, Codes) gehen weiterhin an sie. Die Sperrliste öffnet sich im Menü «Kontakte» → «Sperrliste». Sie gilt für alle Kunden, auch wenn das Modul «Kampagnen» nicht gebucht ist: sie ist Bedingung für Kampagnen und Gesetz.

## Wie man auf die Sperrliste kommt

- **Selbst, automatisch:**
  - eine Nachricht aus einem Wort geschickt: «стоп», «отписаться», «stop», «unsubscribe», «тоқтату», «жазылымнан шығу», «abmelden» oder Ihre eigenen Wörter (siehe unten);
  - die Taste «Abmelden» in einer Vorlage gedrückt oder auf die Einwilligungsfrage «Nein» geantwortet;
  - Ihren Telegram-Bot blockiert.
- **Von Hand:** ein Mitarbeiter hat in der Sperrliste «+ Nummer» oder in der Kontaktkarte im Chat «Zur Sperrliste hinzufügen» gedrückt.
- **Aus Datei:** «Sperrliste hochladen»: Ihre eigene Liste, z. B. «Nicht stören» oder «Absagen aus dem CRM». Geben Sie einen Namen an, wo sie gilt, und eine CSV-Datei mit Nummern.

## Stoppwörter

Die Schaltfläche **„Stoppwörter“** in der Sperrliste. Graue Wörter sind Standard und gelten immer. Sie können eigene hinzufügen (z. B. „genug“ oder „nicht schreiben“) und wieder löschen. Eine Person kommt nur auf die Sperrliste, wenn sie ein solches Wort ohne weiteren Text sendet; Groß-/Kleinschreibung und die Zeichen „.“ „!“ spielen keine Rolle.

Das Häkchen **„Mit einer Bestätigung antworten“** schickt der Person eine kurze Antwort, z. B. „Sie wurden von den Nachrichten von {company} abgemeldet.“ ({company} ist Ihr Firmenname). Die Antwort wird im 24-h-Fenster gesendet und kostet so viel wie eine Antwort im Fenster laut Ihrem Tarif. Ist die Person bereits auf der Sperrliste, antworten wir nicht erneut. Wer die Wörter geändert hat, steht im Aktivitätsprotokoll.

## Wo die Sperre gilt

Die Sperrliste ist gemeinsam: Die Nummer wird vor jedem Versand in allen Kanälen geprüft, in denen der Eintrag gilt, auch bei SMS. Jeder Eintrag zeigt **«Gilt für»**: «alle Kanäle», «nur WhatsApp», «nur Telegram» oder «nur SMS». Eine Abmeldung gilt für alle Kanäle oder nur für den Kanal, aus dem sie kam (siehe «Abmelderegel»), eine Bot-Blockierung nur in Telegram. Wo eine Nummer gilt, wählen Sie bei «+ Nummer» und beim Hochladen einer Sperrliste.

Die Tabelle zeigt Name, Nummer oder Nutzername, wofür die Sperre gilt, den Grund, wann und von wem sie eingetragen wurde. Über der Tabelle:

- **«Herkunft»**: «Selbst abgemeldet», «Manuell hinzugefügt» und jede hochgeladene Liste mit Datum und Anzahl der Nummern. Klicken Sie, um nur diese Einträge zu zeigen, erneut, um den Filter aufzuheben;
- eine Suche und der Umschalter «Alle Kanäle / WhatsApp / Telegram / SMS»;
- **«Exportieren»**: eine CSV-Datei mit allen Einträgen, die gerade angezeigt werden.

## Für wen (mit dem Modul „Abteilungen“)

Ist das Modul „Abteilungen“ aktiv, hat die Sperrliste die Spalte **„Für wen“**:

- **gesamtes Unternehmen** — keine Abteilung sendet dieser Person Werbung;
- **Name einer Abteilung** — nur diese Abteilung stoppt Werbung, andere Abteilungen dürfen weiter senden.

Meldet sich jemand ab, erhält der Eintrag die Abteilung der Nummer, an die er geschrieben hat, wenn bei dieser Abteilung „Nur diese Abteilung“ gewählt ist (Bereich „Abteilungen“). Sonst gilt die Abmeldung für das ganze Unternehmen. Bei „+ Nummer“ wählen Sie, für wen der Eintrag gilt. Der Schalter „Für wen:“ über der Tabelle zeigt alle Einträge, nur unternehmensweite oder die Einträge einer Abteilung zusammen mit den unternehmensweiten.

Wird eine Abteilung archiviert, gelten ihre Einträge für das ganze Unternehmen.

## Was es stoppt

Jeder Eintrag hat die Spalte **«Was es stoppt»**:

- **Werbung** ist der Standard. Werbekampagnen und Vorlagen gehen nicht an die Person, Servicenachrichten (Bestellung, Lieferung, Codes) und Antworten im Chat gehen raus;
- **alle Nachrichten**: an die Person geht nichts, keine Werbung, keine Servicenachrichten, keine Antworten im Chat. Nur aus wichtigem Grund setzen, zum Beispiel bei einer Beschwerde oder Forderung eines Anwalts. Wählbar nur manuell bei «+ Nummer», ein Kommentar mit dem Grund ist Pflicht. Steht die Nummer schon für Werbung auf der Sperrliste, wird dieser Eintrag strenger, ein zweiter entsteht nicht.

Die Kachel **«Alle Nachrichten · N»** über der Tabelle zeigt nur solche Einträge.

## Abmelderegel

Die Karte **«Abmelderegel»** unter der Tabelle legt fest, wo eine Abmeldung gilt, wenn eine Person ein Stoppwort schreibt, die Abmeldetaste drückt oder «Nein» antwortet:

- **in allen Kanälen** ist der Standard und wie bisher;
- **nur im Kanal, aus dem die Abmeldung kam**: zum Beispiel hat sich die Person in Telegram abgemeldet, und Werbung in WhatsApp geht weiter an sie.

Die Regel gilt für neue Abmeldungen. Wer schon auf der Sperrliste steht, bleibt unverändert. Eine Abmeldung stoppt immer nur Werbung. Mitarbeiter mit Rechten für die Sperrliste können die Regel ändern, jede Änderung steht im Protokoll.

## Kampagnen

Werbekampagnen überspringen automatisch alle auf der Sperrliste. Das sehen Sie in der Prognose vor dem Start: «Sperrliste schließt aus: N».

## Von der Sperrliste entfernen

Entfernen kann nur der **Inhaber**, mit der Taste «Von der Sperrliste entfernen» und nur mit Begründung, z. B. «Kunde hat sich auf der Website wieder angemeldet». Die Begründung wird ins Protokoll geschrieben. Tun Sie das nur, wenn die Person selbst wieder Kampagnen erhalten möchte.
