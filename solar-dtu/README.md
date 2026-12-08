# Solar-DTU ins Heim-WLAN einbinden

Anleitung, um die DTU (Datenübertragungseinheit) eines Balkonkraftwerks mit dem
WLAN zu Hause zu verbinden. Menünamen können je nach App-/Firmware-Version
leicht abweichen.

---

## Vorbereitung

- Die DTU braucht **2,4-GHz-WLAN** – ein reines 5-GHz-Netz funktioniert nicht.
- Standort mit gutem Empfang zum Router **und** zum Wechselrichter wählen,
  ideal dazwischen.
- Bereithalten: WLAN-Name und -Passwort, **Seriennummer der DTU** und
  **des Wechselrichters** (Aufkleber).

---

## Hoymiles DTU-WLite / DTU-Pro (mit App)

1. App **S-Miles Installer** (Hoymiles) installieren und Konto anlegen.
2. DTU per USB-Netzteil an Strom anschließen, ca. 1 Minute warten.
3. In der App den Werkzeugbereich öffnen („Toolkit" bzw. „O&M") ›
   **Netzwerkkonfiguration**.
4. Handy mit dem WLAN der DTU verbinden – meist **„DTUL-…"** oder **„DTUBI-…"**
   mit der Seriennummer im Namen. Steht ein Passwort auf dem Aufkleber, dieses verwenden.
5. In der App das **Heim-WLAN auswählen**, Passwort eingeben, speichern.
6. Warten, bis die LED der DTU dauerhaft leuchtet – dann ist sie online.
7. In der App eine **Anlage anlegen** und DTU sowie Wechselrichter per
   Seriennummer/QR-Code hinzufügen.
8. Für die Alltagsansicht zusätzlich die App **S-Miles Home** nutzen.

---

## OpenDTU (selbstgebaut)

1. DTU an Strom anschließen. Sie öffnet ein eigenes WLAN **„OpenDTU-…"**,
   Passwort **`openDTU42`**.
2. Im Browser **http://192.168.4.1** öffnen, anmelden mit **admin / openDTU42**.
3. **Einstellungen › Netzwerk**: Heim-WLAN und Passwort eintragen, speichern.
4. **Einstellungen › Sicherheit**: Admin-Passwort ändern.
5. **Einstellungen › Inverter**: Seriennummer des Wechselrichters eintragen.
6. Danach ist die DTU unter der IP-Adresse erreichbar, die der Router vergibt
   (Geräteliste im Router).

---

## Wenn es nicht klappt

- Im Router prüfen, ob 2,4 GHz aktiv ist; bei kombiniertem Netz ggf.
  vorübergehend ein eigenes 2,4-GHz-Netz anlegen.
- Sonderzeichen im WLAN-Passwort können Probleme machen.
- DTU näher an den Router stellen oder einen WLAN-Repeater nutzen.
- Zurücksetzen: Reset-Taste der DTU ca. 10 Sekunden gedrückt halten.
