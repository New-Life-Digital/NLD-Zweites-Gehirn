# Connectoren, Plugins & Skills (was man wirklich braucht)

Diese Referenz hilft dir (der KI), der Person die **minimale** Werkzeug-Ausstattung
für ihr zweites Gehirn zu empfehlen, nicht eine Einkaufsliste. Der Sinn eines
zweiten Gehirns ist Einfachheit und Souveränität. Jeder zusätzliche Connector
kostet Setup-Zeit, Kontext-Budget und Angriffsfläche. Weniger ist hier fast
immer mehr.

> Hinweis: Konkrete Plugin- und MCP-Namen ändern sich schnell. Die Architektur
> unten bleibt stabil. Namen bitte kurz im Obsidian-Community-Verzeichnis bzw.
> im MCP-Verzeichnis auf den aktuellen Stand prüfen, statt veraltete blind zu
> übernehmen.

## Das mentale Modell: drei Verbindungs-Schichten

Ein zweites Gehirn braucht höchstens drei Arten von Verbindung, und die meisten
starten nur mit der ersten:

1. **Dateizugriff (Pflicht).** Die KI muss den Vault lesen und schreiben können.
   Ohne das ist es nur eine Notiz-App.
2. **Semantische Suche (optional).** Damit die KI bei einem großen Vault nur die
   relevanten Notizen holt, statt alles in den Kontext zu laden. Lohnt erst ab
   mittlerer Größe.
3. **Kontext-Quellen (optional).** Mail, Kalender, Aufgaben in den Vault ziehen.
   Nur, wenn die Person diese Tools aktiv nutzt und einen konkreten Workflow hat.

Dazu kommen Obsidian-Plugins, die den Vault selbst besser machen. Die sind Kür.

## Die Regel zuerst (immer anwenden)

Frag die Person, **was sie schon nutzt** (welches KI-Tool, welche Mail/Kalender,
Obsidian ja/nein). Empfiehl dann nur, was in **ihrem** Fall einen echten Zweck
hat. Kein Connector ohne Grund. Das ist dieselbe Anti-Hype-Haltung wie beim
Vault selbst: erst der Schmerz, dann das Werkzeug.

## Minimal (Basis-Level) — das reicht zum Start

- **Dateizugriff:** In Claude am Desktop den Vault-Ordner verbinden ("Ordner
  hinzufügen"), oder ein **Filesystem-MCP** (offiziell von Anthropic). Wichtig
  und beruhigend: Es sieht nur die Ordner, die man explizit freigibt, sonst
  nichts auf der Platte.
- **Backup:** das **Obsidian-Git-Plugin** (macht den Vault zu einem versionierten
  Git-Repo, nichts geht je verloren). Bei einem gehosteten Remote liegt das
  Gehirn zusätzlich sicher außerhalb des einen Rechners.

Mehr braucht ein frisches Gehirn nicht. Wirklich nicht.

## Wachstum (Profi-Level) — wenn der Vault größer wird

- **Semantische Suche:** entweder das **Smart-Connections-Plugin** (rechnet die
  Embeddings lokal in Obsidian) oder ein **semantischer/RAG-MCP** auf den
  Vault-Ordner (vault-mcp-Klasse). Erst nötig, wenn "lad einfach alles" nicht
  mehr trägt.
- **Strukturierter Obsidian-Zugriff:** ein **Obsidian-MCP-Server** (z.B.
  mcp-obsidian oder obsidian-mcp-server), wenn die KI gezielt mit Tags,
  Frontmatter und Templates arbeiten soll, statt nur mit rohen Dateien.
- **Sync über Geräte:** Obsidian Sync (bequem, Ende-zu-Ende-verschlüsselt) oder
  Git/Syncthing (souveräner, ohne fremde Cloud).

## Kontext-Quellen (optional, nur was aktiv genutzt wird)

- **Gmail-, Google-Calendar-, Slack-MCP** und ähnliche, um echten Kontext
  hereinzuziehen (Meeting-Notizen aus dem Kalender, Fakten aus Mails). Nur
  einbauen, wenn die Person das Tool wirklich nutzt und einen konkreten
  Workflow hat, nicht auf Verdacht.
- **DSGVO/DACH-Hinweis:** Bei sensiblen Inhalten (Personendaten, Kundeninterna)
  bewusst entscheiden, was an fremde Cloud-Connectoren geht. Sensible Vaults
  oder Ordner separat halten und dem Dateizugriff **nicht** freigeben.

## Obsidian-Plugins für den Vault selbst (Kür)

Templater (Vorlagen), Dataview (Abfragen über Notizen), Calendar (Tagesnotizen).
Angenehm, aber kein Muss, und kein Grund, den Vault mit Plugins zuzumüllen. Erst
einbauen, wenn ein konkreter Bedarf da ist.

## Skills

- **Dieser Skill (ki-workspace-aufbau)** führt den Aufbau selbst durch.
- **Alltags-Rezepte** als eigene Prompt-Dateien im Vault (siehe
  `alltags-rezepte.md`, falls vorhanden), damit wiederkehrende Aufgaben ein festes
  Rezept haben.
- **Level 3 (agent-stack-ausbau)** für alle, die später geräte- und
  tool-unabhängig arbeiten wollen.

## Anti-Pattern

- Die ganze Connector-Liste auf einmal empfehlen. Das überfordert und bläht das
  Setup auf, bevor es genutzt wird.
- Semantische Suche oder einen MCP-Server bei einem winzigen Vault. Unnötiger
  Aufwand, solange "lad alles" noch problemlos trägt.
- Sensible Kundendaten ungefragt an Cloud-Connectoren hängen. Widerspricht dem
  ganzen Souveränitäts-Gedanken.

## Empfohlener Einstieg in einem Satz

Vault plus Dateizugriff plus Git-Backup. Alles andere kommt erst, wenn ein
echter Schmerz danach verlangt.
