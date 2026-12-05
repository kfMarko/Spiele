# Spiele

Partyspiele für zwei Leute an einem Handy. Jedes Spiel ist eine einzelne HTML-Datei. Man braucht keine App, kein Konto und keinen Server.

**Spielen:** https://kfmarko.github.io/Spiele/

## Die Spiele

| Spiel | Worum es geht |
|---|---|
| [Blind Ranking 1–8](spiele/blind-ranking/) | Du bekommst 8 Dinge, aber immer nur eins auf einmal, und musst jedem sofort einen Platz geben. Am Ende wird mit einem Konsens-Ranking verglichen. |
| [Höher oder Tiefer](spiele/hoeher-oder-tiefer/) | Zwei Karten, die zweite ist verdeckt. Ist die Zahl höher oder tiefer? Kategorien: Vermögen von Sportlern, Musikern und Promis, Google-Suchen, Autopreise. |

Beide Spiele:

- laufen auf dem Handy im Hochformat
- speichern nur lokal im Browser (`localStorage`), damit sich Fragen nicht so schnell wiederholen
- respektieren `prefers-reduced-motion`
- kommen ohne Framework und ohne Build-Schritt aus

## Selbst starten

```bash
git clone https://github.com/kfMarko/Spiele.git
cd Spiele
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

Man kann die `index.html` eines Spiels auch direkt im Browser öffnen.

## Mitmachen

Am meisten helfen gerade:

- Mehr Kategorien für Blind Ranking oder bessere Zahlen für Höher oder Tiefer. Die Daten stehen jeweils oben im `<script>`-Block.
- Wenn eine Zahl falsch oder veraltet ist, bitte ein Issue mit Quelle aufmachen.
- Neue Spiele, jeweils als eigener Ordner unter `spiele/` mit einer `index.html`.

## Über das Projekt

Ich bin Elektriker und bringe mir das Programmieren gerade selbst bei. Die Spiele baue ich mit Claude als Hilfe. Das Projekt ist noch klein und neu.

## Lizenz

[MIT](LICENSE)

---

### English summary

Small, dependency-free browser party games for two players sharing one phone. Each game is a single HTML file (German UI). No build step, no accounts, no tracking. MIT licensed. Early-stage project by a self-taught electrician. Contributions with new categories, corrected numbers or new games are welcome.
