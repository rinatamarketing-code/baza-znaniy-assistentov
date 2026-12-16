# CRM-Integrationen

Verbinden Sie Ihr CRM, damit Operatoren und KI die Kundendaten direkt im Chat sehen und die Zusammenfassung der Unterhaltung zurück ins CRM geht.

Unterstützt werden **Bitrix24**, **amoCRM / Kommo**, **HubSpot** und **Ihr eigenes CRM** per API. Verbunden werden kann ein CRM.

## Verbinden

1. Klicken Sie bei Ihrem CRM auf **„Verbinden“**.
2. Fügen Sie den Zugangsschlüssel ein:
   - **Bitrix24:** „Entwickler“ → „Sonstiges“ → „Eingehender Webhook“. Rechte: CRM (crm) und Benutzer (user). Kopieren Sie die vollständige Webhook-Adresse.
   - **amoCRM / Kommo:** Kontoadresse und langfristiges Token.
   - **HubSpot:** Settings → Integrations → Private Apps → Create. Berechtigungen: `crm.objects.contacts` (read, write), `crm.objects.deals.read`, `crm.objects.owners.read`. Fügen Sie das Token ein.
   - **Eigenes CRM:** Adresse Ihrer API (nur https) und ein Token. Wir senden POST-Anfragen mit dem Header `Authorization: Bearer <Token>`.
3. Geben Sie eine Kundennummer ein, die sicher im CRM steht, und klicken Sie auf **„Prüfen“**. Sie sehen, welche Daten ankommen.
4. Wählen Sie, was eingeschaltet wird:
   - eine neue Unterhaltung direkt dem zuständigen Betreuer aus dem CRM zuweisen (wenn er mit derselben E-Mail Operator im Konto ist);
   - die Zusammenfassung einer geschlossenen Unterhaltung als Kommentar zum CRM-Kontakt schreiben.

## Was Sie im Chat sehen

Name aus dem CRM, letzte Deals (Betrag, Phase), zuständiger Betreuer, Ihre eigenen Felder (beim eigenen CRM). Die Daten werden aktualisiert, wenn der Kunde schreibt, höchstens einmal pro Stunde. Ein Operator kann sie mit „Aus CRM aktualisieren“ neu laden.

## Wenn das CRM nicht erreichbar ist

Die Zusammenfassung wird automatisch erneut gesendet, bis zu 8 Versuche mit wachsender Pause. Der Fehler wird auf der CRM-Karte angezeigt.

Schlüssel werden verschlüsselt gespeichert und nie vollständig angezeigt. Zum Trennen klicken Sie auf **„Trennen und löschen“**: Die CRM-Daten in den Kontakten werden gelöscht.

Google Sheets binden Sie vorerst über „Kontakte“ an: Laden Sie die Tabelle als CSV hoch.
