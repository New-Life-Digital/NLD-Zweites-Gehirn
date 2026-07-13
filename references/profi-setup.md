# Profi-Setup (Level 2) — die Power-Ups

Nur relevant, wenn die Basis steht und genutzt wird. Diese drei Bausteine sind
**unabhängig voneinander** — man kann einzeln nachrüsten, was gerade drückt.
Nicht alles auf einmal. Ordne nach dem tatsächlichen Schmerzpunkt der Person.

> Hinweis zu konkreten Tools: Plugin- und MCP-Namen ändern sich schnell. Die
> Architektur unten bleibt stabil; die konkreten Werkzeuge bitte kurz auf ihren
> aktuellen Stand prüfen (Obsidian-Community-Plugins, MCP-Verzeichnis), statt
> veraltete Namen blind zu übernehmen.

---

## Baustein A — Lokale semantische Suche (der Token-Sparer)

**Das Problem, das es löst:** Wenn der Vault wächst, ist es unpraktisch und
teuer, bei jeder Anfrage *alles* in den Kontext des Modells zu laden. Die Lösung
ist Retrieval: Die KI holt sich nur die **wenigen wirklich relevanten Notizen**,
statt den ganzen Vault.

**Wie es funktioniert (in einfach):** Jede Notiz wird in einen "Bedeutungs-
Fingerabdruck" (ein *Embedding*, ein Zahlenvektor) umgerechnet und in einem
lokalen Index gespeichert. Kommt eine Frage, wird auch sie in so einen
Fingerabdruck übersetzt, und der Index liefert die inhaltlich ähnlichsten
Notizen zurück — ganz ohne dass die KI selbst lange suchen muss. Entscheidend:
**"lokal" heißt, die Embeddings werden auf dem eigenen Gerät berechnet** — die
Notizen verlassen den Rechner nicht.

**Umsetzungswege, von einfach zu mächtig:**

1. **Obsidian-Plugin mit lokaler semantischer Suche.** Es gibt Community-Plugins,
   die genau das im Vault machen (semantischer Index über die Notizen, lokal
   berechnet). Der niedrigschwelligste Weg, weil alles in Obsidian bleibt.
   Aktuelle Plugin-Namen kurz im Community-Verzeichnis prüfen.
2. **Ein semantischer/RAG-MCP-Server auf den Vault-Ordner.** Ein kleiner
   Dienst, der den Vault indexiert (lokales Embedding-Modell, z.B. über eine
   lokale Modell-Runtime; dazu ein lokaler Vektor-Speicher) und der KI ein
   Werkzeug wie `notizen_suchen` anbietet. Das ist der sauberste, tool-
   unabhängige Weg: Jedes MCP-fähige KI-Tool kann den Vault dann semantisch
   abfragen. Mehr Setup, dafür maximal flexibel.
3. **Minimum ohne Semantik — Dateisystem-MCP.** Gibt der KI nur Lese-/
   Schreibzugriff auf die Dateien, ohne semantische Suche. Für kleine Vaults oft
   schon genug; die KI grept sich dann selbst durch. Ein pragmatischer
   Zwischenschritt, bevor man den Embedding-Aufwand betreibt.

**Empfehlung:** Bei einem kleinen Vault mit Baustein 3 oder gar nichts starten.
Semantische Suche lohnt sich erst spürbar, wenn der Vault so groß wird, dass
"lad einfach alles" nicht mehr trägt. Kein Setup um des Setups willen.

---

## Baustein B — Eigener Sync über mehrere Geräte

**Das Problem:** Der Vault liegt auf einem Gerät, aber man will von Laptop *und*
Handy *und* Arbeitsrechner ran — mit demselben Gehirn.

**Optionen, von einfach zu souverän:**

- **Beliebiger Cloud-Speicher (kostenlos, easy).** Vault-Ordner in Google Drive,
  OneDrive, iCloud oder Dropbox legen. Funktioniert für Desktop-Geräte gut.
  *Caveat:* Auf dem Handy sind Obsidian + externe Cloud-Ordner manchmal zickig —
  hier lieber Syncthing oder den offiziellen Sync.
- **Syncthing (kostenlos, ohne fremde Cloud).** Peer-to-peer-Sync direkt
  zwischen den eigenen Geräten, kein Dritter dazwischen. Ideal, wenn
  Datensouveränität wichtig ist. Etwas mehr Einrichtung, dafür maximale Kontrolle.
- **Offizieller Obsidian Sync (wenige € / Monat).** Ende-zu-Ende-verschlüsselt,
  null Bastelei, funktioniert auch mobil zuverlässig. Der bequeme Weg, wenn ein
  paar Euro okay sind.
- **Git-basiert (Obsidian-Git-Plugin).** Der Vault wird ein Git-Repository →
  versionierte Historie des ganzen Gehirns (nichts geht je verloren, alles
  nachvollziehbar). Braucht Git-Grundwissen, ist aber für technische Menschen der
  robusteste Weg.

**Empfehlung:** Wer's einfach will → Cloud-Ordner oder Obsidian Sync. Wer Wert
auf Souveränität/Historie legt → Syncthing oder Git.

---

## Baustein C — Always-on auf dem Raspberry Pi (das Endgame)

**Das Problem:** Das Gehirn hängt am Laptop. Ist der aus, ist das Gehirn weg.

**Die Idee:** Ein kleiner, dauerhaft laufender Rechner (ein Raspberry Pi reicht)
wird die Heimat des Vaults. Alle Endgeräte greifen darauf zu, und optional läuft
dort auch der semantische MCP-Server aus Baustein A — dann kann die KI von jedem
Gerät aus dasselbe, immer erreichbare Gehirn abfragen.

**Grober Bauplan:**
1. Vault auf dem Pi ablegen.
2. Sync einrichten (Syncthing oder Git eignen sich hier besonders gut, weil sie
   ohne fremde Cloud auskommen).
3. Optional den semantischen MCP-Server auf dem Pi laufen lassen, erreichbar im
   Heimnetz (bei Zugriff von außen unbedingt absichern — VPN/Tunnel, nicht
   ungeschützt ins Internet stellen).

**Wann sinnvoll:** Wenn jemand ernsthaft geräteübergreifend und unabhängig
arbeiten will und Spaß an ein bisschen Self-Hosting hat. Für die meisten ist das
Kür, nicht Pflicht — ehrlich so benennen.

---

## Reihenfolge-Empfehlung fürs Profi-Level

1. Zuerst **Sync** (Baustein B) — löst den häufigsten realen Schmerz
   (mehrere Geräte) und ist am wenigsten Aufwand.
2. Dann **semantische Suche** (Baustein A) — sobald der Vault groß genug ist,
   dass sich Retrieval lohnt.
3. **Raspberry Pi** (Baustein C) zuletzt — als bewusstes Souveränitäts-Projekt.
