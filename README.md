# Nextcloud: Freigaben und Berechtigungen

Dokumentation eines Nextcloud-Einzelprojekts. Nextcloud läuft als Snap auf Ubuntu 24.04 in WSL2 und wird lokal im Browser aufgerufen.

**Autor:** Mohammadreza Tavassoli

## Leitfrage und Ziel

**Leitfrage:** Wie kann Nextcloud Dokumente für verschiedene Benutzer freigeben, und wie unterscheiden sich diese Freigaberechte von Linux-Dateirechten?

**Ziel:** Ein Testkonto anlegen, einen Ordner mit unterschiedlichen Rechten teilen und das tatsächliche Verhalten des Kontos prüfen.

## Umgebung

| Bestandteil | Verwendete Umgebung |
|---|---|
| Betriebssystem | Windows-PC mit Ubuntu 24.04.5 LTS in WSL2 |
| Nextcloud | Nextcloud Snap, Version 35.0.4 (Snap-Revision 55266) |
| Dienste | Apache, PHP-FPM, MySQL und Redis werden vom Snap verwaltet |
| Zugriff | Webbrowser lokal auf demselben PC über `https://localhost` |
| Konten | Nextcloud-Administratorkonto und ein normales Testkonto (`pooya`) |

Der Versuch bleibt lokal. Es werden nur Testdateien verwendet. Passwörter werden weder in Screenshots noch im Protokoll festgehalten.

## Installation prüfen

### Installierter Snap

```bash
snap list nextcloud
```

<img width="875" height="111" alt="image" src="https://github.com/user-attachments/assets/90bf71b1-e67a-4591-89ff-96acdffc54de" />


Auf dem Screenshot ist im Terminal (Benutzer `pooya`, Rechner `Pooya`) eine Zeile zu sehen:

- Name: `nextcloud`
- Version: `35.0.4snap3`
- Revision: `55266`
- Tracking: `latest/stable`
- Publisher: `nextcloud` (mit Häkchen)

### Dienste des Snaps

```bash
snap services nextcloud
```
<img width="645" height="631" alt="image" src="https://github.com/user-attachments/assets/168dffa6-fa37-4056-8fc1-4bc9f6769066" />



Auf dem Screenshot sind acht Dienste aufgelistet. Alle haben den Startup-Status `enabled`:

| Dienst | Aktueller Status | Hinweis |
|---|---|---|
| `nextcloud.apache` | active | – |
| `nextcloud.logrotate` | inactive | timer-activated |
| `nextcloud.mysql` | active | – |
| `nextcloud.nextcloud-cron` | active | – |
| `nextcloud.nextcloud-fixer` | inactive | – |
| `nextcloud.php-fpm` | active | – |
| `nextcloud.redis-server` | active | – |
| `nextcloud.renew-certs` | active | – |

Falls `nextcloud.apache` nicht aktiv ist, startet dieser Befehl den Dienst:

```bash
sudo snap start nextcloud.apache
```
<img width="875" height="285" alt="image" src="https://github.com/user-attachments/assets/9058f4e3-e81b-4a3a-be78-96c89acfe9be" />

### Weboberfläche

![Uploading image.png…]()


Der Screenshot zeigt den Willkommensdialog von Nextcloud im dunklen Design. Oben stehen das Nextcloud-Logo und die Überschrift „Eine Kollaborationsplattform, mit der du die Kontrolle behältst“. Darunter sind vier Punkte aufgelistet: Datenschutz, Produktivität, Interoperabilität und Gemeinschaft. Unten steht der Hinweis „Diese Nextcloud ist auf Version 35.0.4“. Zwei Schaltflächen sind sichtbar: „Was ist neu?“ und „Nextcloud auf all deinen Geräten“.

## Funktionsweise und Netzwerkbezug

Nextcloud stellt Dateien über eine Weboberfläche und über Datei-Schnittstellen bereit. Im Snap sind Webserver und Datenbank vorkonfiguriert. Deshalb erscheint bei dieser Installation kein Formular, in dem eine externe Datenbank eingerichtet werden muss.

| OSI-Ebene (vereinfacht) | Bezug zum Versuch |
|---|---|
| Layer 7 – Anwendung | HTTPS-Weboberfläche; WebDAV kann für Dateioperationen verwendet werden. |
| TLS zwischen Anwendung und Transport | Verschlüsselt die HTTPS-Verbindung. Das lokale selbstsignierte Zertifikat kann eine Browserwarnung auslösen. |
| Layer 4 – Transport | TCP transportiert die Verbindung. |
| Layer 3 – Vermittlung | IP adressiert den Rechner. |
| Layer 2 – Sicherung | WLAN oder Ethernet überträgt Frames im lokalen Netz. |

Die Zuordnung von TLS zu einer einzelnen OSI-Schicht ist eine vereinfachte Darstellung. In realen Internetprotokollen passt die Zuordnung nicht immer exakt.

## Protokolle und RFCs

- **HTTP:** RFC 9110 beschreibt die Semantik von HTTP-Anfragen und -Antworten.
- **WebDAV:** RFC 4918 erweitert HTTP um Funktionen zur Verwaltung von Dateien und Ordnern.
- **HTTPS:** HTTP wird mit TLS verschlüsselt. Für den lokalen Versuch wird ein selbstsigniertes Zertifikat genutzt. Es ist nicht öffentlich von einer Zertifizierungsstelle bestätigt.

## Snap und manuelle Installation

| Snap (dieser Versuch) | Manuelle Installation |
|---|---|
| Nextcloud wird als verwaltetes Paket installiert, die zugehörigen Dienste sind vorkonfiguriert. | Nextcloud, Apache, PHP und MariaDB werden einzeln installiert und konfiguriert. |
| Einfacher Aufbau für den Vergleich von Benutzer- und Freigaberechten. | Mehr Kontrolle und mehr Konfigurationsarbeit. |

## Konten und Rechte

| Bereich | Wofür er gilt |
|---|---|
| Linux-Benutzer | Anmeldung und Rechte auf Ubuntu, zum Beispiel Terminalzugriff. |
| Nextcloud-Benutzer | Anmeldung in der Nextcloud-Webanwendung. Wird in der Nextcloud-Benutzerverwaltung angelegt. |
| Nextcloud-Freigabe | Legt fest, was ein Nextcloud-Benutzer mit einem geteilten Ordner darf, zum Beispiel Lesen oder Bearbeiten. |
| Linux-Dateirechte | Schützen die Serverdateien. |

Hinweise:

- Nextcloud-Benutzer werden in Nextcloud angelegt, nicht mit `useradd`.
- Der interne Snap-Datenordner wird nicht manuell mit `chown` oder `chmod` verändert.
- Die interne Snap-Datenbank wird von Nextcloud verwaltet. Eigene SQL-Benutzer oder `GRANT`-Befehle sind für dieses Projekt nicht nötig.

## Versuch: Ordnerfreigabe mit Lese- und Bearbeitungsrechten

**Status:** Der Versuch ist geplant. Screenshots und Beobachtungen werden nach der Durchführung ergänzt.

### Ablauf

1. Als Administrator bei Nextcloud anmelden. Falls das Admin-Passwort unbekannt ist, lässt es sich im Ubuntu-Terminal zurücksetzen: `sudo nextcloud.occ user:resetpassword admin`
2. Unter Profilbild → Benutzer ein normales Testkonto `pooya` anlegen. Es benötigt keine Linux- oder sudo-Rechte.
3. Unter Dateien einen Ordner `Projekt` und darin eine harmlose Beispieldatei (`beispiel.txt`) erstellen.
4. Den Ordner `Projekt` mit `pooya` teilen und zunächst nur Lesezugriff erlauben.
5. Abmelden und mit `pooya` anmelden. Prüfen: Ordner und Datei öffnen, Bearbeiten und Hochladen versuchen.
6. Als Administrator wieder anmelden, für `pooya` die Bearbeitung erlauben und speichern.
7. Erneut als `pooya` anmelden. Prüfen, ob die Datei jetzt bearbeitet oder eine neue Datei hochgeladen werden kann.
8. Ergebnisse und Screenshots dokumentieren, ohne Passwörter.

### Erwartung und Ergebnis

| Test | Erwartung | Beobachtung |
|---|---|---|
| `pooya`, nur Lesen | Datei ansehen möglich, Bearbeiten und Hochladen nicht möglich. | noch nicht dokumentiert |
| `pooya`, Bearbeiten erlaubt | Datei bearbeiten oder neue Datei hochladen möglich. | noch nicht dokumentiert |
| Admin | Benutzer und Freigabe verwalten möglich. | noch nicht dokumentiert |

## Nützliche Befehle

| Befehl | Bedeutung |
|---|---|
| `sudo snap install nextcloud` | Installiert den Nextcloud-Snap. |
| `snap list nextcloud` | Prüft, ob der Snap installiert ist. |
| `snap services nextcloud` | Zeigt den Zustand der Snap-Dienste. |
| `sudo nextcloud.occ user:list` | Listet die Nextcloud-Konten auf. |
| `sudo nextcloud.mysql-client` | Öffnet den internen Datenbank-Client. |

## Quellen

- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 4918 – WebDAV](https://www.rfc-editor.org/rfc/rfc4918.html)
- [Nextcloud Snap – enthaltene Kommandozeilenwerkzeuge](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Included-CLI-utilities)
- [Nextcloud Snap – Standardpfade](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Default-path)
