# Benutzer & Rollen

Hier lädt der Inhaber Kollegen ein und vergibt Rollen.

## Benutzer hinzufügen

1. Klicken Sie auf **„+ Hinzufügen“**. Das Fenster „Neuer Benutzer“ öffnet sich.
2. Geben Sie Name, E-Mail, Telefon (dorthin gehen Bestätigungscodes) und Rolle ein. Die Telefonnummer wird geprüft: eine Nummer mit Buchstaben wird nicht gespeichert.
3. Belegt die Rolle eine Operator-Lizenz, zeigt die Plattform den Betrag. Bestätigen Sie die Abbuchung.
4. Klicken Sie auf „Hinzufügen“. Der Kollege erhält eine E-Mail mit Link.
5. Er öffnet den Link und legt sein Passwort selbst fest. Der Link ist 3 Tage gültig.

## Rollen

| Rolle | Darf |
|---|---|
| Kontoinhaber | alles, einschließlich Geld, Benutzer, Nummernanbindung und gefährliche Aktionen |
| Operator | Chats, Kontakte, Vorlagen; Kundennummern, wenn „Kundennummern sehen“ angehakt ist |
| Buchhaltung | Guthaben und Rechnungen, Einzelnachweis, Statistik, Dokumente, Support |
| Analyst | Ansicht von Kampagnen, Szenarien und Vorlagen, Einzelnachweis, Statistik, Support; versendet nichts |
| Techniker | Integrationen: Nummern und Kanäle, API-Schlüssel, Webhooks, Website-Chat, Störungsmeldungen; ohne Geld und ohne Chats |
| Kampagnenmanager | Kampagnen (auch SMS), Vorlagen, Adressbücher und Sperrliste; ohne «Chats»; belegt einen eigenen Platz |

Ein Konto muss immer mindestens einen Inhaber haben.

## Operator-Lizenzen

Jeder, der in den Chats arbeitet (Inhaber und Operatoren), belegt eine **Lizenz**. Buchhaltung, Analysten und Techniker belegen keine Lizenz.

- Lizenzen werden nach Kalendermonaten bezahlt, voll am 1., ohne tageweise Umrechnung.
- Eine zusätzliche Lizenz über die bezahlten hinaus kostet den vollen Monat, auch wenn Sie den Operator mitten im Monat hinzufügen.
- Der Block „Operator-Lizenzen“ zeigt, wie viele der im Tarif enthaltenen Plätze belegt sind und was der nächste Platz kostet, zum Beispiel: „3 von 3 im Tarif enthaltenen Plätzen belegt. Der nächste Platz ist eine Lizenz für 5 000 ₸ pro Monat.“
- Ein Benutzer im Archiv gibt seinen Platz frei. Um nicht mehr für eine Lizenz zu zahlen, stellen Sie bis zum 15. einen Kündigungsantrag („Guthaben & Tarif“ → „Aktive Dienste“): Sie endet zum 1. des nächsten Monats. Mehr: [FAQ](faq.md#otklyuchit-uslugu).

## Kampagnenmanager-Lizenzen

Ein Kampagnenmanager belegt **einen eigenen Platz**, getrennt vom Operator-Platz: mit eigenem Preis im Tarif und eigener Anzahl enthaltener Plätze. Der Block «Kampagnenmanager-Lizenzen» zeigt, wie viele Plätze belegt sind und was der nächste kostet.

- Die Lizenz wird wie eine Operator-Lizenz bezahlt: für den Kalendermonat im Voraus, verlängert am 1.
- Legt der Tarif keinen Preis für einen solchen Platz fest, lässt sich über die enthaltenen hinaus kein Kampagnenmanager hinzufügen: die Plattform meldet ein Problem, und der Manager der Plattform erhält ein Signal.
- Einen Operator zum Kampagnenmanager zu machen ist ein neuer Platz der anderen Art: die Plattform zeigt den Betrag.

## Weitere Aktionen

- **„Bearbeiten“** — Name, Rolle und Telefon, beim Operator außerdem „Kundennummern sehen“ (siehe [unten](users.md#nomera-klientov)).
- **„Ins Archiv“** — wenn ein Kollege nicht mehr bei Ihnen arbeitet. Er kann sich nicht mehr anmelden, offene Sitzungen werden beendet. Ein Benutzer kann nicht gelöscht werden, und nichts wird gelöscht: sein Name bleibt in Protokoll, Chats, Versänden und Berichten. Sich selbst oder den letzten Inhaber können Sie nicht ins Archiv verschieben.
- **„Link zum Zurücksetzen“** — der Benutzer erhält eine E-Mail mit Link und legt das neue Passwort selbst fest. Sie sehen das Passwort nicht. Bis er es ändert, funktioniert das alte weiter.
- **„E-Mail ändern“** — die Anmelde-E-Mail. Geben Sie die neue ein: an sie geht eine E-Mail mit Link, an die bisherige eine Mitteilung. Bis der Link geöffnet wird, erfolgt die Anmeldung mit der bisherigen E-Mail. Nach der Bestätigung bleibt das Passwort gleich, der Benutzer wird auf allen Geräten abgemeldet, und an die bisherige Adresse geht eine E-Mail. Ihre eigene E-Mail ändern Sie selbst, mit Ihrem aktuellen Passwort. Solange die Änderung auf Bestätigung wartet, können Sie sie im selben Fenster abbrechen. Jede Aktion wird protokolliert.

<a id="nomera-klientov"></a>
## Kundennummern: vor einem Operator verbergen

Wenn ein Operator die Nummern Ihrer Kunden nicht sehen soll, öffnen Sie beim Operator **„Ändern“** und entfernen Sie das Häkchen **„Kundennummern sehen“**. Standardmäßig ist es gesetzt.

Ohne Häkchen sieht der Operator Nummern maskiert, zum Beispiel `+7 701 *** 40`, in allen Kanälen: in der Chatliste, der Kontaktkarte, den Kontaktbüchern, der Sperrliste und den Benachrichtigungen. Er antwortet weiter in Chats und kann zuerst an eine Nummer schreiben, die ihm genannt wurde. In der Suche findet man einen Kunden nur über die vollständige Nummer. Der Nachrichtentext wird nicht verborgen: Hat jemand eine Nummer selbst in eine Nachricht geschrieben, sieht der Operator sie.

Der Inhaber sieht Nummern immer, Buchhaltung und Analysten sehen ohnehin die Maske. Ändern Sie die Rolle des Operators, kehrt das Häkchen zum Standard zurück. Jede Änderung wird im Protokoll gespeichert.

<a id="arhiv"></a>
## Archiv

Die Liste hat zwei Reiter: **„Aktiv“** und **„Archiv“**. Zuerst öffnet sich „Aktiv“, ehemalige Kollegen stören also nicht. In beiden Reitern gibt es die Suche nach Name, E-Mail oder Telefon und einen Rollenfilter. Eine lange Liste wird zu je 50 geblättert.

Im Reiter „Archiv“ sehen Sie, wann und von wem ein Benutzer ins Archiv verschoben wurde. „Plattform“ bedeutet: die Plattform oder ihr Mitarbeiter. **„Aus dem Archiv zurückholen“** öffnet die Anmeldung wieder mit dem bisherigen Passwort. Ist das Passwort vergessen, senden Sie einen „Link zum Zurücksetzen“. Ist es ein Inhaber oder Operator und keine Lizenz frei, zeigt die Plattform den Betrag vor dem Zurückholen.

Ein Benutzer im Archiv wird beim Übergeben eines Chats nicht angeboten. Verschieben ins Archiv und Zurückholen werden protokolliert.

<a id="chasovoy-poyas-kompanii"></a>
## Zeitzone des Unternehmens

Den Block „Zeitzone des Unternehmens“ unten auf der Seite sieht der Inhaber. Ruhezeiten für Benachrichtigungen, Zeiten für Werbeversand, Arbeitszeiten von Chats und KI-Agent, Statistik und Berichte richten sich nach dieser Zone. Alle Benutzer, die unter „Passwort und Anmeldung“ keine eigene Zone gewählt haben, sehen Zeiten ebenfalls in ihr.

Rechnungen, Kalendermonat und Kurs richten sich nach der Zeitzone des Vertrags, die derselbe Block anzeigt. Eine Änderung der Unternehmenszone ändert sie nicht. Die Änderung wird im Protokoll festgehalten.
