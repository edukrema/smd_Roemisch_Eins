# Angriffsszenarien: OmniMaster (Gruppe 1) - Tunjic

## Übersicht

| # | Szenario |
|---|----------|
| 1 | Token-Diebstahl per MitM (fehlendes Pinning) |
| 2 | Fremder tritt mit geleaktem Room-Code bei |
| 3 | Mitlesen fremder Aktionen über den SignalR-Broadcast |
| 4 | Spieler vernichtet Beweise durch "Leave" |
| 5 | Manipulierte DB-Werte werden still akzeptiert |

---

## 1 - Token-Diebstahl per MitM (fehlendes Pinning)

**Szenario:** Ein Spieler nutzt die Windows-App auf einem PC, auf dem eine fremde Proxy-CA installiert ist. Wer diese CA kontrolliert und im Netzwerkpfad sitzt, gibt sich als Server aus. Die App akzeptiert das Zertifikat, und der Angreifer liest den `Authorization: Bearer`-Header mit.

**Layer of Defense:** Der Angreifer muss TLS überwinden. Dafür reicht eine CA, der das Gerät vertraut. Es fehlen: Certificate-Pinning als zweite Schicht (laut ADR-003 vorgesehen), ein Ablaufdatum für Tokens und eine Bindung des Tokens an das Gerät.

**Problembeschreibung:**
- Certificate-Pinning fehlt bei REST (`App/MauiProgram.cs:40-46`) und SignalR (`App/Services/SignalR/SignalRService.cs:33-36`), obwohl ADR-003 und Threat Model (S2, T2) es als umgesetzt führen. Die App verlässt sich nur auf den Trust-Store des Geräts.
- Tokens laufen nicht ab (`Infrastructure/Authentication/OpaqueBearerHandler.cs:43-49`) und werden am Hub auch in der URL angenommen (Zeilen 23-28).
- Nebenpunkt: Der Debug-Build erlaubt HTTP (`App/Platforms/Android/AndroidManifest.DebugOverlay.xml:4`). Für die Entwicklung ist das in Ordnung, im Release ist es gesperrt. Wird dieses Setup aber im WLAN verwendet, ist der Token ohne CA mitlesbar.

**OWASP MAS:**
- [MASVS-NETWORK-2](https://mas.owasp.org/MASVS/controls/MASVS-NETWORK-2/) (Pinning), [MASVS-NETWORK-1](https://mas.owasp.org/MASVS/controls/MASVS-NETWORK-1/) (Nebenpunkt HTTP)
- [MASWE-0028 Insecure Identity Pinning](https://mas.owasp.org/MASWE/MASVS-NETWORK/MASWE-0028/)
- [MASTG-TEST-0242 Missing Certificate Pinning in Network Security Configuration](https://mas.owasp.org/MASTG/tests/android/MASVS-NETWORK/MASTG-TEST-0242/), [MASTG-TEST-0244 Missing Certificate Pinning in Network Traffic](https://mas.owasp.org/MASTG/tests/android/MASVS-NETWORK/MASTG-TEST-0244/)

**Kosten für den Angreifer:** Medium. Die Werkzeuge (z. B. mitmproxy) sind kostenlos, er braucht aber eine CA, der das Gerät vertraut, und Zugriff auf den Netzwerkverkehr.

**Wahrscheinlichkeit:** Low bis medium, weil diese Voraussetzungen selten zusammenkommen.
- Windows: low bis medium, auf verwalteten PCs ist eine Proxy-CA oft schon installiert
- Android: low, weil Apps ab Version 7 vom Nutzer installierten CAs standardmäßig nicht vertrauen

**Konsequenzen:** Der Angreifer tritt mit dem Token als der Spieler auf. Fängt er den Token des GM ab, hat er die volle Kontrolle: Werte ändern, Spieler kicken, die Session beenden. Für den Server sind seine Anfragen nicht von denen des echten Nutzers zu unterscheiden. Der Token bleibt bis zum Session-Ende gültig.

**Maßnahme:**
- SPKI-Pinning über `ServerCertificateCustomValidationCallback` im `HttpClientHandler` umsetzen, auch für SignalR (`HttpMessageHandlerFactory` und für WebSockets `WebSocketConfiguration`)
- Tokens nach einer Inaktivitätszeit ablaufen lassen und ein Neuausstellen ermöglichen
- Den Token an einen Geräteschlüssel binden (z. B. im Android Keystore): Die App signiert jede Anfrage, der Server prüft die Signatur. Ein mitgelesener Token allein reicht dann nicht mehr.
- Den Token am Hub nur aus dem `Authorization`-Header annehmen
- Cleartext im Debug-Build per `network_security_config.xml` auf `10.0.2.2`/`localhost` beschränken

**Geschätzte Zeiten:**
- Identifikation: Stunden bis nie (erst wenn der Spieler Aktionen bemerkt, die er nicht gestellt hat)
- Reaktion: 5 min (der GM kickt den Spieler, der Token wird gelöscht; ist der GM-Token betroffen, bleibt nur das Beenden der Session)
- Reparatur bis Funktion: 10–15 min (neue Session, alle treten neu bei)
- Reparatur bis vollständiger Korrektur: 1–2 Tage (Pinning, Netzwerk-Konfiguration, Token-Ablauf, Tests auf Android und Windows)

---

## 2 - Fremder tritt mit geleaktem Room-Code bei

**Szenario:** Ein Mitspieler postet ein Foto vom Tisch, auf dem der Room-Code zu sehen ist. Ein Fremder tritt damit bei, auch im laufenden Spiel, und sieht alle Namen und öffentlichen Attribute. Nach einem Kick tritt er sofort wieder bei. Mit einem Skript belegt er alle 12 Plätze mit Bots.

**Layer of Defense:** Überwunden werden muss nur die Kenntnis des Room-Codes. Das Lobby-Rate-Limit (30 Anfragen pro Minute, global) hält 12 Bots nicht auf. Es fehlen: eine Freigabe neuer Spieler durch den GM, eine Sperre nach einem Kick und ein Limit pro Session und IP.

**Problembeschreibung:**
- Der Room-Code ist das einzige Geheimnis. `JoinAsync` lehnt nur ab, wenn die Session beendet, voll oder der Name vergeben ist (`Infrastructure/Sessions/SessionLobbyStore.cs:48-64`).
- Die Kick-Sperre gilt nur für die alte ParticipantId (`WebApi/SessionConnectionTracker.cs:11,70`), ein neuer Beitritt bekommt eine neue.
- Das Rate-Limit (30 Anfragen pro Minute, gemeinsam für alle) bremst 12 Bots nicht (`WebApi/Program.cs:64-68`).

**OWASP MAS:**
- [MASVS-AUTH-1](https://mas.owasp.org/MASVS/controls/MASVS-AUTH-1/)
- MASWE: kein direkt passender Eintrag, weil die Schwäche im Beitrittskonzept des Servers liegt und nicht in der App

**Kosten für den Angreifer:** Low. Der Beitritt kostet nichts, und das Bot-Skript ist ein curl-Aufruf in einer Schleife.

**Wahrscheinlichkeit:** Medium. Der GM muss den Room-Code mit allen Spielern teilen, dabei gelangt er leicht an Außenstehende. Es braucht allerdings jemanden, der gezielt stören will.

**Konsequenzen:**
- Ein Fremder sieht die Namen und öffentlichen Attribute aller Spieler
- Er stört das Spiel mit Aktionsanfragen, und ein Kick wirkt nur, bis er wieder beitritt
- Ist die Lobby voll, können die echten Spieler nicht mehr beitreten

**Maßnahme:**
- Neue Spieler erst nach Bestätigung durch den GM zulassen (Status "wartet")
- Einen Kick als Sperre speichern, statt den Participant zu löschen
- Beitritte pro Session und IP begrenzen
- Die Lobby nach dem Start schließen oder den Room-Code wechseln

**Geschätzte Zeiten:**
- Identifikation: Minuten (ein unbekannter Name taucht auf)
- Reaktion: 1–2 min (Kick, wirkt nur kurz)
- Reparatur bis Funktion: 10 min (neue Session, den Code diesmal nicht öffentlich zeigen)
- Reparatur bis vollständiger Korrektur: 2–3 Tage (Freigabe in API und App, Sperrliste, Tests)

---

## 3 - Mitlesen fremder Aktionen über den SignalR-Broadcast

**Szenario:** Ein Spieler analysiert die App im Emulator oder auf einem gerooteten Handy und liest so seinen Token und die Hub-Methoden aus. Mit einem eigenen SignalR-Client empfängt er danach alle Aktionsanfragen der Mitspieler und die Entscheidungen des GM.

**Layer of Defense:** Der Angreifer braucht nur einen gültigen Token, und den bekommt er beim normalen Beitritt. Die erste Hürde wäre die App selbst: Sie merkt aber nicht, dass sie im Emulator oder auf einem gerooteten Handy läuft. Die zweite Hürde ist, dass die offizielle App die Nachrichten nicht anzeigt. Ein eigener Client umgeht das. Es fehlen: eine Auswahl der Empfänger nach Rolle im Server, eine Erkennung von Emulator und Root in der App und eine Geräte-Attestierung, die der Server prüft.

**Problembeschreibung:**
- Der Hub nimmt jede Verbindung unabhängig von der Rolle in die Gruppe des Raums auf (`WebApi/Hubs/GameHub.cs:28-30`).
- `ActionRequested` und `ActionResolved` gehen an alle (`WebApi/Controllers/ActionsController.cs:43,132`), obwohl ADR-001 sie als gezielte ("targeted") Nachrichten beschreibt. Nur die offizielle App blendet sie bei anderen Spielern aus.
- Ist ein Attribut versteckt, aber benutzbar, erfahren so auch alle Spieler seinen Namen, sobald es jemand beantragt. Das soll laut Threat Model I1 nicht passieren.
- Die App erkennt weder Emulator noch Root und hat keine Attestierung.

**OWASP MAS:**
- [MASVS-AUTH-1](https://mas.owasp.org/MASVS/controls/MASVS-AUTH-1/) (der Server muss autorisieren, nicht die App), [MASVS-PRIVACY-1](https://mas.owasp.org/MASVS/controls/MASVS-PRIVACY-1/) (nur nötige Daten übertragen), [MASVS-RESILIENCE-1](https://mas.owasp.org/MASVS/controls/MASVS-RESILIENCE-1/) (Integrität der Plattform)
- Für die Verteilung durch den Server: kein direkt passender MASWE-Eintrag
- Für die App: [MASWE-0053 Emulated or Virtual Device Detection Not Implemented](https://mas.owasp.org/MASWE/MASVS-RESILIENCE/MASWE-0053/), [MASWE-0051 Root/Jailbreak Detection Not Implemented](https://mas.owasp.org/MASWE/MASVS-RESILIENCE/MASWE-0051/), [MASWE-0054 Device Attestation Not Implemented](https://mas.owasp.org/MASWE/MASVS-RESILIENCE/MASWE-0054/)

**Kosten für den Angreifer:** Low. Er braucht nur einen kostenlosen Emulator, ein paar Zeilen Code und etwas Fachwissen. Die Namen der Hub-Methoden stehen im Quellcode der App.

**Wahrscheinlichkeit:** Medium. Für einen Spieler ist der Vorteil im Spiel ein echter Anreiz, nicht jeder hat aber das Fachwissen.

**Konsequenzen:** Spieler erfahren, was die anderen vorhaben: welches Attribut sie nutzen wollen und wie der GM entscheidet. Das verletzt die Vertraulichkeit und verzerrt das Spiel. Verändert oder gelöscht wird dabei nichts.

**Maßnahme:**
- `ActionRequested` nur an den GM senden, z. B. über eine eigene Hub-Gruppe `{roomCode}:gm`, der beim Verbinden nur die Rolle GameMaster beitritt
- `ActionResolved` nur an den anfragenden Spieler und den GM senden
- Alle übrigen Hub-Nachrichten prüfen, ob sie an zu viele Empfänger gehen
- In der App Emulator und Root erkennen und die Session dann nicht starten. Das macht die Analyse teurer, lässt sich aber umgehen (z. B. mit Magisk-Modulen).
- Als zusätzliche Schicht beim Beitritt ein Play-Integrity-Token verlangen und im Server prüfen. Für den Windows-Client gibt es kein Gegenstück, dort bleibt die Prüfung lückenhaft. Eine reine Emulator-Erkennung in der App hilft allein nicht, weil der Angreifer die API auch ohne die App erreicht.

**Geschätzte Zeiten:**
- Identifikation: Tage bis Wochen (nur durch Code-Review oder Pentest)
- Reaktion: 1 h (Bewertung, Spieler informieren)
- Reparatur bis Funktion: 1–2 h (Empfänger der beiden Nachrichten einschränken)
- Reparatur bis vollständiger Korrektur: 1 Tag für die Hub-Nachrichten, mit Attestierung zusätzlich 2–3 Tage

---

## 4 - Spieler vernichtet Beweise durch "Leave"

**Szenario:** Ein Spieler lässt sich mehrere Aktionen genehmigen (z. B. "Health → 100"). Später gibt es Streit darüber. Bevor jemand nachsieht, tippt er auf "Leave", und sein Participant, seine Attribute und seine Aktionsanfragen sind gelöscht. Dasselbe passiert, wenn der GM einen Störenfried kickt.

**Layer of Defense:** Er muss keinen überwinden. "Leave" ist eine normale Funktion, sein eigener Token reicht. Es fehlen: ein Audit-Log, das nicht am Participant hängt, ein Soft-Delete statt Löschen und ein Fremdschlüssel, der das Löschen der Aktionsanfragen verhindert.

**Problembeschreibung:**
- Kick und Leave löschen den Participant endgültig per `ExecuteDeleteAsync` (`Infrastructure/Sessions/SessionManagementStore.cs:33-43`).
- Jede Aktionsanfrage gehört fest zu einem Participant (`Domain/PlayerActionRequest.cs:9,20`). Wird er gelöscht, löscht die Datenbank seine Anfragen automatisch mit (Cascade, Standardverhalten von EF Core).
- Ein separates Audit-Log gibt es nicht. Die in Threat Model R1 versprochene Nachvollziehbarkeit geht damit verloren.

**OWASP MAS:**
- [MASVS-AUTH-3](https://mas.owasp.org/MASVS/controls/MASVS-AUTH-3/)
- MASWE: kein direkt passender Eintrag, weil die Spur im Server gelöscht wird. Am nächsten liegt [MASWE-0025 Lack of Non-Repudiation for Critical Actions](https://mas.owasp.org/MASWE/MASVS-AUTH/MASWE-0025/). Der Eintrag zielt aber auf eine signierte Bestätigung in der App.

**Kosten für den Angreifer:** Low. Ein Klick auf "Leave" genügt.

**Wahrscheinlichkeit:**
- Absichtlich: Medium. Es braucht nur einen Anlass wie einen Streit.
- Unabsichtlich: High. Die Spuren gehen bei jedem Kick und jedem Leave verloren.

**Konsequenzen:**
- Ein Streit lässt sich nicht mehr klären
- Nach einem Vorfall (z. B. Szenario 1 oder 2) lässt sich nicht mehr rekonstruieren, wer was getan hat
- Die Daten sind endgültig weg

**Maßnahme:**
- Participants nicht löschen, sondern als ausgetreten markieren (`LeftAt`) und den Token-Hash leeren
- Den Fremdschlüssel auf `PlayerActionRequest` mit `DeleteBehavior.Restrict` konfigurieren
- Ein eigenes Audit-Log, in das nur geschrieben wird: wer, was, wann, alter und neuer Wert. Es darf nicht mitgelöscht werden.

**Geschätzte Zeiten:**
- Identifikation: Minuten für den Streit selbst; dass die Daten fehlen, zeigt sich erst beim Nachsehen in der DB (etwa 1 h später)
- Reaktion: 15 min (prüfen, ob es ein Backup der DB gibt; ohne Backup ist nichts wiederherstellbar)
- Reparatur bis Funktion: keine nötig, das Spiel läuft weiter
- Reparatur bis vollständiger Korrektur: 2–3 Tage (Umstellung auf Soft-Delete, Audit-Log, Abfragen auf ausgetretene Participants anpassen)

---

## 5 - Manipulierte DB-Werte werden still akzeptiert

**Szenario:** Ein Angreifer mit Schreibzugriff auf die Datenbank (`csmd.db`) ersetzt einen verschlüsselten Wert durch einen eigenen, z. B. `Health = 9999`. Der Server kann ihn nicht entschlüsseln, meldet aber keinen Fehler, sondern übernimmt ihn. Dasselbe Problem zeigt sich ohne Angreifer: Gehen die Schlüssel verloren, sehen alle Spieler unlesbaren Zeichensalat statt einer Fehlermeldung.

**Layer of Defense:** Der Angreifer muss den Zugriffsschutz auf die Datei überwinden: Dateirechte, Speicherort, Backups. Die nächste Schicht wäre die Verschlüsselung. ASP.NET Core Data Protection erkennt Manipulation eigentlich, der `catch` schaltet diese Erkennung aber ab. Es fehlen: ein Abbruch bei fehlgeschlagener Entschlüsselung und ein Log dazu.

**Problembeschreibung:**
- Der Converter fängt jede Ausnahme beim Entschlüsseln und gibt den Rohwert zurück (`catch { return value; }`, `Infrastructure/Data/EncryptedStringValueConverter.cs:21-30`). Threat Model T4 ("Data Protection detects modification") ist damit unwirksam.
- Ein eigener Speicherort für die Schlüssel ist nicht konfiguriert (kein `PersistKeysToFileSystem`), sie liegen im Benutzerprofil des Servers.

**OWASP MAS:**
- [MASVS-CODE-4](https://mas.owasp.org/MASVS/controls/MASVS-CODE-4/), [MASVS-CRYPTO-2](https://mas.owasp.org/MASVS/controls/MASVS-CRYPTO-2/) (Schlüsselverwaltung)
- MASWE: kein direkt passender Eintrag, weil die Schwäche im Server liegt. Am nächsten liegt [MASWE-0050 Unsafe Handling of Untrusted Data](https://mas.owasp.org/MASWE/MASVS-CODE/MASWE-0050/) ([MASVS-CODE-4](https://mas.owasp.org/MASVS/controls/MASVS-CODE-4/)): Werte aus der DB werden ungeprüft weiterverwendet.

**Kosten für den Angreifer:** High. Er braucht Schreibzugriff auf den Server oder seine Dateien. Beim Schlüsselverlust gibt es keinen Angreifer.

**Wahrscheinlichkeit:**
- Manipulation: Low, weil der nötige Zugriff schwer zu bekommen ist.
- Schlüsselverlust: Medium. Ein Container ohne Volume oder ein neues Benutzerprofil reicht.

**Konsequenzen:**
- Falsche Werte laufen unbemerkt im Spiel mit
- Klartext und Ciphertext stehen gemischt in der DB
- Bei Schlüsselverlust sehen alle Nutzer unlesbare Werte
- Das Team verlässt sich auf einen Schutz (T4), der nicht greift

**Maßnahme:**
- Den `catch` entfernen oder nur `CryptographicException` fangen, protokollieren und den Fehler weiterreichen
- Die Data-Protection-Schlüssel dauerhaft speichern (`PersistKeysToFileSystem` auf ein Volume) und selbst schützen
- Die Dateirechte auf `csmd.db` einschränken

**Geschätzte Zeiten:**
- Identifikation: bei Manipulation Tage bis nie; bei Schlüsselverlust Minuten, weil Nutzer Base64 sehen
- Reaktion: 30 min (Server stoppen, DB sichern)
- Reparatur bis Funktion: 1–2 h (DB oder Schlüssel aus dem Backup wiederherstellen; ohne Schlüssel neue Sessions anlegen)
- Reparatur bis vollständiger Korrektur: 1 Tag (Fehlerbehandlung, Schlüsselspeicher, Tests)
