# Basis-Setup (Level 1) — vom Nichts zum funktionierenden zweiten Gehirn

Ziel dieses Levels: Die Person hat am Ende einen echten Vault mit Struktur und
ersten befüllten Dateien, **verbunden mit ihrem KI-Tool**, und kennt den
täglichen Arbeitsrhythmus. Kein Profi-Kram. Das reicht für 90 % des Nutzens.

Führe Schritt für Schritt. Prüfe nach jedem Schritt kurz, ob es geklappt hat.

## Schritt 1 — Obsidian installieren und einen Vault anlegen

1. Obsidian von **obsidian.md** herunterladen (kostenlos, für Windows, macOS,
   Linux; App auch für iOS/Android). Falls die Version/Details relevant sind:
   kurz auf obsidian.md nachsehen, statt aus dem Gedächtnis zu raten.
2. Obsidian öffnen → **"Create new vault"** → einen Namen und einen Speicherort
   wählen. Wichtig fürs Verständnis: **Ein Vault ist einfach ein Ordner auf der
   Festplatte.** Wer das begreift, versteht sofort, warum das Ganze
   anbieter-unabhängig ist — es sind nur Dateien.
3. Tipp zum Speicherort: einen Ordner wählen, der später leicht synchronisiert
   werden kann (siehe Profi-Setup), z.B. innerhalb eines Cloud-Ordners — aber
   das ist optional und kann später kommen.

Wenn du (die KI) direkten Dateizugriff auf den Rechner der Person hast, kannst
du den Vault-Ordner auch selbst anlegen und Obsidian nur noch "darauf zeigen"
lassen.

## Schritt 2 — Struktur und Startdateien anlegen

Folge `references/vault-struktur.md` für die Ordnerstruktur und die Kern-Dateien.

**Bevorzugter Weg (wenn du Dateizugriff hast):** Kopiere die Vorlagen aus
`assets/starter-vault/` direkt in den Vault-Ordner. Damit stehen Index, Profil,
ein Beispiel-Prompt, eine Beispiel-Entscheidung und die Ordner sofort.

**Ohne Dateizugriff:** Lass die Person die Ordner in Obsidian anlegen und gib
ihr den Inhalt der Kern-Dateien zum Einfügen — aber halte es kurz, priorisiere
`00_Index.md` und `Profil/ueber-mich.md`.

## Schritt 3 — Das Profil befüllen (der erste echte Kontext)

Das ist der Moment, in dem das Gehirn "seins" wird. Interviewe die Person kurz
und **schreib das Profil für sie** in `Profil/ueber-mich.md`:
- Wer bist du, was machst du beruflich/privat, woran arbeitest du gerade?
- Was sind deine Ziele in den nächsten Monaten?
- Gibt es Rahmenbedingungen, die die KI immer kennen sollte (Ton, No-Gos,
  wichtige Namen, Fachgebiet)?

Halte es konkret und ehrlich. Ein gutes Profil ist der Unterschied zwischen
generischen und maßgeschneiderten KI-Antworten.

## Schritt 4 — Den Vault mit dem KI-Tool verbinden

Hier gibt es zwei Wege. Wähle nach dem Tool und dem Technik-Level der Person.

### Weg A — Quick Win: Kontext hochladen (für Claude-Projekte / ChatGPT)

Der schnellste spürbare Erfolg, ohne jede Technik:
1. In Claude ein **Projekt** anlegen (bzw. bei ChatGPT einen eigenen GPT / einen
   Projekt-Space, je nach aktueller Produktlage).
2. Die Kern-Dateien (mindestens `00_Index.md` und `Profil/ueber-mich.md`, dazu
   relevante Prompts) als Projekt-Wissen hochladen oder hineinkopieren.
3. Fertig: Die KI kennt ab jetzt in jedem Chat dieses Projekts den Kontext.

**Vorteil:** Sofort, null Setup. **Grenze:** Manuelle Synchronisation — wenn sich
der Vault ändert, muss man neu hochladen. Und es ist an *einen* Anbieter
gebunden. Deshalb ist das der Einstieg, nicht das Ziel.

### Weg B — Das echte Gehirn: der KI direkten Dateizugriff geben

Damit die KI den Vault *lesen und schreiben* kann (der eigentliche Kreislauf),
braucht sie Dateizugriff auf den Vault-Ordner. Übliche Wege:
- **Claude Desktop / Claude Code / Cursor** o.Ä. mit Zugriff auf den lokalen
  Ordner — direkt auf den Vault-Ordner zeigen lassen.
- **Ein Dateisystem-MCP** (Model-Context-Protocol-Server), der der KI ein
  Fenster in den Vault-Ordner gibt. MCP in einem Satz: eine Standard-
  Schnittstelle, über die ein KI-Tool sicher auf Werkzeuge und Dateien zugreift.
  Details und konkrete Einrichtung stehen im Profi-Setup.

**Vorteil:** Jetzt kann die KI selbst schreiben und pflegen — das Gehirn wächst
von allein. Das ist das Setup, auf das alles hinausläuft.

> Merke für die Empfehlung: Weg A für den sofortigen Aha-Moment, Weg B als Ziel.
> Viele starten mit A und wachsen in B hinein.

## Schritt 5 — Den Arbeitsrhythmus etablieren

Das Setup ist nur die halbe Miete. Bring der Person den Kreislauf bei (steht auch
in der SKILL.md, hier für den konkreten Vollzug):

- **Zu Session-Beginn:** die KI zuerst `00_Index.md` + relevante Dateien lesen
  lassen ("Lies erst meinen Vault-Index und mein Profil, bevor du antwortest").
- **Zu Session-Ende:** die KI zurückschreiben lassen ("Trag die Entscheidung
  von heute in `Entscheidungen/` ein und aktualisiere das Projekt").
- **Wöchentlich kurz kuratieren:** Doppeltes zusammenführen, Veraltetes markieren.

Mach diesen ersten Kreislauf einmal gemeinsam durch — lass die KI eine echte,
kleine Aufgabe der Person erledigen und danach ins Gehirn zurückschreiben. Der
Groschen fällt beim Machen, nicht beim Erklären.

## Wann Level 2?

Erst wenn die Basis steht *und* täglich genutzt wird. Typische Auslöser für den
Wechsel zum Profi-Setup (`references/profi-setup.md`):
- Der Vault wird groß und es ist unpraktisch/teuer, alles in den Kontext zu laden
  → **lokale semantische Suche**.
- Die Person will von mehreren Geräten aus arbeiten → **Sync**.
- Sie will ein always-on-Gehirn, das nicht am Laptop hängt → **Raspberry Pi**.
