# Agent-Stack-Ausbau (Level 3) — vom Vault zum geräteunabhängigen Agenten

**Optionales Aufbaulevel nach Basis und Profi.** Kommt erst, wenn Vault, Sync/Backup und (bei Bedarf) semantische Suche stehen. Adressiert die nächste Frage nach dem zweiten Gehirn: Wie löse ich mich von EINEM Rechner und EINEM Tool, ohne mich in Hype oder neue SaaS zu verrennen?

Recherche-Grundlage: `00_NLD-OS/Claude-Setup/AI-Agenten-Stack-2026-Report.md` (Stand 2026-07-12). Konkrete Feature-Namen und Limits ändern sich schnell, deshalb Architektur lehren, Namen bei Umsetzung kurz gegenprüfen.

## Das mentale Modell

Der Hebel ist keine weitere App, sondern eine Verlagerung in drei Achsen:

- **Config ins Repo** statt ins Home-Verzeichnis. Nur was versioniert und committet ist (Kontext-Datei, Tool-Config, Skills, Agenten, Hooks), reist mit in Cloud-Sessions. Lokale User-Config bindet ans Gerät.
- **Ausführung in die Cloud** statt auf den einen PC. Cloud- bzw. Remote-Sessions laufen weiter, wenn das Gerät aus ist, und sind vom Handy erreichbar.
- **Steuerung aufs Handy** statt an den Schreibtisch. Monitoring und Freigaben (Human-in-the-loop) gehen mobil, die Arbeit läuft im Hintergrund.

Wer diese drei verinnerlicht, versteht sofort, warum "noch ein Tool kaufen" fast nie die Antwort ist.

## Reihenfolge (nach Schmerz, nicht nach Coolness)

1. **Config-Portabilität zuerst.** Setup pro Projekt ins Repo. Größter Hebel, null Kosten, löst die Gerätebindung direkt. Ohne diesen Schritt bringen alle folgenden wenig.
2. **Cloud-/Remote-Sessions** fürs geräteunabhängige Arbeiten und Monitoring vom Handy.
3. **Always-on-Host** (kleiner VPS im privaten Netz, z.B. Tailscale) für Hintergrund-Agenten. Ideal, wenn ohnehin ein Vault-/MCP-Host geplant ist: ein Server, mehrere Jobs.
4. **Geplante Jobs** (Cloud-Cron-Routinen oder Headless-Runs per Cron) für Wiederkehrendes. Für sub-stündliche oder stark verkettete SaaS-Automation bleibt eine No-Code-Plattform (n8n) überlegen.

## Ehrliche Leitplanken (das Wichtigste)

- **Reif nutzen:** geräteunabhängige Sessions, Headless-Runs mit harten Budget-Limits, das MCP-Tool-Oekosystem, EIN Haupt-Agent der an WENIGE Spezialisten delegiert.
- **Unreif parken:** Multi-Agent-Frameworks (oft experimentell, teuer, buggy), das Sammeln fremder Skills (Benchmarks zeigen: die große Mehrheit bringt nichts), Self-Hosting der Modell-Inferenz (wirtschaftlich erst bei sehr hohem Volumen).
- **Kalibrierung:** Autonome Agenten schaffen in realistischen Bueroaufgaben nur einen Bruchteil vollständig allein. Sandbox-bare Arbeit (Code, Recherche) darf unbeaufsichtigt laufen. Agenten mit Schreibrechten auf Mail, Dateien, Geld brauchen Guardrails und Handy-Freigabe.
- **Engpass ist Integration, nicht das Modell.** Genau da liegt für NLD der verkaufbare Wert.

## DACH/DSGVO-Schicht

Inferenz läuft praktisch immer über eine Cloud-API (US-Anbieter, Schrems II beachten: SCC, Transfer Impact Assessment, dokumentieren). Was man self-hosten kann und sollte, ist die Orchestrierung: Agent-Host und semantischer Vault-Zugriff auf einem EU-Server (z.B. deutsches Rechenzentrum), mit Pfad-Allowlisting und Audit-Log der Tool-Aufrufe. So bleibt die Steuerung souverän, während nur die Rechenleistung extern ist.
