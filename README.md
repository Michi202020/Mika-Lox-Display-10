# Mika-Lox Display 10

🇩🇪 Deutsch · 🇬🇧 [English version](README.en.md)

**Das 10,1"-Wanddisplay für Loxone.** Firmware für das Elecrow CrowPanel Advanced 10.1" (ESP32-P4), Platine V1.2 oder V1.3: bedienen wie in der Loxone-App, direkt verbunden mit Ihrem Miniserver. 10 Tage kostenlos testen.

<p align="center">
  <a href="https://michi202020.github.io/Mika-Lox-Display-10/">
    <img src="docs/img/uebersicht.jpg" alt="Mika-Lox Display 10: das Display mit Zigbee-Modul und PoE-Adapter zum Einstecken, Mikrofon, Lautsprecher und WLAN eingebaut" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://michi202020.github.io/Mika-Lox-Display-10/"><b>🌐 Zur Webseite mit allen Funktionen und Bildern</b></a>
  &nbsp;·&nbsp;
  <a href="https://michi202020.github.io/Mika-Lox-Display-10/#installieren"><b>⚡ Direkt aus dem Browser installieren</b></a>
</p>

---

## Inhalt

1. [Was das Display kann](#was-das-display-kann)
2. [Was Sie brauchen](#was-sie-brauchen)
3. [Firmware aufspielen](#firmware-aufspielen)
4. [Einrichtung am Display](#einrichtung-am-display)
5. [Bedienung](#bedienung)
6. [UniFi Kameras](#unifi-kameras)
7. [Zigbee (mit Zusatzmodul)](#zigbee-mit-zusatzmodul)
8. [Grundriss](#grundriss)
9. [Lizenz und 10 Tage Demo](#lizenz-und-10-tage-demo)
10. [Updates](#updates)
11. [Crash-Report](#crash-report)
12. [Hilfe bei Problemen](#hilfe-bei-problemen)
13. [Privates Projekt](#privates-projekt)

---

## Was das Display kann

- **Bedienung wie die Loxone-App:** Favoriten, Räume, Kategorien und Menü in der Leiste links. Kacheln mit denselben Statustexten wie im Loxone-Webinterface, Live-Werte in Echtzeit.
- **Licht:** Lichtsteuerung mit Stimmungen, Lichtkreisen, Dimmern und Farbwähler, Stimmungen bearbeiten, Zentrale Lichtsteuerung.
- **Raumklima:** Intelligente Raumregelung mit Zeitplan und Schaltzeiten als Wochenkalender, alter Raumregler, Klimaanlage, Klima-Zentrale.
- **Beschattung und Zutritt:** Jalousie, Rollladen, Raffstore, Tor, Alarmanlage, Tracker.
- **Energie:** Energiefluss-Monitor, Energiemanager, Wallbox, Zähler und Statistiken.
- **Musik:** Audiozonen mit Favoriten, Playlists, Radio, Spotify, Bibliothek, Eingängen, Gruppen und Durchsagen.
- **Intercom mit Gegensprechen:** Loxone Intercom (Gen. 2) mit Live-Bild, Gong am Display und Sprechen über das eingebaute Mikrofon und den Lautsprecher.
- **Kameras:** Kameras einer UniFi-Protect-Anlage, dazu das Bild Ihrer Loxone Intercom als Kachel und im Grundriss.
- **Grundriss:** eigenes Bild je Etage mit den Loxone-Bausteinen darauf, Editor als Webseite im Display.
- **Zigbee:** mit dem Funkmodul ESP32-H2 wird das Display zur Zigbee-Zentrale und verbindet Zigbee-Geräte mit Loxone.
- **Netzwerk per WLAN oder Kabel:** mit einem PoE-Adapter an USB kommen Netzwerk und Strom über ein Kabel.
- **Mikrofon und Lautsprecher eingebaut:** für das Gegensprechen mit der Loxone Intercom, den Gong und den Ton der UniFi-Kameras.
- **Updates über das Netz**, **Deutsch und Englisch**, Lizenz mit **10 Tagen Demo**.

| | | |
|---|---|---|
| ![Räume](docs/img/raeume.png) | ![Licht](docs/img/licht.png) | ![Raumklima](docs/img/raumklima.png) |
| ![Energiefluss](docs/img/energiefluss.png) | ![Musik](docs/img/musik.png) | ![Grundriss](docs/img/grundriss-eg.jpg) |
| ![UniFi Kameras](docs/img/unifi-4-uebersicht.jpg) | ![Zigbee-Netz](docs/img/zigbee-karte.png) | ![Heizungsschema](docs/img/grundriss-vorf-heizung.jpg) |

Alle Bilder stammen aus der Firmware selbst, mit einem ausgedachten Musterhaus. Mehr Bilder auf der [Webseite](https://michi202020.github.io/Mika-Lox-Display-10/#galerie).

---

## Was Sie brauchen

- **Elecrow CrowPanel Advanced 10.1" ESP32-P4** (1024 × 600, Touch). Erhältlich bei [Elecrow](https://www.elecrow.com/crowpanel-advanced-10-1inch-esp32-p4-hmi-ai-display-1024x600-ips-touch-screen-wifi-6.html). **Platine V1.2 oder V1.3**, beide sind gleich aufgebaut, die Version ist auf der Platine aufgedruckt. Andere Displays und eine spätere Platine V2 werden nicht unterstützt.
- Ein **USB-Datenkabel** (ein reines Ladekabel funktioniert nicht).
- Einen **PC oder Mac mit Google Chrome oder Microsoft Edge**. Safari funktioniert nicht.
- Einen **Loxone Miniserver** im selben Netz. Tipp: Legen Sie in Loxone Config einen eigenen Benutzer für das Display an, zum Beispiel „Display“. **Wichtig:** Geben Sie diesem Benutzer in Loxone Config unter Benutzerrechte das Recht **FTP**. Damit lädt das Display die Icons (Symbole) vom Miniserver. Ohne FTP-Recht fehlen die Symbole.
- Im Betrieb ein **Netzteil mit 5 V und 2 A** (das Display braucht bis zu 10 W), oder Strom über PoE (siehe unten).
- Nur für Zigbee: das Elecrow **Wireless Module (ESP32-H2)**, erhältlich bei [Elecrow](https://www.elecrow.com/wireless-module-for-crowpanel-advanced-series.html). Dort die Version ESP32-H2 wählen, oder das Modul gleich beim Display als Zubehör mitbestellen.
- Nur für Netzwerkkabel: ein **PoE-Adapter von USB-C auf RJ45** und ein Switch mit PoE.

### Netzwerkkabel mit PoE

Statt WLAN kann das Display auch per Netzwerkkabel ins Netz. Dafür kommt ein PoE-Adapter (USB-C auf RJ45) an die Buchse **„USB 2.0“** auf der Rückseite des Displays. Unterstützt wird nur dieser getestete Adapter: **InLine® USB-C zu RJ45 PoE-Adapter, mit Überspannungsschutz**, Artikelnummer **33380J** (EAN 4043718341030, 10 W, 10/100 Mbit, PoE nach 802.3af, Hersteller INTOS Electronic AG). [Beim Hersteller ansehen](https://www.inline-info.com/InLine-USB-C-zu-RJ45-PoE-Adapter-mit-UEberspannungsschutz) · [Bei Kaufland kaufen](https://www.kaufland.de/product/544909484/) · [Bei Google suchen](https://www.google.com/search?q=InLine+33380J). Andere Adapter werden nicht unterstützt. Er holt den Strom aus dem Netzwerkkabel (von einem PoE-Switch oder PoE-Injektor) und versorgt das Display gleich mit, ein Netzteil ist dann nicht nötig.

- Einstecken genügt, auch im laufenden Betrieb. Kein Neustart, keine Einstellung: Der Router vergibt die Adresse, sie steht unter **Menü › Netzwerk**.
- Mit Kabel ist das WLAN immer aus. Wird das Kabel abgezogen, geht das Display nach einigen Sekunden von selbst wieder ins gespeicherte WLAN.
- Updates, Lizenz, Crash-Report, Grundriss-Editor und die Einrichtung funktionieren auch nur mit Kabel.
- In der Einrichtung zeigt Schritt 2 dann „Per Kabel verbunden“ mit der IP-Adresse. WLAN wird nicht gebraucht, einfach **Weiter**.
- Feste IP-Adressen für Kabel und WLAN stellen Sie unter **Menü › Netzwerk › IP-Einstellungen** ein, oder gleich in der Einrichtung mit dem Knopf **IP-Einstellungen**.

| | |
|---|---|
| ![Einrichtung per Kabel](docs/img/setup-2-wlan.png) | ![IP-Einstellungen](docs/img/ip-einstellungen.png) |

> **Wichtig:** Die Buchse „USB 2.0“ gibt selbst keinen Strom ab. Ein einfacher USB-Netzwerkadapter ohne PoE funktioniert dort deshalb nicht. Auch zum ersten Aufspielen kommt das USB-Kabel in „USB 2.0“, die Buchse „UART0“ bleibt frei.
>
> **Strom ist knapp:** PoE nach 802.3af liefert über den Adapter bis 10 W, das Display braucht bei voller Helligkeit 8 bis 10 W.

### Gehäuse aus dem 3D-Drucker

![Wandrahmen für das Display](docs/img/gehaeuse-explosion.jpg)

Für die Wand gibt es einen passenden schwarzen Rahmen mit Platz für PoE-Adapter, Zigbee-Modul und zwei Lautsprecher. Das Mikrofon hat eine Bohrung nach vorne, der Ein- und Ausschalter ist außen an der linken Seite bedienbar. Animation, Bilder und Einbauanleitung stehen auf der [Webseite](https://michi202020.github.io/Mika-Lox-Display-10/#gehaeuse). Die Druckdateien (STL) folgen in Kürze.

> **Wichtig:** Zwischen Display und PoE-Adapter muss ein **seitlich abgewinkelter USB-C-Winkelstecker** (Stecker auf Buchse). Mit geradem Stecker passt es nicht ins Gehäuse. [Beispiel bei BerryBase](https://www.berrybase.de/usb-c-900-winkeladapter-40-gbps-bidirektionale-datenuebertragung-vertikal-links-rechts) (Ausführung „vertikal, links/rechts“, Art.-Nr. 14-05036), passende Bauform, nicht getestet, seitlich höchstens 13 mm.

![Winkelstecker im Gehäuse](docs/img/gehaeuse-winkel.jpg)

---

## Firmware aufspielen

Das geht direkt im Browser über die [Installer-Seite](https://michi202020.github.io/Mika-Lox-Display-10/#installieren). Welche Datei auf welche Adresse kommt, ist dort schon hinterlegt.

### 1. Display anschließen

1. Das USB-Datenkabel in die Buchse **„USB 2.0“** des Displays stecken, nicht in „UART0“, und mit dem PC oder Mac verbinden.
2. Den Schalter **POWER** am Display einschalten.
3. Die Taste **BOOT** gedrückt halten, dabei ganz kurz **RST** (Reset) drücken und BOOT **erst danach** loslassen. Das ist beim ersten Aufspielen immer nötig.
4. Andere Programme schließen, die gerade auf den Anschluss zugreifen (zum Beispiel Arduino IDE oder ein serieller Monitor).

![Anschlüsse und Tasten auf der Rückseite](docs/img/aufspielen-anschluesse.jpg)

1 = Buchse „USB 2.0“ (hier kommt das Kabel hinein) · 2 = Taste BOOT · 3 = Taste RST · 4 = Buchse „UART0“ (bleibt frei)

### 2. Installieren

1. Die [Installer-Seite](https://michi202020.github.io/Mika-Lox-Display-10/#installieren) in Chrome oder Edge öffnen. Am Mac nicht Safari nehmen, das funktioniert nicht.
2. Auf **Installieren** klicken.
3. Im Fenster den Eintrag des Displays wählen. Am Mac heißt er **„ESP32-P4“**, unter Windows steht die COM-Nummer dahinter, zum Beispiel **„ESP32-P4 (COM8)“**. Fehlt der Eintrag, BOOT und RST wie oben noch einmal drücken. Sind mehrere Einträge zu sehen: Display kurz abziehen, wieder anstecken, BOOT und RST wie oben drücken und den neu erschienenen Eintrag nehmen.
4. Auf **Verbinden** klicken. Danach fragt der Installer, ob das Gerät gelöscht werden soll: Den Haken bei **„Erase device“** setzen und die Installation bestätigen.
5. Warten, bis der Vorgang fertig ist (etwa 2 bis 3 Minuten). Das Kabel in dieser Zeit nicht abziehen und den Browser nicht schließen.
6. Das Display startet danach neu und zeigt die Sprachauswahl. Falls nicht: einmal kurz **RST** drücken oder das Display kurz vom Strom trennen.

> **Wichtig:** Das Aufspielen per USB ist für die erste Installation gedacht. Dabei gehen WLAN und IP-Einstellungen, Anmeldung am Miniserver und eine schon eingegebene Lizenz verloren. Neue Versionen installieren Sie später am Display unter **Menü › Updates**, dort bleibt alles erhalten.

### Alternative: von Hand aufspielen

Wer lieber ein eigenes Werkzeug nimmt (zum Beispiel esptool oder das Flash Download Tool von Espressif): Die Datei `Mika-Lox-Display-10-komplett.bin` aus den [Releases](https://github.com/Michi202020/Mika-Lox-Display-10/releases) auf Adresse **`0x0`** schreiben, Chip **ESP32-P4**. Auch hier das Kabel in „USB 2.0“ stecken und vorher BOOT und RST wie oben drücken.

```
esptool --chip esp32p4 write-flash 0x0 Mika-Lox-Display-10-komplett.bin
```

Die Datei `Mika-Lox-Display-10.bin` ist nur für Updates über das Netz (WLAN oder Kabel) gedacht und nicht zum Aufspielen per USB.

---

## Einrichtung am Display

Nach dem ersten Start führt ein Assistent in 9 Schritten durch die Einrichtung.

| Schritt | Was passiert |
|---|---|
| 1. Sprache | Englisch ist Standard. Ein Tipp auf „Deutsch“ stellt sofort um. |
| 2. WLAN | Netz wählen und Passwort eingeben. Das Display muss im selben Netz sein wie der Miniserver. Steckt ein Netzwerkkabel (PoE-Adapter), steht hier „Per Kabel verbunden“, dann einfach **Weiter**. |
| 3. Miniserver | Das Display sucht den Miniserver im Netz selbst. Wird er nicht gefunden: „Manuell eingeben“. |
| 4. Anmelden | Mit dem Loxone-Benutzer anmelden und dem Display einen Namen geben (zum Beispiel „Wohnzimmer“). |
| 5. Uhrzeit | Die Uhrzeit kommt vom Miniserver, Internet ist dafür nicht nötig. |
| 6. Lizenz | **10 Tage testen** startet die Demo. Wer schon eine Lizenz hat, schaltet hier gleich frei. |
| 7. Strukturdatei | Räume, Kategorien und Bausteine werden vom Miniserver geladen. |
| 8. Icons | Die Icons kommen als ZIP-Datei vom Miniserver (FTP). Dafür das Passwort noch einmal eingeben. |
| 9. Fertig | Zusammenfassung, dann „Los geht's“. |

| | |
|---|---|
| ![Sprache](docs/img/setup-1-sprache-en.png) | ![WLAN](docs/img/setup-2-wlan.png) |
| ![Miniserver](docs/img/setup-3-miniserver.png) | ![Fertig](docs/img/setup-9-fertig.png) |

**Im Netzwerk finden:** Im Router heißt das Display „MiKaLoxDisplay10-“ plus die WLAN-MAC-Adresse (12 Zeichen, z. B. `MiKaLoxDisplay10-a1b2c3d4e5f6`). So unterscheiden Sie auch mehrere Displays. Am Display steht der Name unter **Menü › Netzwerk › Name im Netzwerk**, dort auch die IP-Adresse.

Die ganze Einrichtung lässt sich später unter **Menü › Einrichtung öffnen** noch einmal durchgehen. Ändern Sie Ihr Projekt in Loxone Config, lädt das Display die Struktur beim nächsten Verbinden von selbst neu.

---

## Bedienung

- **Leiste links:** oben Favoriten, Räume, Kategorien und Grundriss, ganz unten das Menü.
- **Kachel antippen** öffnet die Detailseite des Bausteins. Schalter, Taster und Rollläden lassen sich direkt auf der Kachel bedienen.
- **Eine Kachel 5 Sekunden gedrückt halten** öffnet ein kleines Menü: zu den Hauptfavoriten hinzufügen, zu den Raum- bzw. Kategoriefavoriten hinzufügen oder die **Sortierung anpassen**. Beim Sortieren hat jede Zeile eine Platznummer und rechts Pfeile zum Verschieben, **OK** übernimmt. Bei Stimmungen und Lichtkreisen gibt es den Eintrag für die Hauptfavoriten. Alles gilt nur für dieses Display. Ohne eigene Favoriten zeigt das Display die Favoriten aus Loxone.
- **Menü:** in drei Bereichen.
  - *Funktionen:* UniFi Kameras, Intercom (Klingelton und Lautstärken, wenn eine Intercom da ist), Zigbee, Grundriss-Editor.
  - *Anzeige:* Startseite (Loxone-Stil oder Grundriss), Sprache, Helligkeit, Bildschirmschoner.
  - *System:* Netzwerk (Kabel und WLAN, IP-Einstellungen), Miniserver, Lizenz, Updates, Über das Gerät, Crash-Report, Einrichtung öffnen und Neustart.
- **Bildschirmschoner** (Menü › Anzeige): Nach 1 bis 60 Minuten ohne Berührung zeigt das Display eine große Uhr mit Datum, wird abgedunkelt oder schaltet den Bildschirm aus. Die Uhr springt jede Minute an eine andere Stelle, damit kein Bild stehen bleibt. Dazu eine **Nachtzeit** je Wochentag (zum Beispiel Freitag 23:00 bis 08:00 = Freitagnacht bis Samstagmorgen): Dann startet der Schoner schon nach 30 Sekunden. Die Helligkeit von Uhr und Abdunkeln stellen Sie mit einem eigenen Regler bis fast ganz dunkel ein, passend fürs Schlafzimmer. **Bildschirm aus bei Abwesenheit:** Wählen Sie einen Ein/Aus-Wert aus Loxone, zum Beispiel einen Präsenzmelder, die Alarmanlage oder einen eigenen virtuellen Eingang „jemand ist da“. Sind alle weg, geht der Bildschirm sofort aus, auch tagsüber, und kommt jemand heim, geht er von selbst wieder an. Das erste Antippen weckt nur, es bedient noch nichts. Klingelt es an der Intercom, wacht das Display von selbst auf.
- **Keine Verbindung:** Fehlen WLAN und Kabel, steht oben „Keine Netzwerkverbindung (WLAN oder Kabel)“.

| | |
|---|---|
| ![Menü oben](docs/img/unifi-1-menue.png) | ![Menü System](docs/img/menue.png) |
| ![Bildschirmschoner](docs/img/bildschirmschoner.png) | ![Nachtzeit je Wochentag](docs/img/bildschirmschoner-tage.png) |

### Einige Bausteine im Detail

- **Lichtsteuerung:** Stimmungen als Karten, die aktive ist hell. Unter „Mehr“ die Lichtkreise mit Schaltern, Dimmern (kleine Sonne −10 %, große Sonne +10 %) und Farbwähler.
- **Intelligente Raumregelung:** Ist-Temperatur, Sollwert mit − und + in 0,5°-Schritten, Zeitleiste des Tages. Ein Tipp auf die Zeitleiste öffnet die Schaltzeiten als Wochenkalender. Dort legen Sie Einträge an, ändern und löschen sie.
- **Wallbox:** Laden starten oder pausieren, Modus wählen, Einstellungen je Modus, letzter Ladevorgang und Statistiken.
- **Energiemanager:** Verbraucher mit Zustand, Reihenfolge ändern, Mindestladung und Ladeleistung des Speichers.
- **Zähler:** Leistung, Tag, Woche, Monat, Jahr und Lebensdauer, Zählerstand für einen beliebigen Tag.
- **Audiozone:** Player mit Cover und Lautstärke, Favoriten, Playlists, Radio, Spotify, Bibliothek, Eingänge, Suche, Gruppieren und Durchsage.
- **Intercom (Gen. 2):** Klingelt es, öffnet sich die Seite von selbst mit dem Foto vom Klingeln und dem Live-Bild, und das Display spielt einen Gong (10 Klingeltöne, Lautstärken im Menü). Mit **Sprechen** reden Sie über das eingebaute Mikrofon und den Lautsprecher mit der Person an der Tür, **Auflegen** beendet das Gespräch, **Mikrofon** schaltet stumm. Dazu **Ignorieren**, fertige **Antworten**, die Ausgänge der Intercom (zum Beispiel Außenlicht) und die letzten Aktivitäten mit Bild. Ehrlich gesagt: Das Live-Bild kommt nur mit etwa 2 Bildern pro Sekunde. Gegen Echo wird das Mikrofon leiser, solange draußen gesprochen wird, also abwechselnd sprechen.

  | | |
  |---|---|
  | ![Intercom: es klingelt](docs/img/intercom-klingel.jpg) | ![Intercom: Gespräch](docs/img/intercom-sprechen.jpg) |
- **Kamera der Türsteuerung:** Ausgänge, Klingelzeiten und Einstellungen. **Webseite:** zeigt die Adresse, öffnen geht nicht, denn das Display hat keinen Browser.

---

## UniFi Kameras

Mit einer UniFi-Konsole mit **UniFi Protect** im selben Netz zeigt das Display alle Kameras: Übersicht mit Standbildern, Live-Bild mit Ton und die Aufnahmen.

| | | | |
|---|---|---|---|
| ![Menü](docs/img/unifi-1-menue.png) | ![Konsole](docs/img/unifi-2-konsole.png) | ![API-Schlüssel](docs/img/unifi-3-schluessel.png) | ![Übersicht](docs/img/unifi-4-uebersicht.jpg) |

**Einrichten**
**Menü › UniFi Kameras** antippen. Ein Assistent führt in drei Schritten durch die Einrichtung:
1. **Konsole wählen:** Das Display sucht die Konsole selbst. Gibt es nur eine, ist sie schon gewählt. Findet es sie nicht, geben Sie die Adresse unter „Adresse selbst eingeben“ ein.
2. **API-Schlüssel erzeugen:** Am PC im Browser `https://<Adresse der Konsole>/protect/integrations` öffnen (das Display zeigt den Link an), **Create New API Key** anklicken, einen Namen eingeben (z. B. Display) und den Schlüssel kopieren. Er wird nur einmal angezeigt.
3. **Schlüssel eingeben:** Am einfachsten am PC die Seite `http://<IP des Displays>/unifi` öffnen (steht am Display), den Schlüssel einfügen, **An das Display senden** klicken und am Display **Übernehmen** tippen. Oder den Schlüssel direkt am Display eintippen.

**Bildqualität, ehrlich gesagt:** Der Prozessor im Display kann keine hochauflösenden Videos entschlüsseln. Das Display nimmt deshalb den kleinen Videostrom der Kamera mit **640 × 360 Bildpunkten** und bis zu etwa 20 Bildern pro Sekunde, das Bild kann kurz stocken. Aufnahmen kommen ebenfalls in 640 × 360 (Clips bis 2 Minuten). Für den schnellen Blick zur Tür reicht das gut, für Details nehmen Sie die UniFi-App. Die Kamera muss H.264 senden, „Erweiterte Kodierung“ (H.265) in Protect also aus.

**Loxone Intercom als Kamera:** Auf der Seite **Kameras** tippen Sie auf **Hinzufügen** und wählen die Intercoms aus Ihrer Loxone-Struktur. Sie erscheinen als eigene Kacheln neben den UniFi-Kameras, das geht auch ganz ohne UniFi. Im Grundriss-Editor setzen Sie mit **Kamerabild** ein Intercom-Bild frei auf den Plan, Größe wählbar. Die Bildrate stellen Sie ein (so schnell wie möglich, jede Sekunde, alle 5 oder alle 30 Sekunden). Antippen öffnet die Intercom mit Türöffner und Gegensprechen. Das Display hält dabei immer genug Rechenzeit frei, damit Bedienung und Zigbee flüssig bleiben.

**Bedienen:** Kamera antippen zeigt das Live-Bild, darunter die Lautstärke. **Aufnahmen** zeigt die letzten Ereignisse mit Art (Person, Paket, Fahrzeug, Bewegung, Tier, Klingel), Antippen spielt sie ab.

**Aufnahmen einmalig freischalten:** UniFi Protect gibt Aufnahmen nur an einen angemeldeten Benutzer heraus. Legen Sie dafür in der Konsole unter `https://<Adresse der Konsole>/network/default/admins` mit **Add New Person** einen Benutzer nur für das Display an: nur lokaler Zugriff, eigener Benutzername und eigenes Passwort, für Protect „View Only“. Diesen Benutzer geben Sie am Display unter Aufnahmen › **Konto eingeben** ein.

| | |
|---|---|
| ![Live-Bild](docs/img/unifi-live.jpg) | ![Aufnahmen](docs/img/unifi-aufnahmen.jpg) |

---

## Zigbee (mit Zusatzmodul)

Mit dem Elecrow **Wireless Module (ESP32-H2)** im Modul-Steckplatz wird das Display selbst zur Zigbee-Zentrale. Es erkennt rund 4.770 Geräte vieler Hersteller (Gerätedatenbank von Zigbee2MQTT) und verbindet jeden Wert mit einem Loxone-Baustein.

| | | |
|---|---|---|
| ![Modul gefunden](docs/img/zigbee-1-modul.png) | ![Geräte suchen](docs/img/zigbee-2-suchen.png) | ![Geräteliste](docs/img/zigbee.png) |
| ![Gerät](docs/img/zigbee-3-geraet.png) | ![Baustein wählen](docs/img/zigbee-4-baustein.png) | ![Verbunden](docs/img/zigbee-5-verbunden.png) |

![Zigbee-Netzwerkübersicht](docs/img/zigbee-karte.png)

**Einmalig: Zigbee-Modul einrichten (aus dem Browser)**

Ab Werk läuft auf dem Modul Thread statt Zigbee. Es braucht einmalig die Funk-Firmware `ot_rcp` (Espressif, ESP-IDF 5.5.6). Das geht wie beim Display direkt aus dem Browser auf der [Webseite](https://michi202020.github.io/Mika-Lox-Display-10/#zigbee-modul).

> **Wichtig:** Das Modul wird **allein** am PC eingerichtet, nicht im Display. Display ausschalten und das Modul herausziehen, bevor Sie das USB-C-Kabel an das Modul stecken. Niemals das Modul per USB anschließen, solange es im Display steckt.

1. Display ausschalten (POWER aus) und das Funkmodul aus dem Modul-Steckplatz ziehen.
2. USB-C-Datenkabel in den USB-C-Anschluss **am Modul** stecken und mit dem PC verbinden.
3. Auf der Webseite unter „Zigbee-Modul einrichten“ auf **Modul einrichten** klicken, den Eintrag „USB JTAG/serial debug unit“ wählen und das Löschen bestätigen. Nach etwa einer Minute ist es fertig.
4. Kabel abziehen, Modul in den Steckplatz des ausgeschalteten Displays stecken, Display einschalten. Unter **Menü › Zigbee** steht dann „ESP32-H2 gefunden“ und „Netz: Bereit, Kanal 15“.

Die Thread-Werksfirmware wird dabei ersetzt, das Display braucht sie nicht. Das Zigbee-Netz und die angelernten Geräte liegen im Display, nicht im Modul. Die Funk-Firmware ist das unveränderte Beispiel `ot_rcp` aus ESP-IDF 5.5.6 von Espressif (Beispielcode gemeinfrei bzw. CC0, ESP-IDF unter Apache-2.0). Von Hand geht es auch: `esptool --chip esp32h2 write-flash 0x0 Zigbee-Modul-ot_rcp.bin` (Datei unter [docs/zigbee-modul](docs/zigbee-modul)).

**Gerät anlernen:** Menü › Zigbee › **Geräte suchen**, dann das Gerät in den Anlernmodus bringen (meist Taste 5 bis 10 Sekunden halten, bis das Licht schnell blinkt).

**Mit Loxone verbinden:** Gerät antippen, Wert antippen, unter „Baustein wählen“ den passenden Loxone-Baustein wählen.

| Wert am Gerät | Passender Baustein in Loxone | Richtung |
|---|---|---|
| Messwert (Temperatur, Leistung …) | Virtueller Eingang analog oder Merker analog, min/max passend | Gerät → Loxone |
| Ja/Nein (Tür offen, Bewegung, Wasser) | Virtueller Eingang digital oder Merker digital | Gerät → Loxone |
| Ein/Aus (Steckdose, Schalter) | Schalter | beide Richtungen |
| Solltemperatur Thermostat | Intelligente Raumregelung | Loxone → Gerät |
| Taste eines Tasters | Taster, Schalter, Merker digital oder Lichtsteuerung | Gerät → Loxone |
| Rollladen Position | Analoger Baustein 0 bis 100 | beide Richtungen |
| Lampenfarbe | Farbwähler | Loxone → Gerät |

Gut zu wissen: Werte außerhalb von min/max des Loxone-Eingangs werden nicht gesendet (Voreinstellung 0 bis 100, für 230 V oder Minusgrade anpassen). Batteriegeräte schlafen meist, Änderungen kommen dort erst beim Aufwachen an. Verbindungen und Namen bleiben bei Updates erhalten.

Ehrlich gesagt: Etwa 78 % aller Werte der Gerätedatenbank wertet das Display aus, darunter die üblichen. Es fehlen vor allem Lampeneffekte und Sonderfunktionen. Einstellungen nach Zigbee-Standard (zum Beispiel „Nach Stromausfall“ bei manchen Steckdosen) werden angezeigt, aber nicht geändert. Reine Verstärker, Green-Power-Schalter und sehr alte Geräte zeigen keine oder nur Rohwerte.

---

## Grundriss

Der Grundriss ist eine zweite Ansicht neben der Loxone-Oberfläche: je Etage ein eigenes Bild mit den Loxone-Bausteinen darauf.

| | |
|---|---|
| ![Erdgeschoss](docs/img/grundriss-eg.jpg) | ![Obergeschoss](docs/img/grundriss-og.jpg) |
| ![Vorführung Heizung](docs/img/grundriss-vorf-heizung.jpg) | ![Vorführung Warmwasser](docs/img/grundriss-vorf-warmwasser.jpg) |
| ![Bedienung im Plan](docs/img/grundriss-details.jpg) | |

Die Pläne oben sind Beispiele eines ausgedachten Musterhauses. Räume leuchten, wenn das Licht an ist, in den Leitungen wandert der Fluss, solange das Wasser fließt.

**Am Display**
- **Tippen** auf ein Symbol schaltet direkt (Licht, Schalter, Taster). Bausteine ohne Schalter öffnen die Details.
- **Details** (oben rechts) oder **lange drücken** öffnet die Detailseite als Fenster über dem Grundriss.
- Wischen nach links oder rechts wechselt die Etage. Unter **Menü › Anzeige › Startseite** kann der Grundriss die Startseite werden.

**Editor im Browser**
1. Am PC oder Tablet im selben Netz `http://<IP des Displays>/plan` öffnen, oder unter **Menü › Grundriss-Editor** den QR-Code mit dem Handy scannen. Die IP steht auch unter **Menü › Netzwerk**.
2. **+ Etage** anlegen und mit **Bild ändern** ein Bild hochladen (JPG, PNG, SVG oder WebP; ein PDF bitte vorher als Bild speichern). **Füllen** oder **Ganz zeigen**, Ausschnitt mit Zoom, auf Wunsch **Dunkel (für Nacht)** oder **Abgeblendet**.
3. Bausteine von links auf den Plan ziehen. Rechts stellen Sie Symbol, Beschriftung, Wert, Regeln und Verhalten beim Tippen ein.
4. **Auf Display speichern**. Erst dann sieht das Display die Änderung.

![Grundriss-Editor](docs/img/grundriss-editor.jpg)

**Elementarten:** Symbol, Bild nach Wert, Raumfläche (leuchtet, wenn das Licht an ist), Leitung, Text oder Wert, Balken (auch mit Farbverlauf), Flamme.

- **Leitungen:** Der Fluss wandert in Zeichenrichtung, solange der Baustein an ist (zum Beispiel die Pumpe). Fluss als Punkte oder Striche, Tempo 1 bis 5 oder nach Wert (zum Beispiel Pumpendrehzahl). „Flussrichtung umkehren“ dreht ihn um.
- **Symbole:** über 30 für Heizung und Technik (Pumpe, Mischer, Ventile, Rückschlagventil, Speicher, Kessel, Wärmepumpe, Heizkörper, Fußbodenheizung, Solar und mehr), dazu 388 genormte Symbole nach ISO 10628-2, DIN 2429 und DIN 1946 (Lüftung), mit Suche auf Deutsch und Englisch. Eigene Symbole als SVG. Drehen in 90°-Schritten, Spiegeln, Linienstärke.
- **Speicher:** füllen sich farbig nach Ladezustand oder nach den Fühlern oben und unten.
- **Farbeimer:** füllt Flächen im Symbol, fest, wie das Symbol (an/aus) oder als Speicherfüllung, auf Wunsch nur sichtbar, wenn an.
- **Flamme:** für den Brenner, Farbe für Gas, Öl oder Holz, flackert, Länge auf Wunsch nach Brennerleistung.
- **Regeln:** färben Elemente nach Wert ein, wechseln das Bild, lassen sie blinken oder blenden sie aus, zum Beispiel „Temperatur unter 18° blau“. Dazu „Nur sichtbar wenn“.
- **Zeichnen:** Zoom mit dem Mausrad, Einrasten an Leitungen und Symbolen mit Hilfslinien, ein Symbol auf eine Leitung gesetzt trennt sie dort auf, Beschriftung und Wert lassen sich frei verschieben.
- **Simulation:** zeigt alles mit ausgedachten Werten, ohne Loxone zu schalten.
- **Vorführseite:** Eine Etage als Vorführseite markieren. Dann laufen dort alle Elemente ohne Baustein am Display mit festen Vorführwerten, gut zum Vorzeigen ohne echte Anlage.
- **Sicherung speichern** lädt eine Datei mit Grundriss, Bildern und eigenen Symbolen herunter, **Sicherung laden** spielt sie wieder ein, auch auf ein anderes Display.

Grenzen: bis 10 Etagen, je Etage bis 96 Elemente, je Element bis 10 Regeln. Bilder und Symbole teilen sich 5,8 MB Speicher mit der Loxone-Struktur und den Icons. Wie viel frei bleibt, hängt von der Anlage ab, auf unserem Testgerät mit echter Anlage sind es 2,6 MB. Der Editor zeigt den freien Platz an. Jedes Etagenbild wird auf 848 × 488 Pixel verkleinert und als JPG gespeichert. Viel Bewegung kostet Rechenzeit, das Display bleibt aber bedienbar. Der Editor ist ohne Anmeldung im eigenen Netz erreichbar und kann nur den Grundriss ändern.

**Vorführung in Bewegung:** eine Heizung mit Gaskessel und Mischer und ein Warmwasserspeicher mit Zirkulation.

![Vorführung: Heizung und Warmwasser im Grundriss](docs/img/grundriss-vorfuehrung.gif)

---

## Lizenz und 10 Tage Demo

Sie können das Display **10 Tage lang mit allen Funktionen** testen. Danach ist für die weitere Nutzung eine Lizenz nötig: **64 € einmalig je Display, inkl. MwSt.** **Der Verkauf startet in Kürze**, testen können Sie schon jetzt. Endet die Testzeit vor dem Verkaufsstart, bleibt die Bedienung gesperrt, bis Sie eine Lizenz kaufen können.

**Nicht wundern:** Bezahlt wird über Paddle.com, unseren Verkaufspartner. Paddle ist dabei der Verkäufer, schickt Ihnen die Rechnung und führt die Mehrwertsteuer ab. Auf Rechnung und Kontoauszug steht deshalb „Paddle“.

[Preis und Lizenz](https://michi202020.github.io/Mika-Lox-Display-10/#lizenz) · [Nutzungsbedingungen](https://michi202020.github.io/Mika-Lox-Display-10/agb/) · [Rückgabe](https://michi202020.github.io/Mika-Lox-Display-10/rueckgabe/) · [Datenschutz](https://michi202020.github.io/Mika-Lox-Display-10/datenschutz/) · [Impressum](https://michi202020.github.io/Mika-Lox-Display-10/impressum/)

![Lizenz](docs/img/lizenz.png)

1. In der Einrichtung (Schritt 6) **10 Tage testen** antippen. Die Restzeit steht unten in der Leiste. Ein Tipp darauf öffnet die Lizenzseite, sie liegt auch unter **Menü › Lizenz**.
2. Den **QR-Code mit dem Handy scannen** (das Handy muss im selben Netz sein wie das Display). Die Kaufseite öffnet sich, die Gerätenummer ist schon eingetragen. Bezahlen können Sie zum Beispiel mit PayPal oder Karte.
3. Die Lizenz kommt per **E-Mail**, automatisch und meist nach wenigen Minuten. **Bitte auch im Spam-Ordner nachsehen**, manche Anbieter wie web.de sortieren die Mail dort ein. Den Link „Jetzt freischalten“ im WLAN zuhause öffnen, fertig. Oder die Lizenzseite öffnen, den Text der Mail einfügen und **Freischalten** tippen. Der ganze Mailtext darf hinein.
4. Danach ist das Display dauerhaft freigeschaltet. Die Lizenz gilt nur für dieses eine Gerät und übersteht Neustarts und Updates.

> **Bitte die Lizenz-Mail aufheben.** Wird der Speicher des Displays komplett gelöscht (zum Beispiel durch neues Aufspielen per USB), fügen Sie dieselbe Lizenz einfach noch einmal ein.

Nach Ablauf der Demo zeigt das Display nur noch „Display freischalten“ mit QR-Code und „WLAN wechseln“. Bedienung, Zigbee-Brücke zu Loxone und Grundriss-Editor ruhen dann, Ihre Einstellungen bleiben erhalten. Den Speicher zu löschen startet keine neue Demo.

---

## Updates

![Updates](docs/img/updates.png)

1. Das Display sucht alle paar Tage selbst nach einer neuen Version. Gibt es eine, erscheint ein **blauer Punkt** am Menü und bei „Updates“.
2. **Menü › Updates** zeigt die installierte und die neue Version und was neu ist.
3. **Installieren** lädt die neue Version und startet das Display neu. Das dauert ein bis zwei Minuten. Einstellungen, Lizenz und Grundriss bleiben erhalten.
4. Gibt es nichts Neues, heißt der Knopf **Jetzt suchen**.

Von allein wird nie etwas installiert. Geht etwas schief (Netz weg, Datei beschädigt), läuft die alte Version einfach weiter. Startet eine neue Version nicht richtig, kommt die alte von selbst zurück. Bitte in den ersten 30 Sekunden nach dem Neustart den Strom nicht trennen.

---

## Crash-Report

Stürzt das Display einmal ab, zeigt es nach dem Neustart die Seite **Crash-Report**.

- **Report senden** schickt den Bericht an den Entwickler. Eine E-Mail-Adresse für Rückfragen ist freiwillig.
- **Später** schließt die Seite, der Bericht bleibt unter **Menü › Crash-Report**.
- **Verwerfen** löscht ihn.

Im Bericht stehen technische Daten und die letzten Meldungen. Passwörter, Schlüssel und Befehle an den Miniserver stehen nicht darin, Netzadressen und Gerätenamen können darin vorkommen. Der Bericht wird unverschlüsselt übertragen.

---

## Hilfe bei Problemen

**Der Installer findet das Display nicht**
1. Nur Chrome oder Edge am PC oder Mac verwenden, nicht Safari und nicht am Handy.
2. Ein anderes USB-Kabel testen. Viele Kabel können nur laden.
3. Prüfen, ob das Kabel in der Buchse **„USB 2.0“** steckt, nicht in „UART0“.
4. Einen anderen USB-Anschluss am PC nehmen und andere Programme schließen, die den Anschluss belegen.
5. **BOOT** gedrückt halten, kurz **RST** drücken, BOOT erst danach loslassen. Dann erneut auf **Installieren** klicken.

**Das Display wird beim Aufspielen schwarz oder startet immer neu**
Der USB-Anschluss am PC liefert zu wenig Strom. Zusätzlich ein Netzteil (5 V, 2 A) anschließen.

**Der Miniserver wird nicht gefunden**
Display und Miniserver müssen im selben Netz sein. Sonst „Manuell eingeben“ und die IP-Adresse des Miniservers eintragen.

**Die Icons fehlen**
Unter **Menü › Einrichtung öffnen** Schritt 8 erneut ausführen. Dafür muss FTP am Miniserver erreichbar sein (Port 21, gleiche Zugangsdaten).

---

## Privates Projekt

Mika-Lox Display 10 ist ein privat entwickeltes Projekt. Es ist kein offizielles Produkt von Loxone oder Elecrow, steht in keiner Verbindung zu diesen Firmen und umfasst keinen offiziellen Loxone-Support. Loxone ist eine Marke der Loxone Electronics GmbH.

**© 2026 Michi202020 (Mika-Lox). Alle Rechte vorbehalten.** Firmware, Bilder und Texte dieses Projekts dürfen nicht kopiert, verändert oder weiterverbreitet werden (ausgenommen die Kamerafotos von Unsplash, die ihren Fotografen gehören). Die Firmware darf auf eigenen Displays installiert und mit einer gültigen Lizenz genutzt werden.

Vom selben Entwickler gibt es auch das kleine Display [Mika Lox Control](https://github.com/Michi202020/Mika-Lox-Control) für 4"-Displays.
