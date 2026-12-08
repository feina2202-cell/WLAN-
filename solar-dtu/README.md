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

## Wechselrichter ersetzt – DTU anpassen

Die DTU kennt Wechselrichter nur über deren Seriennummer. Nach einem Tausch
muss der alte entfernt und der neue eingetragen werden.

**Vorher prüfen:** Passt der neue Wechselrichter zur DTU?
Die Modellbezeichnung steht auf dem Typenschild des Wechselrichters.
- **HM-Serie** (z. B. HM-600, HM-800): funkt per NRF24 – funktioniert mit jeder
  Hoymiles-DTU und mit OpenDTU mit NRF24-Modul.
- **HMS/HMT-Serie** (z. B. HMS-800W-2T): braucht eine DTU, die HMS unterstützt
  (z. B. DTU-WLite-S, DTU-Pro-S) bzw. bei OpenDTU ein **CMT2300A-Funkmodul**.

### Hoymiles (S-Miles Installer)
1. App öffnen › Anlage wählen › **Geräte/Geräteverwaltung**.
2. Alten Wechselrichter auswählen und **ersetzen** (bzw. löschen) und die
   **neue Seriennummer** eintragen oder per QR-Code scannen.
3. Handy mit dem WLAN der DTU verbinden (siehe oben) und im Werkzeugbereich die
   Gerätekonfiguration an die DTU **übertragen/synchronisieren**.
4. Etwa 15–30 Minuten warten, bis der neue Wechselrichter Daten liefert
   (nur bei Tageslicht – er braucht Strom von den Modulen).

### OpenDTU
1. Weboberfläche öffnen › **Einstellungen › Inverter**.
2. Alten Wechselrichter **löschen**.
3. **Neuen hinzufügen**: Seriennummer und Name eintragen, speichern.
4. Bei HMS/HMT unter **Einstellungen › DTU** prüfen, ob das CMT-Modul aktiv ist.
5. Auf der Live-Ansicht warten, bis Daten erscheinen (Tageslicht nötig).

**Tipp:** Kommen keine Daten, DTU kurz vom Strom trennen und näher an den
Wechselrichter stellen – Funkreichweite ist oft das Problem.

---

## Zweiten Wechselrichter zusätzlich betreiben

Sollen alter und neuer Wechselrichter **beide** laufen, den neuen
**hinzufügen** statt den alten zu ersetzen.

### Hoymiles (S-Miles Installer)
1. App öffnen › Anlage wählen › **Geräte/Geräteverwaltung**.
2. **Wechselrichter hinzufügen** und die Seriennummer des neuen Geräts eintragen
   oder per QR-Code scannen – den alten **nicht** löschen.
3. Handy mit dem WLAN der DTU verbinden und die Gerätekonfiguration an die DTU
   **übertragen/synchronisieren**.

### OpenDTU
1. **Einstellungen › Inverter** › **Neuen Inverter hinzufügen** (Seriennummer, Name).
2. Der alte Wechselrichter bleibt in der Liste.

### Grenzen beachten
- **Funktechnik:** HM- und HMS/HMT-Geräte gemischt? Dann braucht die DTU beide
  Funkarten – bei Hoymiles ein Modell mit „-S" (z. B. DTU-WLite-S, DTU-Pro-S),
  bei OpenDTU ein NRF24- **und** ein CMT2300A-Modul.
- **Anzahl:** Die DTU-WLite verwaltet nur wenige Wechselrichter (genaue Zahl im
  Datenblatt des Modells); für größere Anlagen ist die DTU-Pro gedacht.
- **Gesetzliche Grenze:** Ein Balkonkraftwerk darf in Deutschland insgesamt
  höchstens **800 W** einspeisen. Mit zwei Wechselrichtern ist das schnell
  überschritten – darüber sind Anmeldung beim Netzbetreiber und eine
  Elektrofachkraft nötig.

---

## Wenn es nicht klappt

- Im Router prüfen, ob 2,4 GHz aktiv ist; bei kombiniertem Netz ggf.
  vorübergehend ein eigenes 2,4-GHz-Netz anlegen.
- Sonderzeichen im WLAN-Passwort können Probleme machen.
- DTU näher an den Router stellen oder einen WLAN-Repeater nutzen.
- Zurücksetzen: Reset-Taste der DTU ca. 10 Sekunden gedrückt halten.
