# Angriffsszenarien: OmniMaster (Gruppe 1) – Tunjic

## Übersicht

| # | Szenario |
|---|----------|
| 1 | Token-Diebstahl im Party-WLAN (Cleartext, kein Pinning) |
| 2 | Fremder tritt mit geleaktem Room-Code bei |
| 3 | Mitlesen fremder Aktionen über den SignalR-Broadcast |
| 4 | Spieler vernichtet Beweise durch „Leave“ |
| 5 | Manipulierte DB-Werte werden still akzeptiert |

---

## 1 – Token-Diebstahl im Party-WLAN (Cleartext, kein Pinning)

**Szenario:** Wie im README beschrieben, läuft die Android-App gegen `http://10.0.2.2:5171`, im LAN also gegen den HTTP-Port. Ein Angreifer im selben WLAN (ARP-Spoofing, Rogue-AP) liest den `Authorization: Bearer`-Header mit. Auf Windows-Clients reicht alternativ eine vom Nutzer installierte Proxy-CA (z. B. Firmen- oder Schul-PC) für einen MitM über HTTPS.

**Problembeschreibung:** Das Release-Manifest verbietet Cleartext zwar (`App/Platforms/Android/AndroidManifest.xml:3`), das Debug-Overlay schaltet ihn aber wieder ein (`AndroidManifest.DebugOverlay.xml:4`), und der HTTP-Endpunkt 5171 ist in beiden Launch-Profilen aktiv (`WebApi/Properties/launchSettings.json`). Certificate-/SPKI-Pinning fehlt komplett, obwohl ADR-003 (Punkt 3) und das Threat Model (S2, T2) es als umgesetzt führen: In `App/MauiProgram.cs:40-46` gibt es keinen `ServerCertificateCustomValidationCallback`, bei der SignalR-Verbindung (`App/Services/SignalR/SignalRService.cs:33-36`) ebenfalls nicht, und ein `network_security_config.xml` existiert nicht. Die Transportsicherheit verlässt sich damit vollständig auf den System-Trust-Store bzw. im Dev-Setup auf Cleartext. Da die Tokens zudem nicht ablaufen (`OpaqueBearerHandler.cs:43-49` prüft nur Hash und `Status != Ended`), bleibt ein einmal mitgeschnittener Token bis zum Session-Ende gültig.

---

## 2 – Fremder tritt mit geleaktem Room-Code bei

**Szenario:** Ein Mitspieler postet öffentlich ein Foto vom Tisch, auf dem der Room-Code zu sehen ist. Ein Außenstehender tritt über `POST /api/sessions/{roomCode}/join` bei, sieht alle Spielernamen und alle öffentlichen Attribute und schickt Aktionsanfragen. Wird er gekickt, tritt er sofort mit einem neuen Namen wieder bei. Mit einem kleinen Skript belegt er alle 12 Plätze mit Bots, sodass die echten Spieler nicht mehr beitreten können.

**Problembeschreibung:** Der Room-Code ist das *einzige* Geheimnis für den Beitritt, wird aber bewusst offen am Tisch gezeigt. `JoinAsync` (`SessionLobbyStore.cs:31-76`) lässt jeden zu, solange Platz ist und der Name frei ist. Nach einem Kick wird der Participant gelöscht (`Infrastructure/Sessions/SessionManagementStore.cs:33-43`). Damit ist auch der Name wieder frei, und es bleibt keine Sperre zurück. Außerdem verraten die Antworten, ob eine Lobby existiert: `404` (gibt es nicht) gegenüber `409` (voll oder Name vergeben) (`WebApi/Controllers/SessionsController.cs:84-86`).

---

## 3 – Mitlesen fremder Aktionen über den SignalR-Broadcast

**Szenario:** Ein Spieler verbindet sich mit seinem legitimen Token mit dem GameHub und protokolliert alle eingehenden Nachrichten (5 Zeilen mit dem .NET-SignalR-Client). Er erhält **jedes** `ActionRequested` und `ActionResolved` aller Mitspieler: wer (Username, ParticipantId) welches Attribut nutzen will und ob der GameMaster zustimmt.

**Problembeschreibung:** `WebApi/Controllers/ActionsController.cs:43` sendet `ActionRequested(dto)` an `Clients.Group(roomCode)`, also an alle. Ebenso `ActionResolved` in Zeile 132. Die offizielle App zeigt das nur beim GM an (`App/ViewModels/GameMaster/GameMasterViewModel.cs:24`), aber jeder Client *empfängt* es. Das ist genau die Klasse „der Client zeigt es nur nicht an“, die Threat Model I1 ausschließen will.

---

## 4 – Spieler vernichtet Beweise durch „Leave“

**Szenario:** Ein Spieler stellt im Laufe des Abends mehrere Aktionsanfragen, die der GM genehmigt (z. B. „Health → 100“). Später gibt es Streit, ob er das wirklich beantragt hat oder ob der GM sich verklickt hat. Bevor jemand nachsieht, tippt der Spieler in der App auf „Leave“ (`DELETE /api/sessions/{room}/players/me`). Danach existieren weder sein Participant noch seine Attribute noch seine Aktionsanfragen. Dasselbe passiert, wenn der GM einen Störenfried kickt: Mit dem Kick löscht er selbst alle Spuren, was dieser getan hat.

**Problembeschreibung:** Aktionsanfragen werden zwar mit `ParticipantId`, `SubmittedAt`, `ResolvedAt` und `ReviewedByParticipantId` gespeichert (Threat Model R1, Nicht-Abstreitbarkeit). Diese Spur hängt aber am Participant und wird mit ihm gelöscht. `Infrastructure/Sessions/SessionManagementStore.cs:33-43` löscht den Participant per `ExecuteDeleteAsync`, sowohl beim Kick als auch beim freiwilligen Leave. `PlayerActionRequest.ParticipantId` ist ein Pflicht-Fremdschlüssel (`Domain/PlayerActionRequest.cs:9,20`) ohne eigene Konfiguration in `GameDbContext.cs:80-101`. EF Core legt dafür standardmäßig `ON DELETE CASCADE` an, Attribute werden explizit kaskadiert (`GameDbContext.cs:56-59`). Ein separates Audit- oder Security-Log gibt es nicht. Die Nachvollziehbarkeit, die R1 verspricht, verschwindet damit genau in dem Moment, in dem man sie braucht.

---

## 5 – Manipulierte DB-Werte werden still akzeptiert

**Szenario:** Ein Angreifer mit Schreibzugriff auf `csmd.db` (z. B. geteilter Ordner, falsche Dateirechte, Backup) ersetzt den Ciphertext eines Attributs durch Klartext, z. B. `Health = 9999`. Die API liefert diesen Wert ohne Fehler aus, die Manipulation fällt nicht auf. Umgekehrt: Gehen die Data-Protection-Schlüssel verloren (z. B. Container-Neustart ohne Volume), sehen alle Clients plötzlich Base64-Ciphertext als Attributwerte statt einer Fehlermeldung.

**Problembeschreibung:** `Infrastructure/Data/EncryptedStringValueConverter.cs:21-30` fängt *jede* Ausnahme bei `Unprotect` und gibt den Rohwert zurück (`catch { return value; }`). Threat Model T4 („tampering is detected on decryption“) ist dadurch faktisch unwirksam.
