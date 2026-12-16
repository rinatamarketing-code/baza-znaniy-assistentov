# Kontakte

Alle Ihre Kontakte stehen auf einer Seite, «Kontakte», in einer Tabelle über die volle Breite. Das ist das Modul **«Adressbuch»**: Die Basisausstattung ist im Tarif enthalten. Oben gibt es vier Kacheln: **Alle Kontakte**, **Kampagnen zugestimmt**, **Ohne Einwilligung** und **Sperrliste**. Klicken Sie auf eine Kachel, um diese Liste zu sehen.

Unter den Kacheln steht die Zeile **«Bücher:»**: **Alle Kontakte**, Ihre Bücher und die Abonnentenbücher (**WhatsApp-Abonnenten**, **Abonnenten @Bot**), jeweils mit der Zahl der Kontakte. Klicken Sie auf ein Buch, um nur dieses zu sehen. Rechts ist die Schaltfläche **«+ Buch»**. Abonnenten füllen sich selbst: Einwilligung in WhatsApp oder «Start» im Bot. Die Sperrliste ist ein eigener Menüpunkt, siehe [Sperrliste](stop.md).

Für jede Person zeigt die Tabelle: Name, Kanal (Symbol WhatsApp, Telegram oder Aitu), Nummer oder Nutzername, Status (**eingewilligt**, **keine Einwilligung**, **abgemeldet**) und darunter die Herkunft, Tags, Bücher und den **letzten Kontakt** — das Datum der letzten Nachricht im Chat. Über der Tabelle gibt es eine Suche (nach Name, Nummer, Nutzername und Tag) und die Filter **Kanal**, **Einwilligung** und **Tag**.

## Kontaktkarte

Klicken Sie auf einen Namen in der Tabelle, um die Kontaktkarte zu öffnen. Sie zeigt:

- **Daten:** Nummer, Telegram, Land, Tags, Bücher, seit wann der Kontakt in der Datenbank ist;
- **Einwilligungen und Abmeldungen nach Kanal:** ob eine WhatsApp-Einwilligung vorliegt und wer sie gegeben hat, Bot-Abonnement, Einträge der Sperrliste (wo sie gilt, was sie stoppt, Grund, wann). Der Inhaber des Kontos kann einen Kontakt mit **«Wiederherstellen»** und einem Grund von der Sperrliste nehmen;
- **Notiz.**

Schaltflächen oben: **«Dialog öffnen»** (wenn die Person schon geschrieben hat), **«Ändern»** (Name, Tags, Notiz) und **«Auf die Sperrliste»** (mit Grund). Alle Änderungen kommen ins Protokoll.

## Tags und Aktionen mit ausgewählten Kontakten

Tags sind kurze Markierungen wie «vip» oder «Schuldner». Ein Kontakt kann bis zu 20 Tags haben. Filtern Sie die Tabelle nach Tag oder finden Sie einen Tag über die Suche.

Haken Sie Kontakte an: Es erscheint die Leiste **«Ausgewählt N»** mit Aktionen:

- **«In Buch…»** — zu einem Ihrer Bücher hinzufügen; **«Aus dem Buch entfernen»** — wenn ein Buch geöffnet ist;
- **«+ Tag»** — Tag hinzufügen; **«Tag entfernen»** — wenn der Tag-Filter aktiv ist;
- **«Einwilligung markieren»** und **«Einwilligung erfragen»** — wie bisher;
- **«Auf die Sperrliste»** — mit Grund; sie erhalten in keinem Kanal mehr Werbung;
- **«Auswahl aufheben».**

Jede Aktion mit ausgewählten Kontakten ist ein Eintrag im Protokoll: was getan wurde, wie viele Kontakte und mit welchem Buch oder Tag.

## Erweiterte Ausstattung

Wird separat nach Tarif hinzugebucht. Ohne sie funktioniert alles wie oben beschrieben.

- **Bedingungen und Segmente.** Unter den Filtern steht die Zeile **«Bedingungen:»** mit der Schaltfläche **«+ Bedingung»**: Tag, Werbung (erlaubt, keine Einwilligung, auf der Sperrliste), Kanal, Land, Buch, letzte Nachricht (innerhalb oder lange her, in Tagen), Datum der Aufnahme und jedes Feld (gleich, enthält, größer, kleiner, leer). Die Bedingungen gelten zusammen. Drücken Sie **«Als Segment speichern»**: Das Segment erscheint in der Zeile «Bücher» mit der Markierung «Segment». Es aktualisiert sich selbst: Ein neuer passender Kontakt kommt ohne Handarbeit hinein. Es wird beim Speichern und vor jeder Kampagne neu zusammengestellt und kann als Empfänger gewählt werden. Kontakte lassen sich nicht von Hand hinzufügen oder entfernen. Alle Segmente stehen im Menüpunkt **«Segmente»**: Dort können Sie Bedingungen ändern, die Mitglieder aktualisieren oder ein Segment löschen.
- **Ansichten.** Die Zeile **«Ansichten:»** über den Büchern. Wählen Sie Filter und Bedingungen und drücken Sie **«Speichern als…»**: Die Auswahl wird unter eigenem Namen für alle Mitarbeiter gespeichert.
- **Felder und Tags.** Der Menüpunkt **«Felder und Tags»**. Ein Feld mit Typ (Text, Zahl, Datum, Liste) prüft den Wert. Ein Feld aus einer Datei mit gleichem Namen wird automatisch übernommen. Ein Feld kann umbenannt (Werte bleiben) oder archiviert werden. Tags des Unternehmens lassen sich für alle Kontakte auf einmal umbenennen oder löschen. Die Schaltfläche **«Spalten»** zeigt Felder in der Tabelle, **«Feld…»** in der Auswahlleiste schreibt einen Wert für alle Ausgewählten.
- **Duplikate.** Die Schaltfläche **«Duplikate»** oben. Hier sind Kontakte mit gleichem Namen, die keine zwei verschiedenen Nummern oder zwei Konten in einem Kanal haben: zum Beispiel hat eine Person in WhatsApp und in Telegram geschrieben. **«Zusammenführen»** — wählen Sie den Hauptkontakt. Chats, Bücher, Tags, Felder, Einwilligung und Sperrliste gehen auf ihn über, der zweite wird gelöscht.
- **Die Kontaktkarte** erhält den Block **«Felder»** (mit «Felder bearbeiten») und den **«Kontaktverlauf»**: wann, Kanal, eingehend, ausgehend oder Kampagne, Abteilung der Nummer, Status. Der Chattext steht nur unter «Chats».
- **Hochladen aus Excel.** Unter «Aus Datei hochladen» können Sie eine .xlsx-Datei wählen. Das erste Blatt wird übernommen, danach läuft alles wie bei CSV.

Alle Aktionen werden protokolliert: Segmente, Ansichten, Felder, Tags, Zusammenführen und Aktualisierung von Segmenten durch die Plattform.

## Buch anlegen und Kontakte hochladen

1. Klicken Sie auf **«+ Buch»** und geben Sie einen Namen ein.
2. Klicken Sie auf **«Aus Datei laden»**, wählen Sie das Buch und die Datei. Ein Export aus Excel oder Google Tabellen funktioniert.
3. Die Plattform erkennt das Trennzeichen und ordnet die Spalten zu (Nummer, Name, Zusatzfelder). Prüfen Sie die Zuordnung.
4. Sehen Sie sich die Vorschau an: wie viele Kontakte hinzugefügt und aktualisiert werden, wie viele Fehler, Duplikate und Nummern aus der Sperrliste es gibt. Wenn Nummern aus der Datei bereits unter einem anderen Namen in den Kontakten sind, zeigt die Plattform, wie viele es sind, und fragt: **bisherige Namen behalten** oder **durch die Namen aus der Datei ersetzen**. Wenn Sie einen einzelnen Kontakt hinzufügen und die Nummer schon existiert, fragt die Plattform: „Diese Nummer gibt es bereits als „Aigul“. Namen ersetzen?“
5. Bestätigen Sie, dass **Sie die Einwilligung** dieser Personen haben. Ohne diesen Haken läuft der Import nicht.
6. Klicken Sie auf «Hochladen».

**Wenn die Nummer verborgen ist.** Ein WhatsApp-Nutzer kann seine Nummer verbergen. Dann geben Sie in der Datei statt der Nummer seinen Nutzernamen an (Spalte „Nutzername“, z. B. `@aidana`) oder eine BSUID aus Ihrer Datenbank. Über den Nutzernamen findet die Plattform die Person selbst, wenn sie Ihnen schon geschrieben hat. Von Ihnen hochgeladene BSUIDs sind im Buch und im Export sichtbar. Andere BSUIDs werden nicht angezeigt.

Nummern werden ins internationale Format gebracht: z. B. wird `8 701 …` für Kasachstan und Russland zu `+7 701 …`.

## Weitere Aktionen

- **«+ Kontakt»** — ein Kontakt von Hand, in das gewählte Buch.
- **«Exportieren»** — exportiert die Liste, die gerade auf dem Bildschirm ist: das ganze Buch, alle Kontakte oder nur die mit oder ohne Einwilligung oder eines Kanals. Wählen Sie die Felder (Nummer, Name, Kanal als Wort — WhatsApp oder Telegram, Einwilligung, Sperrliste, Buchfelder wie Stadt oder Betrag), ihre Reihenfolge und Namen, und speichern Sie die Auswahl als Vorlage. Die Datei öffnet sich in Excel korrekt. Mehr unter [Einzelnachweis](det.md#vygruzka-csv).
- **«Kampagne erstellen»** — zu einer neuen Kampagne.
- **«Umbenennen»**, das Kreuz in einer Zeile — aus dem Buch entfernen.
- **«Buch löschen»** — nur der Inhaber, bestätigt mit dem Firmennamen und einem Code.

## WhatsApp-Abonnenten und die Sperrliste

Jedes Konto hat diese Bücher, sie füllen sich selbst. Umbenennen oder löschen kann man sie nicht.

- **WhatsApp-Abonnenten** — alle mit Einwilligung in Kampagnen. Eine Person kommt hierher, wenn sie auf die Einwilligungsfrage «Ja» gedrückt hat oder Sie die Einwilligung von Hand oder beim Import markiert haben.
- **Sperrliste** — alle, die sich abgemeldet haben: «STOP» geschrieben, «Nein» geantwortet, «Abmelden» gedrückt, den Bot blockiert. Wer sich abmeldet, verlässt die Abonnenten automatisch.

Unter dem Status «eingewilligt» zeigt die Tabelle, **wer eingewilligt hat**: «selbst bestätigt» (Taste «Ja») oder «vom Unternehmen markiert» mit dem Namen des Mitarbeiters. Dasselbe sehen Sie in der Kontaktkarte, im Export und in der API.

Zu «WhatsApp-Abonnenten» können Sie Personen von Hand hinzufügen, mit Angabe der Herkunft der Einwilligung. Das Kreuz in diesem Buch nimmt die Einwilligung zurück.

## Telegram-Abonnenten

Jeder Telegram-Bot hat sein eigenes Buch **«Abonnenten @Bot»**, das der Bot selbst führt: Hierher kommen alle, die «Start» gedrückt oder dem Bot geschrieben haben. Wählen Sie sie für eine Telegram-Kampagne: Sie geht nur an die, die dem Bot geschrieben haben. Wer den Bot blockiert oder sich abmeldet, kommt mit dem Vermerk «hat den Bot blockiert» auf die Sperrliste. Entsperrt die Person den Bot und schreibt erneut, kehrt sie zu den Abonnenten zurück.

Von Hand hinzufügen oder entfernen kann man in diesem Buch nicht. Exportieren schon.

## Kontakte ohne Einwilligung

Die Kachel **«Ohne Einwilligung»** zeigt, wie viele Kontakte keine Werbekampagnen erhalten. Das sind Personen, die Ihnen selbst in WhatsApp geschrieben haben, und Kontakte aus Dateien ohne Einwilligungshaken. Klicken Sie auf die Kachel: Es öffnet sich die Liste mit Nummern und der Herkunft jedes Kontakts.

Haben diese Personen eingewilligt, haken Sie sie an oder klicken Sie «Alle auswählen», dann «Einwilligung vermerken». Geben Sie an, woher die Einwilligung stammt, und bestätigen Sie. Für einen einzelnen Kontakt geht das auch im Chat, in der Karte rechts. Kontakte aus der Sperrliste sind nicht in dieser Liste: Sie haben sich selbst abgemeldet.

## Wie Sie nach der Einwilligung fragen

**Automatische Antwort mit Frage.** Klicken Sie in der Liste „Ohne Einwilligung“ auf „Einrichten“ und schalten Sie die automatische Antwort ein. Wenn eine Person ohne Einwilligung Ihnen selbst schreibt, erhält sie sofort eine Frage mit den Schaltflächen „Ja, gerne“ und „Nein, danke“. Sie wird zum Tarifpreis wie eine normale Antwort berechnet. Text und Beschriftungen können Sie ändern. Ein „Nein“ stört die Unterhaltung nicht: Die Person erhält wie gewohnt eine Antwort auf ihre Frage. Eine einzelne Person können Sie auch im Chat fragen: „Einwilligung per Schaltflächen erfragen“ in der Karte rechts, solange das 24-Stunden-Fenster offen ist.

**Per Vorlage.** Personen, die Ihnen länger nicht geschrieben haben, erhalten die Frage als Vorlage. Wählen Sie Kontakte aus und klicken Sie auf „Einwilligung erfragen“. Nötig ist eine von Meta freigegebene Werbevorlage mit zwei Schaltflächen: die erste ist Zustimmung, die zweite Ablehnung. Ein fertiger Text ist vorhanden und kann geändert werden. Das ist eine kostenpflichtige Werbenachricht. Pro Tag können Sie eine begrenzte Zahl von Personen fragen, dieselbe Person höchstens einmal in 30 Tagen.

Fragen Sie per Vorlage nur Personen, die Sie kennen: Kunden und Käufer. Wenn Fremde auf „Blockieren“ oder „Melden“ tippen, senkt Meta die Qualität der Nummer.

**Was Sie nach der Antwort sehen.** „Ja“ — die Einwilligung wird automatisch mit der Quelle „Antwort auf Einwilligungsanfrage“ und dem Datum vermerkt. „Nein“ oder „STOP“ — der Kontakt kommt auf die Werbe-Sperrliste. Die getippte Schaltfläche sehen Sie im Chat, die Antwort in der Kontaktkarte, in der Liste und im Export des Buchs.

## Warum die Einwilligung wichtig ist

Wer keinen Nachrichten zugestimmt hat, beschwert sich, und Meta senkt die Qualität der Nummer, kürzt ihr Limit oder sperrt sie. Laden Sie nur Personen hoch, die eingewilligt haben: auf der Website, im Geschäft, im Vertrag.
