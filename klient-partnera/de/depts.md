# Abteilungen

Dieser Bereich ist für ein Unternehmen, in dem mehrere Abteilungen getrennt arbeiten, zum Beispiel Marketing, Inkasso und Kundenservice. Es bleibt ein Unternehmen: Guthaben, Tarif, Vertrag, Rechnung, Abschlussdokumente und Kontakte sind gemeinsam. Jede Abteilung hat eigene Mitarbeiter und eigene Nummern. Der Bereich ist verfügbar, wenn das Modul „Abteilungen“ in Ihrem Tarif enthalten ist. Die Abteilungen verwaltet der Inhaber des Kontos.

## Abteilung anlegen

Klicken Sie auf **„Neue Abteilung“** und geben Sie einen Namen ein. Klicken Sie dann bei der Abteilung auf **„Ändern“**: Markieren Sie die Mitarbeiter der Abteilung und wählen Sie, für wen die Abmeldung von der Werbung dieser Abteilung gilt, **„Gesamtes Unternehmen“** oder **„Nur diese Abteilung“**. Ein Mitarbeiter kann in mehreren Abteilungen arbeiten.

## Nummern der Abteilungen

Wählen Sie in der Tabelle **„Nummern und Abteilungen“** für jede Nummer eine Abteilung. Eine Nummer **„Gesamtes Unternehmen“** ist gemeinsam.

## Wer was sieht

- Ein Operator einer Abteilung sieht nur Chats der Nummern seiner Abteilung.
- Inhaber, Buchhalter und Analyst sehen alle Abteilungen.
- Ein Operator ohne Abteilung sieht alles wie bisher.
- Ein neuer Chat auf einer Abteilungsnummer wird nur Operatoren dieser Abteilung zugewiesen. Er kann nicht an einen Mitarbeiter einer anderen Abteilung übergeben werden.

## Archiv

Eine Abteilung kann nicht gelöscht, aber mit **„Archivieren“** ins Archiv verschoben werden. Ihre Nummern werden gemeinsam, Verlauf und Berichte bleiben erhalten. Wiederherstellen können Sie die Abteilung auf dem Reiter **„Archiv“** mit **„Aus dem Archiv zurückholen“**.

## Sperrliste nach Abteilungen

In der Sperrliste zeigt die Spalte **„Für wen“**, ob ein Eintrag für das ganze Unternehmen oder nur für eine Abteilung gilt. Mehr: Hilfe „Sperrliste“.

## Eigene KI-Agenten, API-Schlüssel und Webhooks

Eine Abteilung kann eigene KI-Agenten, API-Schlüssel und Webhooks haben: wählen Sie beim Anlegen unter **„Für wen“** die Abteilung. Vorlagen gehören der Abteilung: eine Vorlage hängt an einer Nummer, und ein Operator der Abteilung sieht nur Vorlagen der Nummern seiner Abteilung. Mehr: Hilfe „KI-Agenten“ und „API und Webhooks“.

## Berichte nach Abteilungen

In „Detaillierung“ und „Statistik“ können Sie eine Abteilung wählen. Jede Nachricht gehört zu der Abteilung, die sie beim Senden oder Empfangen geführt hat: Wechselt eine Nummer die Abteilung oder wird ein Dialog der gemeinsamen Nummer an eine andere Abteilung übergeben, bleiben frühere Nachrichten bei der bisherigen Abteilung. Eine Antwort auf einen Versand gehört zur Abteilung des Versands. Rechnung und Abschlussdokumente bleiben für das Unternehmen gemeinsam.

## Kontrolle: Limits und Leitung

Ist das Paket **„Abteilungen · Kontrolle“** in Ihrem Tarif enthalten, hat das Fenster **„Ändern“** der Abteilung zusätzlich:

- **Ausgabenlimit der Abteilung** und **Zeitraum**: pro Tag, pro Woche oder pro Monat. Den Zeitraum wählen Sie. Leeres Feld: ohne Limit.
- **Anteil am Meta-Tageslimit, %**: welchen Teil des WhatsApp-Tageslimits die Abteilung nutzen darf. Die Anteile aller Abteilungen zusammen dürfen 100 % nicht überschreiten.
- **Abteilungsleitung**. Das Häkchen **„darf Abteilungslimits ändern“** erlaubt der Leitung, Limit und Anteil der eigenen Abteilung zu ändern.

Ist das Ausgabenlimit aufgebraucht, stoppen Kampagnen, Vorlagen und API-Versand dieser Abteilung bis zum nächsten Zeitraum: ein Tag beginnt um 00:00, eine Woche am Montag, ein Monat am 1. Antworten in Chats gehen weiter. Der Inhaber erhält eine Benachrichtigung. Zu den Ausgaben der Abteilung zählen Nachrichten von ihren Nummern und die Reserve ihrer laufenden Kampagnen. KI, Abo und Plätze gelten als Ausgaben des ganzen Unternehmens.

Ist der Meta-Anteil aufgebraucht, stoppen die Kampagnen der Abteilung nicht: die übrigen Nachrichten gehen später, wenn sich der Anteil erneuert.

## Übersicht der Abteilungen

Der Bereich **„Übersicht der Abteilungen“** unter „Berichte“ zeigt je Abteilung Ausgaben, Restlimit, Meta-Anteil und die Nachrichten von heute. Der Inhaber sieht alle Abteilungen, eine Leitung nur die eigenen. Nachrichten und Ausgaben gehören zu der Abteilung, in der die Nummer beim Senden oder Empfangen war: wird eine Nummer in eine andere Abteilung verschoben, bleibt ihre bisherige Historie bei der vorherigen.

## Gemeinsame Nummer

Ist im Tarif das Paket **„Abteilungen · Gemeinsame Nummer“** enthalten, kann eine Nummer der ganzen Firma mehrere Abteilungen bedienen. Setzen Sie unter **„Nummern und Abteilungen“** bei der Nummer das Häkchen **„Abteilungswarteschlangen“** (die Nummer muss der ganzen Firma gehören, nicht einer Abteilung).

- Jede Abteilung hat ihre eigene Warteschlange: Ein Mitarbeiter sieht in „Chats“ nur die Dialoge seiner Abteilung auf dieser Nummer.
- Eine Antwort auf einen Versand geht an die Abteilung, die den Versand gemacht hat. Hat die Person früher an eine Abteilung geschrieben, geht der Dialog dorthin zurück.
- Andere neue Dialoge landen im Tab **„Ohne Abteilung“**. Sie werden von der Bereitschaft bearbeitet.
- Dialog an eine andere Abteilung übergeben: **„Übergeben“ → „An Abteilung“**. Das kann die Bereitschaft, der Inhaber oder ein Mitarbeiter der Abteilung, die den Dialog führt.

## Bereitschaft der gemeinsamen Nummer

In der Karte **„Bereitschaft der gemeinsamen Nummer“** markiert der Inhaber, wer Bereitschaft haben darf. Der Mitarbeiter schaltet in „Chats“ den Status **„Im Dienst · Bereitschaft“** selbst ein. Die Bereitschaft sieht den Tab „Ohne Abteilung“ und erhält neue Dialoge ohne Abteilung; bei mehreren geht es reihum. Pause oder Dienstende beendet die Bereitschaft.
