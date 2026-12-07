# ChallengeMe Prüfdienst – Vorlage für CubeCoders AMP

AMP-Vorlage (Modul „Generic“) für den **ChallengeMe-Prüfdienst**.

Der Prüfdienst:
- holt neue Beweise von [ChallengeMe](https://challengeme.devsven.de) ab,
- macht Videos mit **ffmpeg** kleiner (max. 720p, 30 Sek.) und löscht **Ortsdaten** und andere Metadaten,
- lässt eine **KI vorsortieren**: „passt wahrscheinlich“, „Zweifel“ oder „Verstoß?“. Die KI prüft auch, ob der Beweis zur Challenge passt und wirklich etwas beweist. Sie entscheidet nichts, das machen weiter Menschen (ChallengeMe-Admin → **Prüfen**),
- baut beim Teilen eines Video-Beweises ein **Hochformat-Video** (1080×1920) mit Logo und Banner für TikTok, Reels und Shorts (ab Prüfdienst 1.1.0).

Die KI (Claude, ChatGPT, Gemini oder eigener Server wie Ollama) stellt man im ChallengeMe-Admin unter **KI-Prüfung** ein.
In diesem Repo liegen **keine Zugangsdaten**. Schlüssel kommen nur in AMP bzw. in den ChallengeMe-Admin.

## Dateien

| Datei | Inhalt |
|---|---|
| `manifest.json` | Kennzeichnet das Repo als AMP-Vorlagen-Sammlung (Präfix „ChallengeMe“) |
| `challengeme-pruefer.kvp` | Programm, Startbefehl, Konsole, Bereit-Meldung |
| `challengeme-prueferconfig.json` | Einstellungen in AMP: Adresse, Prüfdienst-Schlüssel, Java-Version, Speicher |
| `challengeme-prueferupdates.json` | Was „Update“ lädt: Prüfdienst, Java, ffmpeg |

Beim **Update** lädt AMP:
- den Prüfdienst von `<ChallengeMe-Adresse>/api/worker/download/challengeme-pruefer.jar`,
- ein Einrichtungs-Skript von `<ChallengeMe-Adresse>/api/worker/setup/linux` bzw. `/windows`. Das lädt Java (Oracle JDK, Standard 25) und ffmpeg ([BtbN FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds)), nur wenn sie fehlen oder die Java-Version geändert wurde.

Dadurch bleibt diese Vorlage gleich. Änderungen kommen über ChallengeMe, in AMP reicht **Update**. Die Instanz muss nicht neu angelegt werden.

## Einrichten

### 1. Vorlage in AMP holen
1. AMP öffnen (Hauptseite mit den Instanzen).
2. **Configuration** (Zahnrad) → **Instance Deployment**.
3. Bei **Configuration Repositories** → **Add** → `Kirakodo/challengeme-amp:main`.
4. **Fetch** klicken. Danach Browser neu laden (F5).

### 2. Instanz anlegen
1. **Instances** → **Create Instance**.
2. Application: **ChallengeMe Pruefdienst**.
3. Name z. B. `ChallengeMe-KI` → **Create Instance**.

### 3. In ChallengeMe einstellen
1. ChallengeMe → Admin → **KI-Prüfung**.
2. KI-Anbieter wählen, API-Schlüssel eintragen → **Speichern** → **Verbindung testen**.
3. Bei „Prüfdienst (AMP)“ → **Schlüssel erzeugen** → kopieren (wird nur einmal gezeigt).

### 4. In AMP eintragen und starten
1. Instanz öffnen → **Configuration** → **ChallengeMe**.
2. **ChallengeMe-Adresse**: `https://challengeme.devsven.de`
3. **Pruefdienst-Schluessel**: den Schlüssel (`cmw_…`).
4. **Update** klicken (1–3 Minuten).
5. **Start** klicken. In der Konsole steht dann `ffmpeg gefunden` und `Pruefdienst bereit`.

### 5. Einschalten
ChallengeMe → Admin → KI-Prüfung → **„Neue Beweise von der KI vorsortieren lassen“** an.

## Bedienung
- Neue Version (auch neue Einrichtung): **Update**, dann **Start**. Instanz nie neu anlegen.
- Konsole: `status` zeigt den Stand (Version, KI, Verbindungen, Zähler), `stop` beendet.
- **Kick/Ban** (ab Prüfdienst 1.5.0, Vorlage ConfigVersion 4): In der Spielerliste rechts auf einen Eintrag klicken → Kick oder Ban. Oder in der Konsole `kick NAME`, `ban NAME`, `entbannen NAME`.
  - Beweis/Challenge/Teilen-Video: Kick = abbrechen, kommt später nochmal dran. Ban = überspringen, das Team prüft von Hand (Admin → Prüfen).
  - KI: Kick = neu verbinden. Ban = KI-Prüfung hier aus, bis `entbannen KI`.
  - ChallengeMe: Kick = Verbindung neu aufbauen. Ban = Prüfdienst pausiert, bis `entbannen ChallengeMe`.
  - Bans gelten bis zum Neustart des Prüfdienstes.
- Konsole zeigt jeden Schritt: Verbinden, neue Einstellungen aus dem Admin, Foto/Video laden, ffmpeg, KI fragen (mit Dauer), Ergebnis. Ohne Aufträge alle 10 Min. eine kurze Zeile „Warte auf neue Beweise …“ mit Zählern.
- AMP-Anzeige **Spieler** (ab Prüfdienst 1.2.0): zeigt, was gerade verbunden ist bzw. läuft, z. B. `ChallengeMe`, `KI gemini`, `Beweis 123`, `Teilen-Video 12-1-de`. Bestehende Instanz: einmal **Update**, dann die Instanz einmal ganz neu starten (Stop/Start der Instanz). Nicht neu anlegen.
- Hinweise der KI bearbeiten: ChallengeMe → Admin → **Prüfen** (zusammen mit Meldungen und Einsprüchen).
- Fehler: ChallengeMe → Admin → KI-Prüfung → **Fehlgeschlagene Prüfungen** → „Nochmal prüfen“ (erscheint nur, wenn es Fehler gibt).

## Hinweise
- Läuft auf Linux und Windows (x86_64). Linux braucht `tar` mit xz und `wget` oder `curl`, ist fast immer da. Auch ARM (aarch64) geht unter Linux.
- Kein offener Port nötig: Der Prüfdienst verbindet sich nur nach außen (ChallengeMe und KI-Anbieter).
- Mit Ollama auf demselben Server: im Admin „Eigener Server“ wählen, Adresse `http://localhost:11434/v1`, Modell mit Bildverständnis (z. B. `llava`, `qwen2.5vl`, `gemma3`).
- Quellcode des Prüfdienstes: im privaten ChallengeMe-Repo unter `worker/`.
