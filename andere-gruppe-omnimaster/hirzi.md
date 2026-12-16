# Angriffsszenarien: OmniMaster (Gruppe 1)

| # | Szenario |
|---|---|
| 1 | Ein Angreifer sperrt mit dem Rate-Limit alle anderen aus |
| 2 | 2000 falsche Tokens, dann einer, der passt |
| 3 | Spieler errät versteckte Attribute über `/actions` |
| 4 | Verwaiste Sessions: Der GM verliert die Kontrolle, die Session läuft ewig |
| 5 | Identitätsvortäuschung mit fast gleichen Namen |

---

## 1 – Ein Angreifer sperrt mit dem Rate-Limit alle anderen aus

**Szenario:** Ein Angreifer schickt pro Minute 30 Anfragen an `POST /api/sessions` oder an `/join`. Danach bekommt jeder Nutzer bis zum Ende der Minute nur noch `429`. Niemand kann mehr ein Spiel erstellen oder beitreten. Ein Skript wiederholt das jede Minute.

**Layer of Defense:** Er muss keinen überwinden. Das Rate-Limit ist selbst die Schwachstelle. Fehlt: ein Limit pro IP.

**Problembeschreibung:** `WebApi/Program.cs:64` legt mit `AddFixedWindowLimiter("LobbyLimiter")` ein einziges globales Kontingent von 30 Anfragen pro Minute an, ohne Aufteilung nach IP. Es gilt für Erstellen und Beitreten (`WebApi/Controllers/SessionsController.cs:47` und `:63`). Die Schutzmaßnahme macht den Angriff also erst einfach.

**Wahrscheinlichkeit:** High. Ein curl-Befehl in einer Schleife reicht, es braucht kein Wissen und kostet nichts.

**Konsequenzen:** Die Lobby ist komplett nicht verfügbar. Laufende Sessions sind nicht betroffen.

**Maßnahme:** Das Limit nach IP aufteilen (`RateLimitPartition.GetFixedWindowLimiter(httpContext.Connection.RemoteIpAddress, ...)`) und abgelehnte Anfragen mit IP protokollieren.

**Geschätzte Zeiten:**
- Identifikation: 1–4 h (Nutzer melden „geht nicht“, ohne Log ist die Ursache unklar)
- Reaktion: 30 min (IP sperren)
- Reparatur bis Funktion: 1 h
- Reparatur bis vollständiger Korrektur: ½–1 Tag

---

## 2 – 2000 falsche Tokens, dann einer, der passt

**Szenario:** Eine IP schickt 2000 Anfragen mit zufälligen Bearer-Tokens an `GET /api/sessions/current` oder an den Hub (`?access_token=...`).

**Layer of Defense:** Bei geschützten Endpunkten keiner. Es gibt kein Rate-Limit, keine Sperre und kein Geo-Fencing. Alle drei Schichten fehlen und gehören als Maßnahmen ergänzt.

**Problembeschreibung:**
- Der Token ist 256 Bit lang (`Application/Authentication/ParticipantTokenCryptography.cs:9`). Ein Treffer durch Raten ist damit praktisch ausgeschlossen.
- Jeder Versuch löst trotzdem eine Datenbankabfrage aus (`Infrastructure/Authentication/OpaqueBearerHandler.cs:43-54`). Es gibt keine Drosselung, und Fehlschläge werden nicht mit IP gezählt.
- Die Beispielfragen lassen sich nicht beantworten:
  - Mit welchem User wurde es versucht? Ein Token gehört zu keinem Benutzernamen, also unklar.
  - Was hat er danach getan? Es gibt kein Audit-Log, Operationen werden nicht protokolliert.
  - Wurde etwas gelöscht? Kicks löschen hart, das lässt sich nicht nachvollziehen.
- Dazu landet der Hub-Token als `access_token` in der URL (`OpaqueBearerHandler.cs:24-29`) und damit in Proxy- und Access-Logs.

**Wahrscheinlichkeit:** Erfolg low, weil Raten bei 256 Bit aussichtslos ist. Der Versuch selbst und die Last auf der Datenbank sind medium.

**Konsequenzen:** Last auf der Datenbank. Bei einem Treffer (z. B. ein Token aus einem Log) unbemerkte volle Kontrolle über die Session.

**Maßnahme:**
- Ein Limit pro IP auf allen Endpunkten mit Anmeldung
- Fehlschläge mit IP und Zeitpunkt protokollieren und ab einer Schwelle die IP vorübergehend sperren
- Ein Audit-Log der Operationen, mit Participant, Aktion und Zeit

**Aktives Beobachtungsteam:** Heute nicht, weil keine Daten anfallen. Mit Logging würde man 2000 Fehlschläge einer IP sofort sehen.

**Geschätzte Zeiten:**
- Identifikation: Tage oder nie
- Reaktion: 1 h
- Reparatur bis Funktion: 1 h
- Reparatur bis vollständiger Korrektur: 2–3 Tage (Logging und Audit-Log)

---

## 3 – Spieler errät versteckte Attribute über `/actions`

**Szenario:** Der GM gibt einem Spieler ein verstecktes, aber benutzbares Attribut, z. B. `Curse` als Boolean. Der Spieler sieht es nicht und probiert `POST /actions` mit `{"attributeName":"Curse","proposedValue":"x"}`.
- Die Antwort `404` heißt: Das Attribut gibt es nicht.
- Die Antwort `400` mit „Attribute 'Curse' has an invalid value for type Boolean“ verrät Existenz und Typ.

**Layer of Defense:** Er muss die serverseitige Filterung versteckter Attribute (Hidden Information, ADR 0003) umgehen. Das gelingt über einen Nebenkanal.

**Problembeschreibung:**
- Die Abfrage in `Infrastructure/Actions/PlayerActionRequestStore.cs:34-40` prüft `IsInteractable`, aber nicht `IsHidden`.
- Die Fehlermeldung samt Typ geht über `Detail` an den Client zurück (`WebApi/Controllers/ActionsController.cs:55-61`, Text aus `Shared/Validation/LobbyValidator.cs:71`).
- Die Kombination aus versteckt und benutzbar ist nirgends verboten, auch nicht bei globalen Events (`Shared/DTOs/Actions/GlobalEventRequestDto.cs`).

**Wahrscheinlichkeit:** Medium. Der Spieler braucht nur ein paar Anfragen mit naheliegenden Namen. Voraussetzung ist, dass der GM die Kombination nutzt.

**Konsequenzen:** Geheimnisse wie Flüche oder Fallen werden aufgedeckt, das Spielprinzip „Hidden Information“ ist gebrochen.

**Maßnahme:** In der Abfrage `!item.IsHidden` ergänzen, bei allen Fehlern einheitlich `404` ohne Details zurückgeben und versteckt plus benutzbar bei der Validierung verbieten.

**Geschätzte Zeiten:**
- Identifikation: Wochen (fällt nur durch Code-Review auf)
- Reaktion: 1 h
- Reparatur bis Funktion: 1 h
- Reparatur bis vollständiger Korrektur: ½ Tag mit Tests

---

## 4 – Verwaiste Sessions: Der GM verliert die Kontrolle, die Session läuft ewig

**Szenario:** Der GM-Laptop stürzt ab, oder die App wird neu installiert. Der GM-Token liegt nur in `SecureStorage` und ist weg. Niemand kann die Session mehr beenden. Der Room-Code bleibt für immer gültig, alte Spieler-Tokens auf verliehenen oder verkauften Handys funktionieren weiter. Wochen später kann jemand mit dem alten Code beitreten oder mit einem alten Token Daten lesen.

**Layer of Defense:** Er muss keinen überwinden. Es fehlen Ablaufzeiten für Session und Token und ein Wiederherstellungsweg für den GM.

**Problembeschreibung:**
- Eine Session startet direkt als `Active` (`Application/Sessions/SessionLobbyService.cs:28`).
- `CreatedAt` wird nirgends ausgewertet, es gibt keinen Hintergrunddienst zum Aufräumen.
- Ein Token wird nur bei `Status == Ended` ungültig (`Infrastructure/Authentication/OpaqueBearerHandler.cs:48`), und das kann nur der GM auslösen.
- Der GM-Token geht nur einmal als Klartext raus und lässt sich nicht neu ausstellen.

**Wahrscheinlichkeit:** High. Dafür braucht es keinen Angreifer, nur einen vergessenen Laptop oder ein geschlossenes Fenster.

**Konsequenzen:** Unbefristet gültige Zugänge und eine wachsende Datenbank mit Altdaten (Datenschutz, auch wenn die Werte verschlüsselt sind).

**Maßnahme:**
- Sessions laufen ab, z. B. 24 h nach der letzten Aktivität. Ein `BackgroundService` setzt sie auf `Ended` und löscht die Tokens.
- Tokens bekommen eine Ablaufzeit.
- Optional ein Wiederherstellungscode für den GM

**Geschätzte Zeiten:**
- Identifikation: Wochen bis Monate
- Reaktion: 1 h (manuell per SQL beenden)
- Reparatur bis Funktion: 1 h
- Reparatur bis vollständiger Korrektur: 1–2 Tage

---

## 5 – Identitätsvortäuschung mit fast gleichen Namen

**Szenario:** Im Spiel ist „Alex“. Ein Zweiter tritt als „Аlex“ (kyrillisches А), als `Alex` mit unsichtbarem Zero-Width-Space oder als „Game Master“ bei. Im GM-Dashboard stehen zwei identisch aussehende „Alex“. Der GM genehmigt Aktionen, ändert Attribute oder kickt den falschen Spieler. Durch den Kick werden die Daten gelöscht, und das lässt sich hinterher nicht mehr klären.

**Layer of Defense:** Er muss die Prüfung auf eindeutige Benutzernamen überwinden.

**Problembeschreibung:**
- Der Vergleich prüft nur `StringComparison.OrdinalIgnoreCase` (`Infrastructure/Sessions/SessionLobbyStore.cs:59-60`), ohne Unicode-Normalisierung.
- Die Validierung blockiert nur Steuerzeichen (`Shared/Validation/LobbyValidator.cs:118`). Das Zero-Width-Space (U+200B) ist ein Format-Zeichen, kein Steuerzeichen, und kommt durch. Auch `Trim()` entfernt es nicht.
- Der GM heißt fest „GameMaster“ (`Application/Sessions/SessionLobbyService.cs:35`) und lässt sich deshalb leicht nachahmen.

**Wahrscheinlichkeit:** Medium. Den Namen per Copy-and-paste zu übernehmen, kann jeder, und es kostet nichts.

**Konsequenzen:** Falsche Entscheidungen des GM, ein unbeteiligter Spieler wird gekickt, Streit am Tisch, Integrität des Spiels.

**Maßnahme:**
- Namen mit NFKC normalisieren
- Zeichen der Kategorie `Cf` und gemischte Schriftsysteme ablehnen
- Reservierte Namen wie „GameMaster“ sperren
- Im Dashboard zusätzlich eine kurze Participant-ID anzeigen

**Geschätzte Zeiten:**
- Identifikation: Minuten bis Stunden (wenn ein Spieler sich beschwert)
- Reaktion: 5 min (kicken)
- Reparatur bis Funktion: 5 min
- Reparatur bis vollständiger Korrektur: ½ Tag
