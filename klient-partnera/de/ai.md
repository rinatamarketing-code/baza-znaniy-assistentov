# KI-Agenten

Ein KI-Agent kann Kunden in den Chats statt der Operatoren antworten oder Operatoren Antworten vorschlagen. KI wird **getrennt** von den Nachrichten berechnet.

Begriffe: Ein **KI-Agent** antwortet mit KI. Eine **automatische Antwort** ist ein von Ihnen festgelegter Text ohne KI; sie wird gesendet, wenn die KI ausgeschaltet ist.

## Wer antwortet den Kunden

Wählen Sie eine von drei Optionen:

| Option | Funktionsweise |
|---|---|
| **Nur Operatoren** | Die KI antwortet nicht. Sind die Operatoren beschäftigt oder ist außerhalb der Arbeitszeit, geht die automatische Antwort raus. |
| **KI-Agent der Plattform** | Ihr Agent mit Anweisung, Wissensdatenbank und CRM-Daten. Er antwortet in allen Kanälen, übergibt Schwieriges an einen Operator und kann Operatoren Antworten vorschlagen. |
| **KI von Meta** | Agent Meta Business AI auf Ihrer WhatsApp-Nummer. Lernt aus Website und Katalog in der Meta Business Suite und übergibt die Unterhaltung selbst an einen Operator. |

Die Option schaltet der Inhaber um. Die Wahl gilt für alle Nummern des Kontos.

## Was die Seite zeigt

- **Agentenkarte** (bei „KI-Agent der Plattform“): Name, Status, Anfang der Anweisung, Inhalt der Wissensdatenbank, die Wörter, bei denen der Agent an einen Operator 🧑‍💻 übergibt, und wann er antwortet. **„Agent einrichten“** öffnet seine Einstellungen, **„Im Chat mit dem Agenten testen“** den Testchat.
- **Kanäle**: für jede Nummer und jeden Bot, wie viele Antworten die KI in diesem Monat gegeben hat, wie viele Unterhaltungen an einen Operator 🧑‍💻 übergeben wurden, und der Schalter **„KI antwortet“**.
- **Monatssummen**: KI-Antworten (nach Kanälen), an Operatoren übergeben und Anteil solcher Unterhaltungen, wie viel für Antworten zu welchem Preis abgebucht wurde und ob das Modul „KI-Agenten“ aktiv ist. Der Preis pro Antwort wird genau mit Nachkommastellen angezeigt; sind KI-Antworten im Tarif enthalten, steht dort statt eines Preises „im Tarif enthalten“.

## Wann der KI-Agent antwortet

Der Modus wird unter „Chats“ → „⚙ Einstellungen“ → „KI und Auto-Antwort“ festgelegt (die Agentenkarte verlinkt dorthin in der Zeile „Wann er antwortet“):

- **immer**;
- **zuerst** — der KI-Agent betreut den Kunden, bis ein Operator die Unterhaltung annimmt;
- **wenn die Operatoren beschäftigt sind oder der Kunde länger als N Minuten wartet**;
- **nur außerhalb der Arbeitszeit**.

Solange der KI-Agent den Kunden betreut, steht die Unterhaltung in „Neu“ mit der Markierung „KI“. Der Agent beantwortet einfache Fragen, fasst das Anliegen zusammen und nennt den Platz in der Warteschlange. Nimmt ein Operator die Unterhaltung an, verstummt der KI-Agent und der Operator sieht eine **Zusammenfassung des Gesprächs**. Unterhaltungen, die der Agent nachts geführt hat, werden morgens an Operatoren verteilt.

**Automatische Antwort.** Ist die KI aus, erhält der Kunde den von Ihnen festgelegten Text. Darin können Sie `{queue}` (Platz in der Warteschlange) und `{wait}` (ungefähre Wartezeit) verwenden. Die automatische Antwort geht höchstens einmal in 12 Stunden pro Unterhaltung raus.

## Meta-KI

1. Wählen Sie **„Meta-KI“**.
2. Schreiben Sie, was der Agent dem Kunden bei der Übergabe an einen Operator sagt, und klicken Sie auf „Speichern“.
3. Wissen, Ton und verbotene Themen des Meta-Agenten stellen Sie nur in der Meta Business Suite → Business AI ein.

Um selbst zu antworten, schreiben Sie dem Kunden einfach im Chat: Der Agent zieht sich zurück.

## Plattform-KI: Antworteinstellungen

1. Wählen Sie **„KI-Agent der Plattform“** und klicken Sie auf **„+ Agent“** (oder „Agent einrichten“ bei einem bestehenden).
2. Wählen Sie die Aufgabe: **„Antwortet Kunden“** oder **„Schlägt Operatoren Antworten vor“**. Es arbeitet jeweils ein Agent pro Typ.
3. Oben auf der Agentenseite stehen Name, der Schalter **„Antwortet Kunden“** und „Speichern“. Darunter vier Blöcke:
   - **1. Wie er antwortet:** Name; Ton — freundlich, neutral oder förmlich; Stil in eigenen Worten, z. B. „Kurz, 1–3 Sätze, ohne Emojis“; Begrüßung in der ersten Antwort; Antwortsprachen. Der Agent antwortet in der Sprache des Kunden; schreibt der Kunde in einer anderen Sprache, in der ersten markierten.
   - **2. Anweisung** — was der Agent tut und wie er die Unterhaltung führt.
   - **3. Wissensdatenbank** — Fakten über das Unternehmen, Preise, Bedingungen. **„+ Datei“** lädt PDF, Word (.docx), Excel (.xlsx), TXT oder CSV hoch: Der Agent kennt den Text ab der nächsten Antwort, die Datei selbst wird nicht gespeichert. Die Dateien stehen als Liste unter dem Feld: **„Ersetzen“** lädt eine neue Version hoch, **×** löscht sie. Ein gescanntes PDF ohne Text funktioniert nicht: Fügen Sie den Text über **„+ Text“** ein, das einen neuen Absatz hinzufügt. Grenzen für Dateigröße, Text pro Datei und Anzahl der Dateien legt die Plattform fest; ist eine Datei größer, teilen Sie sie auf. Hier stehen auch **häufige Fragen** („+ Frage“) und **Links, die der Agent Kunden geben darf**: Der Agent gibt nur diese Links und liest die Seiten nicht, übertragen Sie Wichtiges daher in die Wissensdatenbank.
   - **4. Wann er an einen Operator übergibt 🧑‍💻** — Wörter, bei denen die Unterhaltung sofort an einen Operator geht (mit „+“ hinzufügen, mit dem Kreuz entfernen), das Häkchen **„Der Agent ist sich der Antwort nicht sicher“** und **verbotene Themen**: Der Agent bespricht sie nicht und übergibt die Frage an einen Operator.
4. Stellen Sie rechts im Fenster **„Agent testen“** Fragen wie ein Kunde. Getestet wird mit den Einstellungen links, auch ungespeicherten. Antworten werden nirgends gesendet und nicht berechnet. „Neu beginnen“ leert den Testchat.
5. Klicken Sie auf **„Speichern“**.

**KI-Stufe.** Die Plattform-KI antwortet auf einer der Stufen: ★ Basis, ★★ Standard oder ★★★ Maximum — je mehr Sterne, desto klüger die Antworten. Ihre Stufe sehen Sie unter „Guthaben & Tarif“, ändern können Sie sie über Ihren Manager. Der Agent nennt nicht, auf welcher Technologie er läuft: Auf eine solche Frage antwortet er, dass er der KI-Assistent Ihres Unternehmens ist.

## KI-Agent einer Abteilung

Ist das Modul „Abteilungen“ aktiv, wählen Sie beim Anlegen eines Agenten **„Für wen“**: das ganze Unternehmen oder eine Abteilung. Ein Abteilungsagent antwortet (oder schlägt vor) nur in Dialogen der Nummern dieser Abteilung. In Dialogen anderer Nummern arbeitet der Agent des Unternehmens. Das Unternehmen und jede Abteilung können je einen eigenen aktiven Agenten jeder Art haben. Ist die Abteilung archiviert oder das Modul aus, antwortet der Agent des Unternehmens.

## Wann der KI-Agent an einen Operator übergibt

- der Kunde hat ein Wort aus der Liste geschrieben oder ein verbotenes Thema angesprochen;
- der Agent ist sich bei der Antwort unsicher;
- der Kunde will einen Menschen, beschwert sich, oder die Frage erfordert eine Entscheidung eines Mitarbeiters;
- das Guthaben reicht nicht oder das Tageslimit der KI ist erreicht.

Solange alle Operatoren beschäftigt sind, betreut der Agent den Kunden weiter und übergibt nicht nach Stichwörtern: Die Unterhaltung wartet ohnehin auf einen Operator. Hat ein Operator sie übernommen, schweigt die KI, bis jemand auf „An KI zurückgeben“ klickt.

Der KI-Agent antwortet nur innerhalb des 24-Stunden-Fensters nach der Nachricht des Kunden.

## KI nach Kanälen

Es gibt einen KI-Agenten für alle Kanäle. Die Karte „Kanäle“ zeigt für jeden Kanal, wie viele Antworten die KI in diesem Monat gegeben hat, wie viele Unterhaltungen an einen Operator übergeben wurden, und den Schalter „KI antwortet“. Schalten Sie ihn für einen Bot aus, wenn dort nur Operatoren antworten sollen. Die automatische Antwort außerhalb der Arbeitszeit läuft weiter.

KI von Meta funktioniert nur in WhatsApp. Damit die KI in Telegram antwortet, wählen Sie „KI-Agent der Plattform“.

## Bezahlung

Die Abrechnungseinheit steht in Ihrem Tarif: **eine KI-Unterhaltung pro 24 Stunden** oder **eine KI-Antwort**. Vorschläge an Operatoren zählen mit, der Testchat nicht. Ihr Tarif kann ein Paket an Einheiten pro Zeitraum enthalten, darüber hinaus wird jede Einheit vom Guthaben abgebucht. Sind noch 10 % des Pakets übrig, erhalten Sie eine Benachrichtigung. Verbrauch und Abbuchungen stehen unten im Bereich.
