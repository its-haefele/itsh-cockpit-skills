# ITSH Cockpit – Skill-Pakete

Signierte Pakete des Skills `itsh-cockpit-swc-paket` für das **ITSH Cockpit** von IT SERVICES HAEFELE.
Dieses Repository enthält **nur** die fertigen, signierten Pakete und ihre Änderungen.

Der Skill ist nur für die Arbeit mit dem ITSH Cockpit gedacht. Bitte nicht in Skill-Verzeichnisse hochladen.

## Wofür
Jedes ITSH Cockpit holt neue Skill-Versionen von hier ab (`releases/latest/download/itsh-cockpit-skills.zip`),
oder ein Administrator lädt das Paket im Cockpit unter **Software-Center → Skill für KI → Skill-Versionen** hoch.
Angeboten wird eine Version erst, nachdem ein Globaler Admin die Änderungen geprüft und sie freigegeben hat.

**Die ZIP von hier gehört ins Cockpit, nicht in ein KI-Programm.** Die passende Datei für Claude, ChatGPT, Gemini und andere gibt es im Cockpit.

## Inhalt eines Pakets `itsh-cockpit-skills-X.Y.Z.zip`
| Datei | Inhalt |
|---|---|
| `manifest.json` | Version, Mindestversion des Cockpits, Änderungen, SHA-256 je Datei |
| `manifest.sig` | Ed25519-Signatur (Schlüssel-ID und Signatur) |
| `SKILL.md` | der Skill |
| `script-leitfaden.md` | Leitfaden für Scripte |
| `programs.json` | Anleitungen je KI-Programm |

## Sicherheit
Das Cockpit prüft Signatur und Prüfsummen mit dem eingebauten öffentlichen Schlüssel. Ungültige Pakete werden abgelehnt.

## Änderungen
Stehen bei jedem [Release](../../releases).
