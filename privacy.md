# Datenschutzerklärung — Gutschein-Helfer

**Gültig ab:** 20. Dezember 2026
**Gilt für:** Chrome-Erweiterung „Gutschein-Helfer" (Version 0.7.1) und den zugehörigen lokalen Helfer für macOS
**Verantwortlich:** Ivan, Einzelentwickler (Privatprojekt), E-Mail: **ivanescamillardz@gmail.com**

---

## Kurzfassung

Gutschein-Helfer ist eine Erweiterung für Google Chrome zusammen mit einem kleinen Helfer-Programm, das auf deinem eigenen Mac läuft. Es gibt **keinen Server des Entwicklers**: Es werden keine Daten an mich gesendet, keine Nutzungsstatistiken erhoben, keine Werbung ausgeliefert und keine Daten verkauft oder an Dritte weitergegeben.

Alles, was du einträgst — Name, Liefer-E-Mail, Karte, Gutschein-Codes, der Gmail-Zugriff und die Anmeldung im Mitarbeiterportal — bleibt in Dateien auf deinem Mac, die nur dein Benutzerkonto lesen kann. Daten fließen ausschließlich direkt zwischen deinem Mac und den Diensten, die du selbst auswählst: dem Gutschein-Shop (Vouchers-at-Work bzw. dessen Zahlungsseite), deinem Gmail-Konto (nur Lesezugriff) und deinem Uber-/Uber-Eats-Konto. Du kannst alles löschen, indem du den Ordner `~/.cb-voucher` entfernst (siehe Abschnitt 7).

---

## 1. Wer ist verantwortlich?

Verantwortlich für die Erweiterung und den Helfer ist der Entwickler:

- Ivan, Privatperson, Einzelprojekt „Gutschein-Helfer"
- Kontakt: **ivanescamillardz@gmail.com**

Es handelt sich um ein unabhängiges Projekt. Es besteht keine Verbindung zu DHL, Corporate Benefits, Vouchers-at-Work, Uber, Uber Eats oder Lieferando; diese Unternehmen sind keine Verantwortlichen und haben das Projekt nicht beauftragt oder freigegeben.

---

## 2. Wie das Produkt aufgebaut ist

Gutschein-Helfer besteht aus zwei Teilen:

1. **Die Chrome-Erweiterung.** Sie blendet auf den Checkout-Seiten von Uber Eats und Lieferando ein kleines Fenster ein, erkennt den Bestellbetrag, startet auf deinen Klick den Gutscheinkauf und trägt einen Gutschein-Code in ein Gutscheinfeld ein. Sie hat kein eigenes Backend und spricht nur mit dem Helfer auf deinem Mac (Adresse `127.0.0.1:18765` bzw. `localhost:18765`).
2. **Der lokale Helfer.** Ein Programm (Python 3), das du einmal auf deinem Mac installierst. Er speichert deine Angaben in `~/.cb-voucher`, öffnet ein sichtbares Chrome-Fenster für den Gutscheinkauf, liest Gutschein-Mails aus deinem Gmail-Postfach und legt die Codes in einer lokalen Geldbörse ab. Er hört nur auf die lokale Adresse `127.0.0.1`, ist also nicht aus dem Internet erreichbar.

Der Helfer wird **nicht** mit der Erweiterung aus dem Chrome Web Store ausgeliefert. Du installierst ihn selbst von deinem Projektordner. Ohne ihn funktioniert die Erweiterung nicht.

---

## 3. Welche Daten werden verarbeitet?

Es werden nur die Daten verarbeitet, die für den Gutscheinkauf und das Einlösen nötig sind. Alle Angaben werden **auf deinem Mac** gespeichert, in Dateien mit dem Rechtestatus `0600` (nur dein Benutzerkonto darf lesen und schreiben) in einem Ordner mit `0700`.

| Daten | Wozu | Wo gespeichert | Wie lange |
|---|---|---|---|
| Vorname, Nachname | Stehen auf der Rechnung des Gutschein-Shops und werden für die Bestellung gebraucht. | `~/.cb-voucher/profile.json` | Bis du sie löschst oder den Ordner entfernst. |
| Liefer-E-Mail-Adresse (deine Gmail-Adresse) | An diese Adresse schickt der Shop den Gutschein-Code; der Helfer sucht in genau diesem Postfach nach der Mail. | `~/.cb-voucher/profile.json` | Bis du sie löschst oder den Ordner entfernst. |
| Optional: Anrede, Rechnungsadresse (Straße, PLZ, Ort, Land) | Nur wenn du sie in der Einrichtung einträgst; sonst wird die Adresse deiner Uber-Eats-Bestellung für das Shop-Formular verwendet. | `~/.cb-voucher/profile.json` | Bis du sie löschst oder den Ordner entfernst. |
| Karteninhaber, Kartennummer, Ablaufdatum | Deine Visa-/Mastercard für den Gutscheinkauf. Die Daten werden beim Bezahlen in die Zahlungsseite des Shops eingetragen. | `~/.cb-voucher/card.json` | Bis du die Karte in der Einrichtung mit „Karte entfernen" löschst oder den Ordner entfernst. |
| Prüfziffer (CVC) | Wird nur benutzt, um die Karte beim Gutscheinkauf zu verifizieren. Sie wird nicht auf der Festplatte gespeichert, sondern nur im Arbeitsspeicher des Helfers gehalten, bis dieser neu startet. | nur Arbeitsspeicher | Ende der Helfer-Sitzung |
| Gutschein-Codes: Kartennummer, PIN, Wert, Restguthaben | Zum Einlösen in deinem Uber-Konto und zur Anzeige deines Guthabens. | `~/.cb-voucher/wallet.json` | Bis du die Karte in der lokalen Übersicht löschst oder den Ordner entfernst. |
| Gmail-Zugriffstoken (OAuth, Berechtigung `gmail.readonly`) | Der Helfer darf in deinem eigenen Postfach nach Gutschein-Mails des Shops suchen und Kartennummer/PIN daraus lesen. | `~/.cb-voucher/google_token.json` | Bis du es löschst oder den Zugriff in deinem Google-Konto widerrufst. |
| Anmeldung im Mitarbeiterportal | Die Anmeldung machst **du selbst** im sichtbaren Chrome-Fenster. Der Helfer liest deine Zugangsdaten nicht mit. Gespeichert wird nur die Sitzung (Cookies) im Browserprofil. | `~/.cb-voucher/chrome-profile/` | Bis du das Profil löschst oder dich abmeldest. |
| Betriebsprotokolle, Screenshots, Debug-Berichte des Helfers | Fehlersuche und Nachvollziehen eines Kaufs. Gutschein-Codes werden nicht in die Protokolle geschrieben. Screenshots und Debug-Berichte können Ausschnitte der Shop-Seiten enthalten. | `~/.cb-voucher/daemon.log`, `daemon.err.log`, `shots/`, `debug_reports.jsonl` | Bis du sie löschst oder den Ordner entfernst. |
| Einstellungen des Helfers (z. B. Abfrage für Gmail, Port, Höchstbetrag) | Betrieb des Helfers. | `~/.cb-voucher/config.json` | Bis du sie löschst oder den Ordner entfernst. |

Nicht verarbeitet werden: IP-Adresse (außer in den Server-Logs der besuchten Websites selbst, die der Entwickler nicht sieht), Standortdaten, Geräte-Kennungen, Browser-Verlauf, Angaben zu Gesundheit, politische Meinungen, biometrische Daten, Nutzungs- oder Klickstatistiken. Es gibt kein Profiling und keine automatisierte Entscheidungsfindung.

Die Erweiterung überträgt an den Entwickler **keine Daten**. Die Berechtigung `storage`, die im Manifest steht, wird derzeit nicht zum Speichern personenbezogener Daten verwendet; deine Einstellungen liegen im lokalen Helfer. Im Chrome-Speicher der Erweiterung werden höchstens kleine technische Merker (etwa „Helfer erreichbar") gehalten.

---

## 4. Wohin gehen die Daten?

Daten fließen nur zwischen deinem Mac und den Diensten, die du für den Kauf und das Einlösen auswählst. Eine Übermittlung an den Entwickler findet nicht statt.

| Empfänger | Welche Daten | Zweck | Rahmen |
|---|---|---|---|
| Gutschein-Shop **deu.vouchers-at-work.com** (Vouchers-at-Work) und dessen Zahlungsseite beim Zahlungsdienst **Mollie** | Name, E-Mail, ggf. Rechnungsadresse, Kartendaten | Bestellung und Bezahlung des Gutscheins. Die Kartendaten gibst du auf der Zahlungsseite des Shops ein; der Helfer füllt sie dort aus deinen lokal gespeicherten Angaben ein. | Es gelten die Datenschutzhinweise von Vouchers-at-Work und Mollie. |
| **Google (Gmail API)** | Lesezugriff auf Gutschein-Mails in deinem Postfach; das Token bleibt lokal | Der Gutschein-Code wird automatisch abgerufen. | Es gelten die Google-Datenschutzerklärung und die Google-API-Nutzungsbedingungen; Berechtigung nur `gmail.readonly` (lesen), kein Senden, kein Löschen. |
| **Uber / Uber Eats** (`uber.com`, `ubereats.com`) | Gutschein-Code (Einlösung im eigenen Uber-Konto), Bestellbetrag auf der Checkout-Seite (nur lesen) | Guthaben einlösen und beim Bezahlen anrechnen. | Es gelten die Datenschutzhinweise von Uber. |
| **Mitarbeiterportal** (DHL Mitarbeiterangebote / Corporate Benefits) | Deine Anmeldung, die du selbst im Browserfenster vornimmst; der Helfer nutzt den weitergeleiteten Shop-Link | Zugang zum vergünstigten Angebot. | Es gelten die Bedingungen des Portals und deines Arbeitgebers. |
| **Google Chrome Web Store** | Technische Daten der Installation und von Updates | Bereitstellung der Erweiterung. | Von Google gesteuert, nicht vom Entwickler; es gelten die Datenhinweise von Google. |

Darüber hinaus gilt:

- **Kein Server des Entwicklers.** Es gibt keine Backend-Datenbank, kein Konto beim Entwickler, keine Cloud-Synchronisation.
- **Keine Analyse, keine Telemetrie, kein Tracking, keine Werbung.** Die Erweiterung enthält keine Analyse-Werkzeuge und keine Werbe-IDs.
- **Kein Verkauf, keine Weitergabe.** Daten werden nicht verkauft, nicht vermietet und nicht zu anderen Zwecken an Dritte gegeben als den oben genannten, von dir ausgelösten Vorgängen.
- **Keine Weitergabe an Dritte außerhalb der genannten Dienste.** Die genannten Anbieter (Google, Uber, Vouchers-at-Work, Mollie) können Daten in ihren eigenen Rechenzentren auch außerhalb der EU verarbeiten; darauf hat der Entwickler keinen Einfluss, und es richtet sich nach deren eigenen Datenschutzhinweisen.

---

## 5. Was die Erweiterung im Browser tut

- **Inhalts-Skript auf `lieferando.de`, `*.lieferando.de`, `*.ubereats.com`, `*.uber.com`:** Es liest auf diesen Seiten den sichtbaren Seitentext (z. B. den Bestellbetrag) und zeigt ein Fenster mit deinem Guthaben. Erst wenn du einen Knopf in diesem Fenster drückst, wird ein Gutschein-Code in ein Gutscheinfeld eingetragen oder ein Kauf gestartet. Die Auswertung findet auf deinem Gerät statt; es werden keine Seiteninhalte an den Entwickler geschickt.
- **Verbindung zum lokalen Helfer:** Die Erweiterung ruft ausschließlich `http://127.0.0.1:18765` bzw. `http://localhost:18765` auf. Das ist dein eigener Mac.
- **Kein Remote-Code.** Alle Programme der Erweiterung sind im Paket enthalten; es wird kein Code aus dem Internet nachgeladen.
- **Keine Anmeldung bei der Erweiterung.** Die Erweiterung hat kein Benutzerkonto; sie funktioniert nur, solange der Helfer auf deinem Mac läuft.

---

## 6. Rechtsgrundlagen (DSGVO)

- **Art. 6 Abs. 1 lit. b DSGVO** — die Verarbeitung ist für die von dir angeforderte Bestellung des Gutscheins und das Einlösen erforderlich (Vertrag bzw. Vertragsanbahnung mit dem Shop).
- **Art. 6 Abs. 1 lit. a DSGVO** — der Zugriff auf dein Gmail-Postfach erfolgt auf deine Veranlassung und mit deiner Einwilligung über die Google-Berechtigung; du kannst sie jederzeit in deinem Google-Konto widerrufen.
- **Art. 6 Abs. 1 lit. f DSGVO** — berechtigtes Interesse an der Bereitstellung einer rein lokalen, sicheren Funktion (Speicherung nur auf deinem Gerät, Schutz vor unbefugtem Zugriff).

Du bist nicht verpflichtet, Daten anzugeben. Ohne Name, E-Mail und Karte kann der Helfer aber keinen Gutschein kaufen; ohne Gmail-Zugriff kannst du den Code nur von Hand eintragen.

---

## 7. Speicherdauer und Löschung

Alle Daten bleiben so lange gespeichert, bis du sie löschst. Der Entwickler hat keine Kopien und kann nichts für dich löschen oder wiederherstellen.

**Einzelne Angaben löschen**

- Karte: in der Einrichtungsseite der Erweiterung auf **„Karte entfernen"** klicken (löscht `card.json`).
- Gutschein-Karten: in der lokalen Helfer-Seite (`http://127.0.0.1:18765/`) einzelne Karten entfernen.
- Gmail-Zugriff: unter <https://myaccount.google.com/permissions> den Zugriff für die App/das Projekt widerrufen und `~/.cb-voucher/google_token.json` löschen.

**Alles löschen**

1. Helfer beenden (falls als Startprogramm eingerichtet):
   ```bash
   launchctl bootout gui/$(id -u)/com.cb-voucher.daemon
   rm ~/Library/LaunchAgents/com.cb-voucher.daemon.plist
   ```
2. Ordner mit allen Daten entfernen (**endgültig**, vorher Gutschein-Codes notieren, falls noch Guthaben offen ist):
   ```bash
   rm -rf ~/.cb-voucher
   ```
   Damit sind Wallet, Profil, Karte, Gmail-Token, Chrome-Profil, Logs und Screenshots gelöscht.
3. Erweiterung unter `chrome://extensions` entfernen.

**Hinweis zu Sicherungen:** Wenn du macOS-Backups (Time Machine oder iCloud-Laufwerk) nutzt, können gelöschte Dateien dort noch eine Zeit lang liegen. Das liegt außerhalb des Einflusses des Entwicklers; lösche in diesem Fall auch die Sicherungskopie oder warte, bis sie überschrieben wird.

---

## 8. Sicherheit und ehrliche Grenzen

**Was der Helfer tut:**

- Ordner `~/.cb-voucher` mit `0700`, Dateien mit `0600` (nur dein Benutzerkonto).
- Der Helfer bindet nur an `127.0.0.1` und ist damit nicht aus dem Netz erreichbar.
- Gutschein-Codes werden nicht in Protokolle geschrieben; die Erweiterung bekommt vom Helfer nur eine maskierte Karte (Marke, letzte vier Ziffern, Ablaufdatum) angezeigt.
- Die Zahlung wird nicht ohne deinen Start-Klick ausgelöst; bei 3-D-Secure bestätigst du ggf. in deiner Banking-App.

**Was du wissen solltest:**

- Kartendaten und Gutschein-Codes liegen als Klartext in JSON-Dateien. Sie sind durch die Dateirechte und dein Benutzerpasswort geschützt, **nicht** durch eine zusätzliche Verschlüsselung. Wer Zugriff auf dein angemeldetes Benutzerkonto hat, kann sie lesen. Aktiviere FileVault (Festplattenverschlüsselung) und sperre deinen Mac, wenn du ihn verlässt.
- Der lokale Helfer hat keine eigene Anmeldung. Zwar ist er nur über `127.0.0.1` erreichbar, andere Programme auf demselben Mac könnten ihn aber ansprechen. Installiere keine unbekannte Software auf dem Gerät, auf dem der Helfer läuft.
- Der Helfer öffnet für den Kauf ein sichtbares Chrome-Fenster mit eigenem Profil. Schließe es, wenn du nicht kaufst, und melde dich im Mitarbeiterportal ab, wenn du das Gerät weitergibst.
- Die Erweiterung ist nur so sicher wie dein Gmail-Konto: Schütze es mit zwei Faktoren und prüfe regelmäßig unter <https://myaccount.google.com/permissions>, welche Zugriffe aktiv sind.

---

## 9. Deine Rechte

Soweit die DSGVO gilt, hast du das Recht auf Auskunft (Art. 15), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20) und Widerspruch (Art. 21) sowie das Recht, eine erteilte Einwilligung jederzeit zu widerrufen (Art. 7 Abs. 3). Da der Entwickler keine personenbezogenen Daten von dir speichert, laufen Auskunfts- und Löschwünsche in der Regel ins Leere — die Daten liegen bei dir und werden von dir selbst gelöscht (Abschnitt 7). Du kannst dich in jedem Fall unter **ivanescamillardz@gmail.com** melden. Außerdem hast du das Recht, dich bei einer Datenschutz-Aufsichtsbehörde zu beschweren (Art. 77), etwa der Behörde an deinem Wohnsitz.

---

## 10. Keine Werbung, kein Tracking

Die Erweiterung und der Helfer enthalten keine Werbung, keine Affiliate-Links, keine Analyse-Dienste (kein Google Analytics, kein Matomo, keine Crash-Reports an Dritte) und kein Tracking über Websites hinweg. Es gibt keine Cookies des Entwicklers.

---

## 11. Änderungen dieser Erklärung

Wenn sich die Funktionen oder die Datenverarbeitung ändern, passe ich diese Erklärung an und aktualisiere das Datum oben. Die jeweils aktuelle Fassung ist die, die mit der Erweiterung ausgeliefert bzw. unter der im Chrome Web Store angegebenen Adresse veröffentlicht wird. Wesentliche Änderungen werden im Änderungsverlauf im Projekt vermerkt.

---

## 12. English summary

**Gutschein-Helfer privacy policy — summary (English)**

Gutschein-Helfer is a Chrome extension plus a small companion helper that runs on the user's own Mac. There is **no developer-operated server**: nothing is sent to the developer, and there is no analytics, telemetry, advertising or selling/sharing of data.

**Data processed (all stored locally on the user's Mac in `~/.cb-voucher`, owner-only permissions, folder 0700 / files 0600):**

- First and last name, delivery email address, and optionally a billing address (`profile.json`) — used to order the gift card from the shop.
- Payment card holder, card number and expiry date (`card.json`) — used only to pay for the gift card at the shop's checkout; the helper exposes only a masked card (brand, last four digits, expiry) to the extension. The CVC is kept in memory only and never written to disk.
- Gift-card codes: card number, PIN, value and remaining balance (`wallet.json`) — used to redeem the card in the user's Uber account and to show the balance.
- Gmail OAuth token with the `gmail.readonly` scope (`google_token.json`) — lets the helper search the user's own mailbox for gift-card emails from the shop and read the code from them.
- The employee-benefits portal login session, in a separate local Chrome profile (`chrome-profile/`). The user logs in themselves; the helper never reads or stores the portal password.
- Helper logs, screenshots and debug reports (`daemon.log`, `daemon.err.log`, `shots/`, `debug_reports.jsonl`).

**Where data goes:** only directly to the services the user chooses — the voucher shop **vouchers-at-work.com** and its payment page (Mollie) for the order and payment, the user's **Gmail** account via the Google API (read-only), and **Uber / Uber Eats** to redeem the gift card and apply the balance at checkout. Installation and updates go through the Chrome Web Store (Google). No developer server, no analytics, no telemetry, no sale or sharing with anyone else. No profiling or automated decision-making.

**Retention and deletion:** data is kept until the user deletes it. Deleting the folder `~/.cb-voucher` removes wallet, profile, card, Gmail token, Chrome profile, logs and screenshots; the extension can be removed in `chrome://extensions`; Gmail access can be revoked at <https://myaccount.google.com/permissions>. The developer holds no copy and cannot delete or recover anything on the user's behalf.

**Security:** files are protected by owner-only file permissions and the user's macOS account, but they are **not additionally encrypted** — full-disk encryption (FileVault) and a locked screen are recommended. The local helper has no login of its own; it listens only on `127.0.0.1` and is not reachable from the internet.

**Legal basis (GDPR):** Art. 6(1)(b) for the requested purchase, Art. 6(1)(a) for Gmail access (revocable at any time), Art. 6(1)(f) for providing a purely local, secure tool.

**Contact:** ivanescamillardz@gmail.com

**Independence:** Gutschein-Helfer is an independent private project and is not affiliated with, endorsed by or connected to DHL, Corporate Benefits, Vouchers-at-Work, Uber, Uber Eats or Lieferando.
