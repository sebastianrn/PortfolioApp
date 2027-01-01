layout: page
title: "Privacy Policy"
permalink: /privacy-policy

# Datenschutzerklärung für Gold Portfolio

**Stand:** 1. Januar 2027

Der Schutz Ihrer persönlichen Daten ist uns ein wichtiges Anliegen. Diese Datenschutzerklärung erläutert, wie die Android-App **Gold Portfolio** (im Folgenden "die App") Daten verarbeitet.

## 1. Grundsatz der lokalen Datenspeicherung
Die App ist darauf ausgelegt, Ihre Privatsphäre maximal zu schützen. Alle von Ihnen eingegebenen Informationen über Ihre Goldbestände (wie Bezeichnung, Menge, Kaufpreise und Historie) werden ausschließlich **lokal auf Ihrem Endgerät** in einer gesicherten Datenbank (Room/SQLite) gespeichert.

Es findet keine automatische Übertragung Ihrer Portfoliodaten an unsere Server oder Dritte statt.

## 2. Datenerhebung und -verarbeitung

### a) Marktpreis-Aktualisierungen
Um Ihnen aktuelle Marktwerte anzuzeigen, ruft die App Daten von externen Schnittstellen ab:
* **GoldAPI.io:** Zur Abfrage des aktuellen Gold-Spotpreises über eine verschlüsselte HTTPS-Verbindung.
* **Philoro:** Gegebenenfalls werden öffentlich zugängliche Preisdaten von Edelmetallhändlern abgerufen, um spezifische Produktpreise zu aktualisieren.

Bei diesen Anfragen werden technisch bedingt Daten wie Ihre IP-Adresse an die Server der Anbieter übermittelt. Es werden jedoch **keine** Informationen über den Inhalt Ihres Portfolios übertragen.

### b) Backup- und Wiederherstellungsfunktion
Die App bietet eine manuelle Backup-Funktion an:
* **Export:** Wenn Sie ein Backup erstellen, wird eine JSON-Datei mit Ihren Portfoliodaten lokal auf Ihrem Gerät generiert.
* **Teilen-Funktion:** Wenn Sie die "Teilen"-Funktion nutzen, um das Backup in einen Cloud-Speicher (z. B. Google Drive) oder per E-Mail zu versenden, unterliegt die Sicherheit dieser Daten den Bestimmungen des von Ihnen gewählten Drittanbieters.

## 3. Erforderliche Berechtigungen
Die App benötigt lediglich Berechtigungen, die für die Kernfunktionen technisch notwendig sind:
* **INTERNET:** Um aktuelle Goldpreise von der API abzurufen.
* **DATEIZUGRIFF (via FileProvider):** Ermöglicht den sicheren Export und Import von Backup-Dateien.

## 4. Analyse und Tracking
Diese App verwendet **keine** Analyse-Software (wie Google Analytics, Firebase Analytics) und enthält **keine** Werbenetzwerke. Ihr Nutzungsverhalten wird nicht ausgewertet.

## 5. Ihre Rechte und Datenlöschung
Da die Datenhoheit vollständig bei Ihnen liegt, können Sie Ihre Daten jederzeit selbst verwalten:
* **Löschung:** Durch das Löschen eines Eintrags in der App oder durch die Deinstallation der App werden alle lokal gespeicherten Daten sofort und unwiderruflich von Ihrem Gerät entfernt.
* **Auskunft:** Da wir keine Daten zentral speichern, können wir keine Auskunft über Ihre Bestände geben. Ihre Daten gehören Ihnen.

### Optionale Krypto-Ansicht

Die Krypto-Ansicht ist freiwillig. Ohne Verbindung bleibt die App eine reine Gold-Ansicht. Vor der Verbindung stellt die App keine Krypto-Anfragen.

Die App handelt nicht. Sie erteilt keine Kauf- oder Verkaufsaufträge.

#### Welche Daten die App dafür verwendet

Wenn Sie die Krypto-Ansicht verbinden, verarbeitet die App auf dem Gerät:

- die Angaben aus der Pairing-Datei, die Sie selbst importieren: die HTTPS-Adresse des Snapshot-Hosts, den AES-Schlüssel und den öffentlichen Ed25519-Schlüssel zur Prüfung der Signatur
- den heruntergeladenen, verschlüsselten und signierten Snapshot der Strategie, den Sebs eigener Export regelmässig aktualisiert, nach der Prüfung auf dem Gerät: Snapshot-Werte, Bestände, Gewichte, Verlauf und die im Snapshot enthaltenen Trades
- den täglichen EUR/CHF-Referenzkurs der Europäischen Zentralbank
- wenn Sie zusätzlich Revolut X verbinden: das auf dem Telefon erzeugte Ed25519-Schlüsselpaar, den von Ihnen eingefügten nur-lesenden API-Schlüssel, die gelesenen Kontosalden und die daraus berechneten Werte

Goldbestände, die Sie in der App erfassen, bleiben wie bisher lokal.

#### Wohin Anfragen gehen

Die App lädt Daten herunter. Sie lädt keine Gold- oder Krypto-Bestände, Snapshot-Werte oder API-Schlüssel auf einen Server des App-Anbieters hoch.

- **Snapshot-Host:** Die App lädt den verschlüsselten Snapshot per HTTPS von der Adresse in Ihrer Pairing-Datei. Beim Import der Pairing-Datei lädt die App den Snapshot einmal herunter, um ihn zu prüfen, bevor das Pairing gespeichert wird. Der Host sieht die IP-Adresse und die üblichen Verbindungsdaten der Anfrage. Die Adresse steht nur in der Pairing-Datei, die Sie importieren.
- **Revolut X:** Wenn Sie Revolut X verbinden, sendet die App signierte, nur lesende GET-Anfragen an Revolut X. Für die Salden sendet sie den API-Schlüssel, einen Zeitstempel und die Signatur. Öffentliche Ticker-Anfragen enthalten keine Zugangsdaten; sie nennen nur die Handelspaare, für die ein EUR-Preis gebraucht wird. Revolut X sieht diese Anfragen und die IP-Adresse.
- **Europäische Zentralbank:** Die App lädt den öffentlichen Tageskurs EUR/CHF per HTTPS. Die EZB sieht die IP-Adresse und die üblichen Verbindungsdaten. Es werden keine Portfolio-Daten mitgeschickt.

Beim Einrichten von Revolut X können Sie den öffentlichen Schlüssel kopieren oder als Datei teilen. Der private Schlüssel bleibt auf dem Gerät. Er erscheint nicht auf dem Bildschirm.

#### Speicherung auf dem Gerät

Pairing-Daten, Snapshot-Cache, Revolut-X-Zugangsdaten und gespeicherte Live-Salden liegen im App-Speicher, der vom Android-Backup ausgeschlossen ist.

- Pairing-Daten, Revolut-X-Schlüssel und API-Schlüssel sowie gespeicherte Live-Salden sind mit einem Schlüssel im Android Keystore verschlüsselt.
- Der Snapshot bleibt in der heruntergeladenen Form gespeichert: AES-256-GCM, Signatur Ed25519. Die App entschlüsselt und prüft ihn nur auf dem Gerät.

Die App verkauft diese Daten nicht und gibt sie nicht zu Werbe- oder Analysezwecken weiter. Es gibt keine Analyse-Software und keine Werbenetzwerke.

#### Löschen

- **Krypto anzeigen** auf Aus stellen blendet die Krypto-Ansicht aus und stoppt Snapshot-, Revolut-X- und EZB-Anfragen der Krypto-Ansicht. Die gespeicherten Verbindungsdaten bleiben auf dem Gerät, bis Sie trennen oder die App deinstallieren.
- **Revolut X trennen** löscht die Revolut-X-Zugangsdaten und die gespeicherten Live-Salden auf diesem Gerät.
- **Snapshots trennen** löscht Pairing-Daten, Snapshot-Cache, Sequenzstand, Revolut-X-Zugangsdaten und gespeicherte Live-Salden auf diesem Gerät.
- **Deinstallation** entfernt die lokal gespeicherten App-Daten von diesem Gerät.

Das Trennen in der App widerruft den API-Schlüssel bei Revolut nicht. Widerrufen Sie den nur-lesenden Schlüssel in Ihrem Revolut-X-Konto, wenn Sie den Zugriff dort beenden wollen.

Nach dem Import löschen Sie die Pairing-Datei selbst vom Telefon. Die App zeigt deren Inhalt nicht an.

#### Kontakt

Fragen zu dieser Erklärung: über den GitHub-Kontakt, der bereits auf dieser Seite steht.

## 6. Kontakt
Bei Fragen zu dieser Datenschutzerklärung oder der App können Sie mich über GitHub kontaktieren:
[Github-Profil](https://sebastianrn.github.io/PortfolioApp/)

### Optional crypto view

The crypto view is optional. Without a connection, the app stays gold-only. Before pairing, the app makes no crypto requests.

The app does not trade. It places no buy or sell orders.

#### Data the app uses for this view

When you connect the crypto view, the app processes on the device:

- the contents of the pairing file you import: the HTTPS address of the snapshot host, the AES key, and the Ed25519 public key used to check the signature
- the downloaded encrypted and signed strategy snapshot, which Seb's own export refreshes regularly, after the app decrypts and verifies it on the device: snapshot values, holdings, weights, history, and the trades included in the snapshot
- the European Central Bank daily EUR/CHF reference rate
- if you also connect Revolut X: the Ed25519 key pair generated on the phone, the read-only API key you paste, the balances read from Revolut X, and the values calculated from them

Gold holdings you enter in the app stay on the device, as before.

#### Where requests go

The app downloads data. It does not upload gold holdings, crypto holdings, snapshot values, or API keys to a server run by the app publisher.

- **Snapshot host:** the app downloads the encrypted snapshot over HTTPS from the address in your pairing file. During pairing-file import, the app downloads the snapshot once to verify it, before the pairing is stored. The host sees the IP address and the usual connection data of the request. The address comes only from the pairing file you import.
- **Revolut X:** if you connect Revolut X, the app sends signed, read-only GET requests to Revolut X. Balance requests include the API key, a timestamp, and the signature. Public ticker requests send no credentials; they name only the trading pairs that need an EUR price. Revolut X sees those requests and the IP address.
- **European Central Bank:** the app downloads the public daily EUR/CHF rate over HTTPS. The ECB sees the IP address and the usual connection data. No portfolio data is sent.

During Revolut X setup you can copy the public key or share it as a file. The private key stays on the device. It is not shown on screen.

#### Storage on the device

Pairing data, the snapshot cache, Revolut X credentials, and saved live balances sit in app storage that Android backup excludes.

- Pairing data, Revolut X keys and the API key, and saved live balances are encrypted with a key held in the Android Keystore.
- The snapshot stays stored in the downloaded form: AES-256-GCM, Ed25519 signature. The app decrypts and verifies it only on the device.

The app does not sell this data and does not share it for advertising or analytics. There is no analytics software and no advertising network.

#### Deletion

- Turning **Show crypto** off hides the crypto view and stops snapshot, Revolut X, and crypto-view ECB requests. Saved connection data stays on the device until you disconnect or uninstall the app.
- **Disconnect Revolut X** deletes the Revolut X credentials and saved live balances on this device.
- **Disconnect snapshots** deletes pairing data, the snapshot cache, the sequence guard, Revolut X credentials, and saved live balances on this device.
- **Uninstalling** the app removes the locally stored app data from this device.

Disconnecting in the app does not revoke the API key at Revolut. Revoke the read-only key in your Revolut X account if you want that access to end there.

After import, delete the pairing file from the phone yourself. The app never displays its contents.

#### Contact

Questions about this policy: use the GitHub contact already named on this page.