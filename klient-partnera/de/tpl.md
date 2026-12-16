# Vorlagen

Eine Vorlage ist ein von Meta vorab freigegebener Text. Nur mit einer Vorlage können Sie einen Kunden zuerst anschreiben oder antworten, wenn seit seiner letzten Nachricht mehr als 24 Stunden vergangen sind.

## Kategorien und Preise

| Kategorie | Wofür |
|---|---|
| Marketing | Aktionen, Rabatte, Neuigkeiten, Erinnerungen an den Warenkorb |
| Service (Utility) | Bestellstatus, Termine, Rechnungen, Lieferung: was der Kunde erwartet |
| Authentifizierung | Anmelde- und Bestätigungscodes |

Der Preis hängt von der Kategorie und dem Land des Empfängers ab. In der Vorlagenliste steht der Preis für Kasachstan, den vollständigen Tarif finden Sie unter „Guthaben & Tarif“ → „Nachrichtenpreise“.

## Vorlage erstellen

1. Klicken Sie auf **„+ Neue Vorlage“**.
2. Wählen Sie Nummer, Sprache und Kategorie.
3. Name: lateinische Kleinbuchstaben, Ziffern und `_`, zum Beispiel `order_ready`.
4. Schreiben Sie den Text. Variablen werden der Reihe nach als `{{1}}`, `{{2}}` geschrieben. Für jede ist ein Beispiel nötig: Meta prüft es.
5. Fügen Sie bei Bedarf eine Kopfzeile, eine Fußzeile, bis zu zwei Antwort-Schaltflächen und eine Link-Schaltfläche hinzu.
6. Für Werbung haken Sie **„Schaltfläche ‚Abmelden‘ hinzufügen“** an: Ein Tippen darauf setzt die Person sofort auf die Sperrliste.
7. Rechts sehen Sie die Vorschau. Verstößt etwas gegen die Meta-Regeln, erscheint darunter ein Hinweis, was zu ändern ist.
8. Klicken Sie auf **„Zur Prüfung einreichen“**.

## Status

Entwurf → In Prüfung → **Aktiv**. Meta kann eine aktive Vorlage wegen Beschwerden **pausieren** oder **deaktivieren**. Lehnt Meta ab, erhält die Vorlage den Status **„Abgelehnt“**. Den Status ändert Meta, die Plattform erhält ihn automatisch und benachrichtigt Sie.

Die Prüfung dauert meist zwischen einigen Minuten und einem Tag.

## Die Vorlage wurde abgelehnt

Wählen Sie die Vorlage: Rechts stehen der Ablehnungsgrund und ein Hinweis. Klicken Sie auf **„Korrigieren und neu einreichen“**. Häufige Gründe:

- Variablen nicht in Reihenfolge, ohne Beispiele oder ganz am Anfang oder Ende des Textes;
- Werbetext in der Kategorie „Service“: ändern Sie die Kategorie auf „Marketing“;
- große Versprechen (Geschenke, „garantiert“) ohne Firmennamen.

## Weitere Aktionen

- **„Liste aktualisieren“** holt Vorlagen, die außerhalb der Plattform erstellt wurden.
- **„Test an mich senden“** schickt eine aktive Vorlage an Ihre eigene Nummer. Der Test wird nach Tarif berechnet. Enthält die Vorlage ein Bild, Video oder Dokument in der Kopfzeile, Variablen oder eine Schaltfläche mit Link oder Code, fragt das Testfenster danach: Die Beispiele aus der Vorlage sind eingesetzt, die Datei können Sie hochladen oder als https://-Link angeben. Der Test öffnet keinen Dialog in „Chats“; antwortet jemand darauf, öffnet sich ein normaler neuer Dialog.
- **„Löschen“** ist nur für den Inhaber und erfordert eine Bestätigung. Meta löscht die Vorlage in allen Sprachen, der Name kann 30 Tage lang nicht wieder verwendet werden.

Wird eine Vorlage pausiert, werden Kampagnen mit ihr automatisch pausiert.

## Aitu-Vorlagen

Aitu-Vorlagen werden von Aitu freigegeben und von Ihrem Manager zusammen mit der Textsprache auf der Plattform eingetragen. Sie stehen auf einem eigenen Reiter „Aitu“ über der Liste, neben dem Reiter „WhatsApp“. Die Spalte „Business-Chat“ zeigt, aus welchem Business-Chat die Vorlage gesendet wird, die Spalte „Preis“ den Aitu-Versandpreis laut Ihrem Tarif. Über die API wird eine Aitu-Vorlage wie eine WhatsApp-Vorlage gesendet: nach Name und Sprache. Eine Aitu-Vorlage können Sie sich per Telefonnummer zum Test senden: Aitu meldet keine Zustellung, daher wird der Test beim Senden abgebucht; ist die Nummer nicht in Aitu, wird nichts abgebucht. Entfernen oder ändern kann eine Aitu-Vorlage nur Ihr Manager.
