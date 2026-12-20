# Datenschutzerklärung — Gutschein-Helfer

Stand: 20. Dezember 2026 · Version 2.0.0 · Kontakt: ivanescamillardz@gmail.com

Gutschein-Helfer ist eine Chrome-Erweiterung ohne Server des Entwicklers: kein Konto, keine Statistik, keine
Werbung, kein Tracking. Alle Angaben (Name, E-Mail, Karte, Gutschein-Codes) bleiben im Chrome-Profil des Nutzers
(`chrome.storage.local`) und werden nur an die Dienste übertragen, die der Nutzer selbst für den Kauf verwendet
(Mitarbeiterportal, Gutschein-Shop, Zahlungsdienst Mollie, Uber).

## 1. Verantwortlicher
Privater Entwickler (Einzelperson): Ivan Escamilla, Kontakt ivanescamillardz@gmail.com. Unabhängiges Privatprojekt,
keine Verbindung zu DHL, Vouchers-at-Work, Mollie, Uber oder Uber Eats.

## 2. Aufbau
Eine einzelne Chrome-Erweiterung; keine Begleit-Software, kein lokaler Server. Der Hintergrundprozess öffnet
Hintergrund-Tabs auf den Shops, füllt Formulare mit den gespeicherten Angaben aus und liest den Gutschein-Code
aus der PDF-Datei der Bestellseite. Speicherung nur lokal in `chrome.storage.local`.

## 3. Daten
| Daten | Zweck | Speicherort | Dauer |
|---|---|---|---|
| Vorname, Nachname, E-Mail | Rechnungsadresse, Bestellbestätigung | chrome.storage.local | bis Änderung/Deinstallation |
| Karteninhaber, Kartennummer, Ablaufdatum, CVC | Bezahlung bei Mollie | chrome.storage.local | bis „Karte entfernen“/Deinstallation |
| Gutschein-Codes und Guthaben | Kauf, Aufbewahrung, Einlösung bei Uber | chrome.storage.local | bis Löschen/Deinstallation |
| Kaufstatus (Schritt, Betrag, Fehler) | Fortschrittsanzeige | chrome.storage.local | bis nächster Kauf/Deinstallation |

Nicht verarbeitet: Portal-Passwörter, E-Mail-Postfächer oder E-Mail-Inhalte, Standort, Geräte-Kennungen,
Browser-Verlauf, Gesundheits- oder biometrische Daten, Nutzungsstatistiken. Kein Profiling, keine Fern-Code-Ausführung.

## 4. Empfänger
Nur die für den gestarteten Kauf nötigen Dienste, direkt aus dem Browser: dhl.mitarbeiterangebote.de (Angebot),
deu.vouchers-at-work.com (Shop, Bestellabschluss, Gutschein-PDF), js.mollie.com (Kartenfelder), wallet.uber.com /
ubereats.com (Bestellwert, Einlösung). Kein Verkauf, keine Werbeweitergabe, keine Kopie beim Entwickler.

## 5. Berechtigungen
- `storage`: lokale Speicherung der Angaben.
- `*.mitarbeiterangebote.de`: Link zum Shop anklicken.
- `*.vouchers-at-work.com`: Formulare ausfüllen, Bestellung abschließen, Gutschein-PDF lesen.
- `js.mollie.com`: Kartenfelder ausfüllen.
- `*.ubereats.com`, `*.uber.com`: Bestellbetrag erkennen, Angebot anzeigen, Code in der Uber-Geldbörse einlösen.

## 6. Rechtsgrundlagen
Art. 6 Abs. 1 lit. b DSGVO (Durchführung des ausgelösten Kaufs) und lit. a DSGVO (Einwilligung durch Speichern der
Angaben; widerrufbar durch Löschen/Deinstallation).

## 7. Löschung
Alle Daten liegen lokal. Name/E-Mail änderbar, Karte über „Karte entfernen“, alles durch Deinstallation der
Erweiterung. Der Entwickler hat keine Kopie.

## 8. Sicherheit
Daten im Chrome-Profil sind durch Benutzerkonto und Browser geschützt, aber nicht zusätzlich verschlüsselt. Wer
Zugriff auf das entsperrte Profil hat, kann sie sehen. Gutschein-Codes wie Bargeld behandeln.

## 9. Rechte
Auskunft, Berichtigung, Löschung, Einschränkung, Übertragbarkeit, Widerspruch, Beschwerde bei einer Aufsichtsbehörde.
Da nichts beim Entwickler gespeichert ist, lassen sich Ansprüche direkt im Browser erfüllen.

## 10. Keine Werbung, kein Tracking
Keine Werbung, Analyse, Telemetrie, Affiliate- oder Tracking-Pixel; keine Meldung von Nutzungsdaten.

## 11. Änderungen
Anpassung bei geänderten Funktionen/Datenflüssen; Datum oben wird aktualisiert.

## English summary
Chrome extension, no developer server, no account, no analytics/ads/tracking. Name, e-mail, card (including CVC)
and gift-card codes stay in the user's Chrome profile (`chrome.storage.local`). It touches pages only on
dhl.mitarbeiterangebote.de, deu.vouchers-at-work.com, js.mollie.com, ubereats.com and uber.com for the purchase the
user starts. No e-mail access, no stored portal password, no remote code, nothing sent to the developer. Contact:
ivanescamillardz@gmail.com.
