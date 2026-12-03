# Wochenbericht 10.09.26

1. Ich habe heute nach einem Video, das sich unserer Diplomarbeit eignet gesucht, gefunden und angesehen. 
2. Den Link zum Video habe ich dem Profesoor Wörndl über Outlook gesendet. 
3. Nichtsdestotrotz sende ich ihn hier auch einmal rein. 
4. https://www.youtube.com/watch?v=x7xpsx6dfj8

# Wochenbericht – 17.09.2026

Heute habe ich mich über das **ABA-Portal** mit **ID Austria** angemeldet und weitere Details zu meiner Diplomarbeit ergänzt.

Dabei habe ich folgende Punkte ausgearbeitet bzw. eingetragen:

1. **Themenstellung**

   * Linux-Server aufsetzen
   * Funkhardware integrieren
   * Mikrocontroller programmieren

2. **Ausgangslage**

   * Beschreibung der aktuellen Situation und der technischen Voraussetzungen des Projekts.

3. **Untersuchungsanliegen der individuellen Themenstellungen**

   * Festlegung der Fragestellungen und technischen Bereiche, die im Rahmen meiner individuellen Aufgaben untersucht werden.

4. **Zielsetzung**

   * Definition der Ziele, die mit der Diplomarbeit erreicht werden sollen.

5. **Geplantes Ergebnis der individuellen Themenstellungen**

   * Beschreibung der erwarteten Ergebnisse meiner technischen Aufgabenbereiche.

6. **Meilensteine**

   * Festlegung von insgesamt **fünf Meilensteinen** für die Planung und Umsetzung der Diplomarbeit.
  
# Wochenbericht - 24.09.2026

## Tätigkeiten

1. Ich habe nach einem geeigneten Rechner gesucht, der als Linux-Server für unsere Diplomarbeit verwendet werden kann.
2. Anschließend habe ich den Rechner mit Strom versorgt und an einen alten Monitor angeschlossen.
3. Danach habe ich die Ubuntu-ISO-Datei heruntergeladen und auf einen USB-Stick geflasht, um ein bootfähiges Installationsmedium zu erstellen.
4. Abschließend habe ich den vorbereiteten USB-Stick in den Rechner gesteckt, um die Installation von Ubuntu vorzubereiten.

## Ergebnis

Der Rechner wurde angeschlossen und der bootfähige USB-Stick erfolgreich vorbereitet. Damit sind die Voraussetzungen für die Installation von Ubuntu geschaffen.

## Nächste Schritte

- Ubuntu auf dem Rechner installieren.
- Die grundlegende Konfiguration des Linux-Servers durchführen.
- Die Netzwerkverbindung einrichten.
  
# Wochenbericht – 08.10.2026

## Ubuntu Desktop und Ubuntu Server

Heute habe ich Ubuntu Desktop erfolgreich auf dem Linux-Rechner installiert und die Internetverbindung über Firefox getestet.

Anschließend habe ich festgestellt, dass Ubuntu Server ohne grafische Oberfläche (Headless) für unsere Diplomarbeit besser geeignet ist.

Deshalb habe ich die Ubuntu-Server-ISO heruntergeladen und mit **Rufus** erneut auf den USB-Stick geflasht. Dafür habe ich in Rufus den USB-Stick und die ISO-Datei ausgewählt und den Flash-Vorgang gestartet.

Danach habe ich den Linux-Rechner erneut vom USB-Stick gebootet, die notwendigen Einstellungen wie Sprache, Tastatur, Netzwerk und Installationsart vorgenommen und mit der **Installation von Ubuntu Server** begonnen.

# Wochenbericht – 15.10.2026

## Ubuntu Server einrichten und Home Assistant vorbereiten

Heute habe ich mich mit der Installation und Konfiguration vom Ubuntu Server (headless) beschäftigt.

Zuerst habe ich den Rechner über den geflashten USB-Stick gestartet und die Installation von Ubuntu Server ohne grafische Benutzeroberfläche (Headless) begonnen. Dabei habe ich die notwenidgen Einstellungen vorgenommen.

- Deutsche Sprache und Tastaturbelegung ausgewählt.
- Die normale Ubuntu-Server-Installation ausgewählt.
- Die LAN-Netzwerkverbindung überprüft und eine IP-Adresse über DHCP erhalten.
- Die Proxy-Einstellungen und Ubuntu-Paketquellen überprüft.
- Die interne BIWIN SSD mit ungefähr 15 GB als Installationslaufwerk ausgewählt und die Partitionierung konfiguriert.
- Ein Benutzerkonto für die spätere Anmeldung eingerichtet.
- Installation des OpenSSH-Servers ausgewählt, damit der Rechner später über das Netzwerk verwaltet werden kann.
- Auf zusätzliche Softwarepakete verzichtet, um Speicherplatz zu sparen.

Während der Installation trat ein Fehler auf, nach Nachfrage hat mich der Professor Wörndl unterstützt und wir  haben den Fehler beseitigt und somit den Server fertiggestellt.
Danach habe ich den Professor Zatl danach gefragt, die DHCP Adresse zu fixieren, was auch geklappt hat.

Anschließend habe ich mich über die Installation von **Home Assistant auf Ubuntu Server** informiert. Dabei habe ich die verschiedenen Installationsmethoden untersucht und erfahren, dass Home Assistant als Docker-Container betrieben werden kann, ohne ein eigenes Betriebssystem oder eine virtuelle Maschine installieren zu müssen.

## Ergebnis und nächste Schritte

Ich möchte Home Assistant auf Ubuntu Server installieren und über die Weboberfläche aufrufen. Langfristig soll der Server für die Kommunikation mit dem ESP32-C6 über Thread verwendet werden.

# Wochenbericht – 22.10.2026

## 1. Docker-Installation und Einrichtung
- Die offizielle **Docker-Paketquelle** erfolgreich auf dem Ubuntu Server eingerichtet.
- **Docker Engine** und **Docker Compose** installiert.
- Mit `sudo apt update` die Paketlisten aktualisiert.
- Die Funktionalität von Docker überprüft.

## 2. SSH-Verbindung und Linux-Grundlagen
- Über **Secure Shell (SSH)** von einem Windows-PC auf den Ubuntu Server zugegriffen.
- Verbindung mit folgendem Befehl hergestellt:
  ```bash
  ssh smart@172.24.2.126
  ```
- Meine Kenntnisse über **Linux-Terminalbefehle** durch praktische Aufgaben vertieft.

## 3. Git und GitHub-Repository
- Die Software **Git** installiert.
- Das offizielle **Home-Assistant-Repository** von GitHub auf den Ubuntu Server geklont:
  ```bash
  git clone --depth 1 https://github.com/home-assistant/core.git
  ```
- Dabei einen *Shallow Clone* verwendet, um nur den aktuellen Stand des Repositories herunterzuladen und Speicherplatz zu sparen.

## 4. Home-Assistant-Installation und Konfiguration
- Die Verzeichnisse `homeassistant` und `homeassistant/config` erstellt, um die Konfigurationsdateien von Home Assistant zu speichern.
- Die Datei `compose.yaml` angelegt und darin den **Home-Assistant-Docker-Container** konfiguriert.

## 5. Zugriff auf die Home-Assistant-Weboberfläche
- Den Aufruf der Home-Assistant-Weboberfläche über folgende Adresse vorbereitet und getestet:
  ```text
  http://172.24.2.126:8123
  ```
- **172.24.2.126:** IP-Adresse des Ubuntu Servers im lokalen Netzwerk.
- **8123:** Standardmäßiger TCP-Port, über den die Home-Assistant-Weboberfläche erreichbar ist.

## Ergebnis
Die Docker-Umgebung wurde eingerichtet, das offizielle Home-Assistant-Repository erfolgreich geklont und die Konfiguration des Home-Assistant-Containers vorbereitet. Die erfolgreiche Erreichbarkeit der Weboberfläche muss noch abschließend überprüft werden.

# Wochenbericht – 05.11.2026

- Mit der **Home-Assistant-Umgebung** beschäftigt (Entities, Events, Integrationen usw.)
- ESP32-C6 als Zigbee-USB-Stick mit dem Headless-Ubuntu-Server verbunden
- **Docker-Container** für Mosquitto und Zigbee2MQTT erstellt und gestartet
- **Mosquitto MQTT-Broker** installiert und konfiguriert
- **Zigbee2MQTT** eingerichtet und mit dem ESP32-C6 verbunden
- MQTT-Verbindung zwischen Zigbee2MQTT und Mosquitto konfiguriert und getestet
- Fehler bei der MQTT-Authentifizierung untersucht
- Integration von Zigbee2MQTT in Home Assistant vorbereitet


# Wochenbericht – 12.11.2026

- **Mosquitto:** Probleme mit lokalem Zugriff und Portbelegung analysiert und Konfiguration angepasst.
- **Docker:** Container versehentlich gestoppt und anschließend neu gestartet.
- **Zigbee2MQTT:** Probleme bei der Container-Erstellung und Namenskonflikte behoben.
- **Fehlersuche:** USB-Geräte überprüft und Docker-Logs zur Fehleranalyse verwendet.



# Wochenbericht - 26.11.2026

- Ich habe auf meinem Handy HA installiert und die LED damit gesteuert.

# Wochenbericht - 3.12.2026
-Passende Zigbee-Firmware für den XIAO ESP32-C6 gesucht, heruntergeladen und geflasht.

-Arduino IDE eingerichtet und die notwendigen Board-Einstellungen vorgenommen.

-Einen Programmcode für einen Zigbee-Taster zur Ein- und Ausschaltung einer Lampe erstellt.

-Aufgetretene Kompilierungsfehler behoben und den Code erfolgreich auf den Mikrocontroller hochgeladen.

-Über den Serial Monitor die Funktion der Firmware überprüft.

-Über einen SSH-Tunnel auf die Zigbee2MQTT-Weboberfläche zugegriffen.

-Versucht, den ESP32-C6 mit dem bestehenden Zigbee-Gateway zu koppeln. Die Verbindung konnte noch nicht erfolgreich hergestellt werden.
