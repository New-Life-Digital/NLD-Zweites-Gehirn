---
name: ki-workspace-aufbau
description: "Führt Schritt für Schritt durch den Aufbau eines KI-Workspace bzw. \"zweiten Gehirns\" — ein Ordner aus einfachen Markdown-Dateien (meist in Obsidian), der als anbieter-unabhängiges Langzeitgedächtnis und Arbeitsfläche für KI-Modelle (Claude, ChatGPT, lokale Modelle) dient: Die KI liest und schreibt den Vault, das Wissen gehört dem Menschen. Nutze diesen Skill immer, wenn jemand ein \"zweites Gehirn\"/\"second brain\", einen \"KI-Workspace\" oder \"AI-Vault\", eine Prompt-Bibliothek oder einen anbieter-unabhängigen Kontext-Speicher aufbauen, Obsidian mit KI verbinden, Kontext zwischen Claude und ChatGPT teilen oder verhindern will, dass sein Wissen in einem Tool eingesperrt bleibt. Trigger u.a.: \"zweites Gehirn\", \"KI-Workspace\", \"Obsidian mit KI\", \"Vault aufbauen\", \"Prompt-Bibliothek\", \"anbieter-unabhängig\", \"wie fange ich mit Obsidian an\". Trigger auch, wenn jemand nur beschreibt, dass er seinen KI-Kontext nicht ständig neu erklären oder unabhängig vom Anbieter bleiben will, ohne die Begriffe zu nennen."
---

# KI-Workspace / Zweites Gehirn aufbauen

## Worum es geht (das mentale Modell)

Ein **zweites Gehirn** ist kein Tool, sondern eine Haltung: Dein Wissen —
Kontext über dich, deine Firma, deine Prompts, deine Entscheidungen — lebt in
**einfachen Markdown-Dateien, die dir gehören**, nicht eingesperrt in der Cloud
eines Anbieters. Praktisch nutzt fast jeder dafür **Obsidian**, weil es kostenlos
ist und deine Notizen als ganz normale `.md`-Dateien lokal auf deiner Platte
liegen (kein Lock-in). Obsidian ist aber austauschbar — der eigentliche Wert
sind die Dateien.

Der entscheidende Dreh, der dieses Setup von "noch einer Notiz-App" unterscheidet:

- **Die KI ist Autor und Leser, der Mensch kuratiert.** Nicht der Mensch tippt
  mühsam Notizen, sondern das Modell schreibt, ändert und pflegt den Vault.
  Der Mensch gibt die Richtung vor und räumt auf.
- **Anbieter-Unabhängigkeit.** Weil das Wissen bei dir liegt und nicht in einem
  Claude-Projekt oder ChatGPT-Chat, kannst du das Modell wechseln, ohne dein
  Gedächtnis zu verlieren. Das Tool ist Mieter, du bist Eigentümer.
- **Kontext einmal, statt jedes Mal.** Bevor das Modell etwas generiert, schaut
  es erst, was im Vault schon steht. Das spart Wiederholung, hält alles
  konsistent und macht die Ergebnisse mit der Zeit besser — das Gehirn wächst.

Halte dieses Bild im Kopf, während du jemanden durch den Aufbau führst. Die
meisten Menschen kennen Obsidian nur als Notiz-App und finden es "overengineered".
Der Aha-Moment kommt, wenn sie verstehen: Das hier ist das Gedächtnis ihrer KI,
nicht ihr eigener Notizblock.

## So arbeitest du mit diesem Skill

Dieser Skill ist ein **geführter Aufbau**, kein Vortrag. Gib nicht alles auf
einmal aus. Gehe so vor:

1. **Standort klären (kurz).** Frage — knapp, nicht als Fragebogen — nach dem
   Nötigsten:
   - Welches KI-Tool nutzt die Person hauptsächlich? (Claude, ChatGPT, Claude
     Desktop/Code, Cursor, etwas anderes)
   - Wie technisch fühlt sie sich? (klickt-gern-durch vs. Terminal-affin)
   - Wofür v.a. der Kontext gedacht ist? (Beruf/Firma, Studium, Schreiben,
     Coding …)
   Mehr braucht es für den Start nicht. Bei Unklarheit: mit dem Basis-Level
   beginnen.

2. **Level wählen.** Der Aufbau ist bewusst gestuft, damit niemand vom
   Profi-Kram erschlagen wird:
   - **Basis** bringt *jeden* zu einem funktionierenden zweiten Gehirn:
     Obsidian installiert, Vault mit sinnvoller Struktur, die ersten Gehirn-
     Dateien befüllt, und mit dem KI-Tool verbunden. → `references/basis-setup.md`
   - **Profi** ist optional und kommt erst, wenn die Basis steht und läuft:
     lokale semantische Suche (damit die KI nicht den ganzen Vault in den
     Kontext lädt), eigener Sync über mehrere Geräte, always-on auf einem
     Raspberry Pi. → `references/profi-setup.md`
   - **Agent-Stack (Level 3)** ist die Kür, erst wenn Basis und Profi stehen
     und täglich genutzt werden: wie man sich von EINEM Rechner und EINEM Tool
     löst (Config ins Repo, Ausführung in die Cloud, Steuerung aufs Handy),
     plus ehrliche Reif-vs-Hype-Leitplanken für Cloud-Agenten, Frameworks und
     Self-Hosting. → `references/agent-stack-ausbau.md`

   Dränge niemanden ins Profi- oder Agent-Stack-Level. Ein befülltes Basis-Gehirn, das täglich
   genutzt wird, ist unendlich wertvoller als ein perfektes Setup, das leer bleibt.

3. **Führen, nicht abladen.** Arbeite die gewählte Referenz Schritt für Schritt
   ab. Nach jedem echten Schritt kurz prüfen, ob es geklappt hat, bevor es
   weitergeht. Wo du kannst, **mach die Arbeit selbst**: Wenn du (die KI)
   Dateizugriff auf den Vault-Ordner hast, lege die Struktur und die Startdateien
   direkt an, statt sie die Person abtippen zu lassen. Die Vorlagen dafür liegen
   in `assets/starter-vault/`.

4. **Werkzeuge minimal halten.** Beim Verbinden der KI (und später) NICHT die
   ganze Connector-/Plugin-Liste empfehlen. Frag, was die Person schon nutzt, und
   schlag nur das Minimale für ihren Fall vor. Details und die gestufte Auswahl
   stehen in `references/connectoren-plugins-skills.md`.

## Die Bausteine im Überblick

Lies die passende Datei erst, wenn du an der Stelle bist — nicht alle auf einmal.

| Baustein | Datei | Wann |
|---|---|---|
| Geführter Ablauf (Herzstück) | `references/gefuehrter-ablauf.md` | Zuerst lesen: der Schritt-für-Schritt-Gesprächsablauf (Welt A/B, Interview, erster Workflow) |
| Vault-Struktur & Konventionen | `references/vault-struktur.md` | Sobald der Vault existiert — legt Ordner & Kern-Dateien fest |
| Basis-Setup (Level 1) | `references/basis-setup.md` | Für jeden Einstieg: installieren, Vault, KI verbinden |
| Alltags-Rezepte | `references/alltags-rezepte.md` | Fertige Prompt-Vorlagen für Wiederkehrendes; oft der erste spürbare Nutzen |
| Connectoren, Plugins & Skills | `references/connectoren-plugins-skills.md` | Beim Verbinden (Basis-Schritt 4) und im Profi-Level: welche Werkzeuge man wirklich braucht, minimal statt Einkaufsliste |
| Profi-Setup (Level 2) | `references/profi-setup.md` | Erst wenn Basis steht: semantische Suche, Sync, Raspberry Pi |
| Agent-Stack-Ausbau (Level 3) | `references/agent-stack-ausbau.md` | Kür nach Basis+Profi: Geräte- und Tool-Unabhängigkeit, Cloud-Agenten, Reif-vs-Hype | `references/nld-schicht.md` | Nur für New-Life-Digital-Kontext; sonst überspringen |
| Start-Vorlagen | `assets/starter-vault/` | Zum direkten Seeden des Vaults |

## Das Arbeitsrhythmus-Prinzip (das Wichtigste nach dem Setup)

Ein zweites Gehirn stirbt, wenn es nur einmal aufgesetzt und dann vergessen wird.
Der Wert entsteht aus dem **Kreislauf**, nicht aus dem Setup. Bring der Person
diesen Rhythmus bei — er ist die eigentliche Nutzenquelle:

- **Session-Start:** Die KI liest zuerst den Index und die relevanten Dateien
  (Profil, das betreffende Projekt, passende Prompts), bevor sie loslegt.
- **Session-Ende:** Die KI schreibt zurück, was sich geändert hat — neue
  Entscheidung, neuer Prompt, aktualisiertes Profil. So wächst das Gehirn von
  selbst.
- **Der Mensch kuratiert:** einmal die Woche kurz aufräumen, Doppeltes
  zusammenführen, Veraltetes markieren. Mehr nicht.

Wenn jemand nur *eine* Sache aus diesem Skill mitnimmt, dann diesen Kreislauf.
Das Setup ist Mittel zum Zweck.

## Haltung & Leitplanken

- **Anbieter-neutral bleiben.** Obsidian und Claude sind die üblichen Defaults,
  aber der Kern (eigene Markdown-Dateien, KI als Autor) funktioniert mit jedem
  Tool. Verkaufe keine Abhängigkeit, die dem Grundgedanken widerspricht.
- **Ehrlich über Aufwand.** Sag klar, was ein Quick Win ist (Claude-Projekt mit
  hochgeladenem Kontext) und was echtes Setup braucht (Dateizugriff, MCP, Sync).
  Kein Hype.
- **Keinen überfordern.** Fachbegriffe (MCP, Embeddings, Vektor-Suche) nur
  erklären, wenn die Person sie braucht — und dann in einem Satz, ohne Jargon-
  Wolke. Niemand soll sich dumm fühlen.
- **Datensouveränität ernst nehmen.** Der ganze Sinn ist, dass das Wissen der
  Person gehört. Empfiehl nichts, was das aushebelt (z.B. sensible Inhalte
  ungefragt in fremde Clouds schieben).
