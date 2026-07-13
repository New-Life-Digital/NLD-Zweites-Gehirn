# Vault-Struktur & Konventionen

Ein Vault ist einfach ein Ordner voller `.md`-Dateien. Die Struktur unten ist
ein bewährter Startpunkt, kein Gesetz. Ziel: Die KI (und der Mensch) finden sich
sofort zurecht, und es gibt für jedes Thema **eine klare Quelle der Wahrheit**.

Wenn du Dateizugriff auf den Vault hast: **Lege diese Struktur direkt an** und
befülle sie aus `assets/starter-vault/`. Lass die Person nichts abtippen, was du
selbst schreiben kannst.

## Empfohlene Ordnerstruktur

```
Mein-Vault/
├── 00_Index.md          ← Landkarte + Betriebsanleitung für die KI
├── Profil/              ← Wer bin ich, meine Firma, Ziele, Schreibstil
│   ├── ueber-mich.md
│   ├── firma.md         (optional)
│   └── schreibstil.md   (optional)
├── Prompts/             ← Wiederverwendbare Prompt-"Rezepte"
├── Wissen/              ← Dauerhaftes Wissen, Referenzen, Notizen
├── Projekte/            ← Ein Ordner/Datei pro Projekt (aktiver Kontext)
├── Entscheidungen/      ← Was wurde entschieden — und warum
└── Inbox/               ← Schnelle Notizen, Rohmaterial, "später einsortieren"
```

Für die meisten Menschen ist das mehr als genug. Erweitere erst, wenn ein
echter Bedarf da ist — leere Ordner sind Ballast.

## Die Kern-Dateien und wozu sie da sind

**`00_Index.md` — die wichtigste Datei.** Sie ist gleichzeitig Landkarte *und*
Betriebsanleitung für die KI. Hier steht, wie der Vault aufgebaut ist, wo was
liegt, und — entscheidend — **die Anweisung an das Modell**: "Lies zu
Session-Beginn diese Datei und die relevanten Kontext-Dateien; schreib zum Ende
zurück, was sich geändert hat." Diese Datei ist das, worauf du ein KI-Tool als
Erstes ansetzt.

**`Profil/ueber-mich.md` — der immer-gültige Kontext.** Wer die Person ist, was
sie tut, ihre Ziele, wichtige Rahmenbedingungen. Das ist der Kontext, den die KI
*immer* kennen sollte, egal woran gerade gearbeitet wird.

**`Prompts/` — die Rezeptsammlung.** Jede Datei ein wiederverwendbarer Prompt
für eine wiederkehrende Aufgabe (z.B. "LinkedIn-Post aus Rohnotiz",
"Meeting-Notiz zusammenfassen"). Das ist oft der erste Ort, an dem der Nutzen
sofort spürbar wird — deshalb ein guter früher Quick Win.

**`Entscheidungen/` — das Warum-Gedächtnis.** Kurze Einträge: Was wurde
entschieden, wann, warum, welche Alternativen verworfen. Das verhindert, dass
die KI (und der Mensch) drei Wochen später dieselbe Frage neu aufrollt.

**`Projekte/` — der aktive Arbeitskontext.** Pro Projekt eine Datei/ein Ordner
mit Ziel, Stand, offenen Punkten. Das lädt die KI zusätzlich zum Profil, wenn an
diesem Projekt gearbeitet wird.

**`Wissen/` und `Inbox/`** sind selbsterklärend: dauerhaftes Wissen bzw.
Zwischenablage für Rohes, das noch einsortiert werden will.

## Namens- & Ordnungs-Konventionen (leichtgewichtig)

- **Sprechende Dateinamen in Kleinbuchstaben mit Bindestrich:**
  `linkedin-post-aus-rohnotiz.md`, nicht `Neue Notiz 3.md`. Die KI findet
  Themen so viel zuverlässiger.
- **Eine Quelle der Wahrheit pro Thema.** Wenn ein Thema an zwei Stellen lebt,
  driften sie auseinander und die KI bekommt Widersprüche. Lieber
  zusammenführen und an einer Stelle pflegen.
- **`00_`, `01_`-Präfixe** nur für die wenigen Dateien, die oben in der Liste
  stehen sollen (v.a. der Index). Nicht übertreiben.
- **Optionales Frontmatter** (die `--- ... ---`-Kopfzeile) für Metadaten wie
  Stand-Datum oder Status. Nützlich, aber kein Muss für den Start.

## Anti-Pattern (woran zweite Gehirne sterben)

- **Perfektionismus vor Inhalt.** Ein leerer, perfekt strukturierter Vault ist
  wertlos. Lieber schnell befüllen und die Struktur wachsen lassen.
- **Der Mensch tippt alles selbst.** Widerspricht dem Kernprinzip. Die KI soll
  schreiben, der Mensch kuratiert.
- **Zu viele Ordner zu früh.** Jeder leere Ordner ist eine Entscheidung, die
  aufgeschoben wurde. Starte klein.
