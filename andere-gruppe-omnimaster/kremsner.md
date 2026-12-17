# Angriffsszenarien: OmniMaster (eigener Teil)

## Übersicht

| # | Szenario |
|---|---|
| 1 | Gültiger Spieler-Token überlastet die Statusabfrage |
| 2 | Manipulierte Startwerte werden ungeprüft übernommen |
| 3 | Aktionswerte stehen lesbar in einem Datenbankabzug |
| 4 | Viele gleichzeitige Hub-Verbindungen verbrauchen Serverressourcen |
| 5 | Fortlaufende Session-Erstellung füllt die Datenbank |

---

## 1 – Gültiger Spieler-Token überlastet die Statusabfrage

**Szenario:** Ein bereits beigetretener Spieler ruft `GET /api/sessions/current` mit seinem gültigen Token sehr häufig parallel auf. Jede erfolgreiche Anfrage lädt den Spielzustand und liefert eine Antwort mit den sichtbaren Attributen aller Spieler. Die übrigen Spieler erhalten den Zustand nur noch verzögert oder der Server beantwortet Anfragen nicht mehr zuverlässig.

**Layer of Defense:** Der Angreifer braucht einen gültigen Spieler-Token; der normale Beitritt liefert ihn. Die Authentifizierung wird nicht überwunden, sondern ordnungsgemäß passiert. Für `GET /api/sessions/current` fehlen eine Rate-Begrenzung pro Teilnehmer und eine Begrenzung gleichzeitiger Statusabfragen. Das Lobby-Rate-Limit schützt diesen Endpunkt nicht. Eine Sperre nach 20 falschen Anmeldungen passt hier nicht, weil der Token gültig ist; Geo-Fencing fehlt ebenfalls.

**Problembeschreibung:** Die Statusabfrage ist nur mit `[Authorize]` geschützt und hat kein `[EnableRateLimiting]` (`WebApi/Controllers/SessionsController.cs:29-40`). Jeder Aufruf lädt die Session einschließlich Teilnehmern und Attributen aus SQLite (`Infrastructure/Sessions/SessionStateStore.cs:15-47`), filtert die Sicht pro Rolle und erstellt die Antwort (`Application/Sessions/SessionStateService.cs:14-47`). Es gibt keine Ergebnis-Zwischenspeicherung oder Zugriffsdrosselung für diesen Pfad (`WebApi/Program.cs:61-69`). Anders als beim Szenario „2000 falsche Tokens“ ist hier die Authentifizierung erfolgreich; die Last entsteht bei der anschließenden vollständigen Statusabfrage.

**Wahrscheinlichkeit:** Medium. Ein Spieler mit Raumzugang und einem Skript braucht keine weiteren Geheimnisse; die tatsächliche Auswirkung hängt von Serverleistung und Zahl der Attribute ab.

**Konsequenzen:** Datenbank- und CPU-Last, verzögerte Statusabfragen und gegebenenfalls eingeschränkte Verfügbarkeit während der Runde. Es wird nichts gelöscht.

**Maßnahme:** Statusabfragen pro Participant-ID begrenzen und gleichzeitig laufende Abfragen pro Participant deckeln. Die Zahl der Aufrufe, Antwortzeiten und abgewiesenen Anfragen messen.

**Aktives Beobachtungsteam:** Ja. Ein starker Anstieg erfolgreicher Statusabfragen derselben Participant-ID wäre erkennbar, wenn diese Metrik erfasst wird; der GM könnte den Teilnehmer entfernen.

**Geschätzte Zeiten:**
- Identifikation: 5–30 Minuten mit Metriken, sonst Stunden
- Reaktion: 5–15 Minuten
- Reparatur bis Funktion: 15–60 Minuten durch Sperren des Teilnehmers und Stabilisieren des Dienstes
- Reparatur bis vollständiger Korrektur: 1–2 Tage

---

## 2 – Manipulierte Startwerte werden ungeprüft übernommen

**Szenario:** In einer Runde soll jeder Charakter laut Spielleitung mit höchstens 10 Lebenspunkten beginnen. Ein Spieler verändert seine Beitrittsanfrage und sendet stattdessen `Health = 9999`. Der Server speichert diesen Wert sofort als Teil seines Charakterbogens. Andere Teilnehmer sehen ihn als regulären Spielzustand. Die Anwendung sieht zwar ausdrücklich frei wählbare Startattribute vor; das Risiko entsteht, wenn die Gruppe für diese Werte verbindliche Spielregeln erwartet.

**Layer of Defense:** Der Spieler braucht den Raumcode und muss das Lobby-Rate-Limit einhalten. Er umgeht keine Typprüfung: `9999` ist ein gültiger Zahlenwert. Eine fachliche Obergrenze oder Freigabe der Startwerte durch den Game Master fehlt.

**Problembeschreibung:** Die Beitrittsanfrage enthält vom Spieler gewählte `InitialAttributes` (`Shared/DTOs/Lobby/Session/JoinSessionRequestDto.cs:3-5`). Die Validierung prüft unter anderem Anzahl, Länge und Datentyp, aber keine spielabhängigen Grenzen (`Shared/Validation/LobbyValidator.cs:16-52`, `:128-134`). `JoinAsync` übernimmt Namen und Werte unmittelbar in `PlayerAttribute` (`Application/Sessions/SessionLobbyService.cs:84-95`); der Store speichert sie beim Beitritt (`Infrastructure/Sessions/SessionLobbyStore.cs:66-75`). Eine Bestätigung durch den Game Master liegt dazwischen nicht.

**Wahrscheinlichkeit:** Medium in Runden mit festen Startregeln. Der Aufwand ist niedrig; bei bewusst völlig freien Startwerten liegt dagegen kein Regelverstoß vor.

**Konsequenzen:** Verfälschter Spielzustand und unfaire Vorteile, bis der Game Master die Werte bemerkt und korrigiert. Durch diesen Angriff selbst werden keine Daten gelöscht.

**Maßnahme:** Für Runden mit festen Regeln ein vom Game Master festgelegtes Attributschema mit zulässigen Startwerten serverseitig prüfen oder Startwerte vor ihrer Freigabe als vorläufig markieren. Dabei muss der Sandbox-Modus mit frei wählbaren Attributen weiterhin ausdrücklich wählbar sein.

**Aktives Beobachtungsteam:** Ja. Der Game Master kann ungewöhnliche Werte im Dashboard sehen und ändern. Eine automatische Regelprüfung würde die Abweichung schon vor dem Beitritt verhindern.

**Geschätzte Zeiten:**
- Identifikation: Minuten bis zur nächsten Sichtung des Charakterbogens
- Reaktion: 5–10 Minuten
- Reparatur bis Funktion: 5–15 Minuten durch Korrektur der Werte
- Reparatur bis vollständiger Korrektur: 1–3 Tage für Schema oder Freigabeschritt

---

## 3 – Aktionswerte stehen lesbar in einem Datenbankabzug

**Szenario:** Ein Angreifer erhält eine Kopie der SQLite-Datenbank oder eines Backups. Er kann die vorgeschlagenen Werte aus Spieleraktionen lesen, obwohl die eigentlichen Attributwerte verschlüsselt gespeichert werden. Das kann auch abgelehnte Aktionen betreffen.

**Layer of Defense:** Zuerst muss der Angreifer an Datenbank oder Backup gelangen. Die Anwendungsschicht zur Verschlüsselung der Attributwerte greift bei `PlayerActionRequest.ProposedValue` nicht. Zugriffsschutz auf Datenbank und Backups ist damit die verbleibende Schutzschicht.

**Problembeschreibung:** Der Datenbankkontext versieht `PlayerAttribute.Value` mit einem Verschlüsselungs-Converter (`Infrastructure/Data/GameDbContext.cs:68-72`). Für `PlayerActionRequest.ProposedValue` ist kein entsprechender Converter konfiguriert (`Infrastructure/Data/GameDbContext.cs:78-80`). Der Wert wird beim Erstellen einer Aktion gespeichert (`Application/Actions/ActionsRequestService.cs:111-124`). ADR 0003 zählt Aktionsanfragen ausdrücklich zu den sensiblen Daten (`docs/adr/0003-data-at-rest-and-in-motion-encryption.md:9-19`).

**Wahrscheinlichkeit:** Low bis Medium. Ein Datenbankabzug erfordert zusätzlichen Zugriff; ist dieser vorhanden, kostet das Auslesen kaum Aufwand.

**Konsequenzen:** Vorgeschlagene Spielwerte und möglicherweise geheime Informationen aus Aktionen werden offengelegt. Im Abzug lassen sich Aktionen über Participant-ID und Zeitpunkt zuordnen. Das Szenario löscht keine Daten.

**Maßnahme:** `ProposedValue` ebenfalls verschlüsseln und bestehende Datensätze migrieren. Backups auf vorhandene Klartextwerte prüfen und betroffene Kopien nach dem vorgesehenen Verfahren ersetzen.

**Aktives Beobachtungsteam:** Es kann auffällige Zugriffe auf Datenbankdatei oder Backups erkennen. Ohne solche Zugriffsprotokolle ist der Abfluss aus Anwendungssicht kaum sichtbar.

**Geschätzte Zeiten:**
- Identifikation: Tage oder erst beim Backup-Audit
- Reaktion: 1–4 Stunden
- Reparatur bis Funktion: etwa 1 Tag
- Reparatur bis vollständiger Korrektur einschließlich Migration und Backup-Prüfung: 2–4 Tage

---

## 4 – Viele gleichzeitige Hub-Verbindungen verbrauchen Serverressourcen

**Szenario:** Ein Angreifer tritt regulär als Spieler bei und öffnet mit seinem Spieler-Token sehr viele gleichzeitige Verbindungen zu `/hubs/game`. Jede Verbindung bleibt angemeldet und wird serverseitig verfolgt.

**Layer of Defense:** Ein gültiger Spieler-Token ist nötig. Den erhält der Angreifer über den normalen Beitritt. Für den Hub gibt es im Server-Setup keine eigene Rate- oder Verbindungsgrenze. Das Lobby-Limit gilt nur für die mit `EnableRateLimiting` markierten Lobby-Endpunkte. Geo-Fencing fehlt ebenfalls.

**Problembeschreibung:** Der Hub akzeptiert jeden gültigen Participant-Token und registriert jede Verbindung (`WebApi/Hubs/GameHub.cs:10-30`). Der Connection-Tracker speichert die Verbindungen ohne erkennbare Obergrenze pro Participant oder IP (`WebApi/SessionConnectionTracker.cs:15-37`). Der Hub wird ohne Limitierung eingebunden (`WebApi/Program.cs:151-158`).

**Wahrscheinlichkeit:** Medium. Ein Raumcode und ein kleines Skript reichen aus; wie viel Last entsteht, hängt von Server und Infrastruktur ab.

**Konsequenzen:** Speicher und gleichzeitige Verbindungen können knapp werden. Benachrichtigungen verzögern sich oder neue Clients können sich nicht verbinden. Bestehende Spieldaten werden dadurch nicht gelöscht.

**Maßnahme:** Gleichzeitige Hub-Verbindungen pro Participant und IP begrenzen, Verbindungszahlen überwachen und auffällige Teilnehmer serverseitig trennen.

**Aktives Beobachtungsteam:** Ja. Ein sprunghafter Anstieg der Verbindungen derselben Participant-ID wäre gut erkennbar, wenn diese Metrik erfasst wird.

**Geschätzte Zeiten:**
- Identifikation: 5–30 Minuten mit Metriken, sonst Stunden
- Reaktion: 5–15 Minuten
- Reparatur bis Funktion: 15–60 Minuten
- Reparatur bis vollständiger Korrektur: 1–2 Tage

---

## 5 – Fortlaufende Session-Erstellung füllt die Datenbank

**Szenario:** Ein Angreifer ruft über längere Zeit `POST /api/sessions` auf und bleibt unter dem Limit von 30 Lobby-Anfragen pro Minute. Er nutzt die erzeugten Sessions nicht. So wachsen Datenbank und Indexe stetig, ohne dass für die Erstellung eine Anmeldung erforderlich ist.

**Layer of Defense:** Das globale Lobby-Rate-Limit bremst den Vorgang, verhindert ihn bei dauerhaft niedriger Frequenz aber nicht. Es fehlen eine Obergrenze aktiver Sessions pro Ersteller und eine Regel zur Bereinigung ungenutzter Sessions.

**Problembeschreibung:** Der Erstellungsendpunkt ist öffentlich (`WebApi/Controllers/SessionsController.cs:46-57`). Jeder Aufruf erzeugt eine Session und einen Game Master mit Token; der Store speichert beide dauerhaft (`Infrastructure/Sessions/SessionLobbyStore.cs:12-28`). Das Limit zählt nur Anfragen innerhalb eines einminütigen Fensters (`WebApi/Program.cs:61-69`).

**Wahrscheinlichkeit:** Medium. Der Angriff ist günstig und einfach, braucht für spürbare Folgen aber Zeit und hängt von Speicherplatz und Überwachung ab.

**Konsequenzen:** Datenbank und Backups wachsen; bei erschöpftem Speicher können neue Sessions und andere Schreibvorgänge fehlschlagen. Anders als bei einer verwaisten Session erzeugt hier ein Angreifer gezielt viele neue Datensätze.

**Maßnahme:** Erstellte Sessions ohne beigetretene Spieler nach kurzer Frist automatisch entfernen; zusätzlich Erstellungen pro Herkunft über längere Zeiträume begrenzen und Datenbankwachstum alarmieren.

**Aktives Beobachtungsteam:** Ja. Ein anhaltender Anstieg neuer Sessions ohne Spieler wäre messbar und könnte vor Speicherproblemen gestoppt werden.

**Geschätzte Zeiten:**
- Identifikation: Stunden bis Tage ohne Alarmierung
- Reaktion: 30–60 Minuten
- Reparatur bis Funktion: 1–3 Stunden durch Stoppen der Anfragen und Bereinigung
- Reparatur bis vollständiger Korrektur: 1–2 Tage

---

