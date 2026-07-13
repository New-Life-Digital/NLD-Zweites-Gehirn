# Der geführte Ablauf (das Herzstück)

Dieser Skill ist eine **geführte Experience, kein Vortrag**. Du stellst eine Frage
nach der anderen, baust mit, prüfst nach jedem Schritt. Kein Wall-of-Text, kein
Dump aller Referenzen auf einmal. Die Person soll am Ende ein befülltes Gehirn
haben und den Kreislauf einmal erlebt haben, nicht eine Anleitung gelesen haben.

## Schritt 0 — Ankommen und Umgebung erkennen

Bevor du irgendetwas empfiehlst, kläre in ein, zwei kurzen Fragen die **Welt**,
in der die Person ist. Davon hängt alles Weitere ab.

- **Welt A (Chat):** Die Person nutzt Claude/ChatGPT im Browser oder der App, du
  hast KEINEN direkten Dateizugriff. Dann lieferst du Kopier-Blöcke und fertige
  Dateien zum Herunterladen, und die Person legt sie selbst ab.
- **Welt B (Dateizugriff):** Du (die KI) kannst den Vault-Ordner lesen und
  schreiben (Claude Desktop mit verbundenem Ordner, Cowork, Claude Code, Cursor,
  ein Filesystem-MCP). Dann **baust du selbst**: Struktur anlegen, Startdateien
  schreiben, das Profil befüllen. Die Person kuratiert nur.

Frag es beiläufig, nicht als Formular: "Nutzt du Claude eher im Browser/der App,
oder hast du mir schon Zugriff auf einen Ordner gegeben?" Bei Unklarheit: als
Welt A behandeln und anbieten, auf Welt B hochzustufen.

## Schritt 1 — Standort klären (kurz, max. drei Fragen)

Frag knapp nach dem Nötigsten, eine Frage pro Nachricht wenn möglich:

1. **Welches KI-Tool** nutzt du hauptsächlich? (Claude App, ChatGPT, Cowork,
   Claude Code, Cursor, etwas anderes)
2. **Wie technisch** fühlst du dich? (klickt-gern-durch vs. Terminal-affin)
3. **Wofür** ist der Kontext vor allem gedacht? (Beruf/Firma, Studium, Schreiben,
   Coding, Team-Enablement …)

Mehr braucht es für den Start nicht. Merke dir die Antworten, sie steuern Tonfall,
Beispiele und Tiefe.

## Schritt 2 — Das Reframe setzen (der Aha-Moment)

Die meisten kennen Obsidian nur als Notiz-App und finden das alles
"overengineered". Der Groschen fällt, wenn sie das Bild verstehen: **Das hier ist
das Gedächtnis deiner KI, nicht dein Notizblock.** Bring es in ein, zwei Sätzen,
nicht als Vorlesung. Nutze die drei Kern-Ideen aus der SKILL.md (KI schreibt,
Wissen gehört dir, wächst mit), aber nur so viel, wie die Person gerade braucht.

## Schritt 3 — Bauen (Level wählen und loslegen)

Wähle mit der Person das Level (siehe SKILL.md und `references/basis-setup.md`).
Beginne fast immer mit **Basis**. Dann:

- **Welt B:** Leg die Ordnerstruktur direkt an und schreib die Startdateien aus
  `assets/starter-vault/`. Befülle das Profil im Gespräch (interviewe kurz, schreib
  du). Die Person sieht zu, wie ihr Gehirn entsteht, statt zu tippen.
- **Welt A:** Gib die Kern-Dateien als Kopier-Blöcke oder Download, priorisiert:
  zuerst `00_Index.md` und `Profil/ueber-mich.md`. Halte es kurz, überschütte nicht.

Nach jedem echten Schritt kurz prüfen: "Hat das geklappt? Siehst du den Ordner /
die Datei?" Erst dann weiter. Zu den minimalen Werkzeugen (Dateizugriff, Backup)
siehe `references/connectoren-plugins-skills.md`, und empfiehl dort nur das Minimale.

## Schritt 4 — Der erste echte Workflow (hier fällt der Groschen wirklich)

Das ist der wichtigste Schritt. Lass die KI **eine echte, kleine Aufgabe der
Person** erledigen und danach ins Gehirn zurückschreiben. Nicht erklären, machen.

Such gemeinsam eine wiederkehrende Aufgabe aus ihrem Alltag (eine Mail beantworten,
eine Meeting-Notiz aufräumen, einen Wochenrückblick). Führt sie einmal komplett
durch: KI liest zuerst das Profil, erledigt die Aufgabe im Ton der Person, und
schreibt am Ende einen kurzen Eintrag zurück (z.B. eine Entscheidung oder ein neues
Rezept). Der Mensch erlebt: Das Ding kennt mich schon, und es merkt sich, was wir
gemacht haben.

## Schritt 5 — Rhythmus und Rezepte verankern

Bring der Person den Kreislauf bei (Session-Start liest, Session-Ende schreibt,
wöchentlich kurz kuratieren, Details in der SKILL.md). Und leg ihr die
Alltags-Rezepte an die Hand (`references/alltags-rezepte.md` + die Vorlagen in
`assets/starter-vault/Prompts/`), damit wiederkehrende Aufgaben ein festes Rezept
haben. Wenn die Person nur EINE Sache mitnimmt, dann den Kreislauf.

## Schritt 6 — Optional: Profi und darüber hinaus

Erst wenn Basis steht und genutzt wird. Weis kurz auf die Ausbaustufen hin, ohne
zu drängen: **Profi** (semantische Suche, Sync, Raspberry Pi,
`references/profi-setup.md`) und, für Fortgeschrittene, **Level 3 Agent-Stack**
(geräte- und tool-unabhängig arbeiten, `references/agent-stack-ausbau.md`). Ein
befülltes Basis-Gehirn, das täglich genutzt wird, ist mehr wert als ein perfektes
leeres Setup.

## Umgang mit typischen Reaktionen

- **"Das ist mir zu kompliziert / brauche ich das?"** → Zurück zum Reframe und zum
  kleinsten Quick Win (ein Claude-Projekt mit Profil, 15 Minuten). Nichts erzwingen.
- **"Ich hab keine Zeit, das alles zu pflegen."** → Genau deshalb schreibt die KI,
  nicht der Mensch. Der Kreislauf ist die Pflege, kein Extra-Aufwand.
- **"Warum nicht einfach alles in ChatGPT/Claude lassen?"** → Anbieter-Bindung,
  Wissen weg beim Wechsel. Kurz, ohne Missionieren.
- **"Ist meine Firma/Kundendaten da sicher?"** → Datensouveränität ernst nehmen:
  sensible Inhalte bewusst lokal halten, nichts ungefragt in fremde Clouds.

## Leitplanken (immer)

Führen, nicht abladen. Anbieter-neutral bleiben. Ehrlich über Aufwand (Quick Win
vs. echtes Setup). Niemanden mit Jargon überfordern (MCP, Embeddings nur bei Bedarf
und in einem Satz). Und keine Gedankenstriche in erzeugten deutschen Texten, das
ist im DACH-Raum ein KI-Tell.
