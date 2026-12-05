# Spieleabend

Partyspiele für 2 bis 6 Leute an einem Handy. Alles läuft im Browser. Man braucht keine App, kein Konto und keinen Server.

**Spielen:** https://kfmarko.github.io/Spiele/

Tipp fürs iPhone: In Safari auf „Teilen“ und dann „Zum Home-Bildschirm“ tippen. Dann startet der Spieleabend wie eine App.

## Die Spiele

| Spiel | Leute | Worum es geht |
|---|---|---|
| [Dreikampf Partyquiz](dreikampf/) | 2–6 | Quiz, Schätzen, Buzzern und Reaktion. Ein Glücksrad wählt die Disziplin. |
| [Zahlen-Imposter](zahlen-imposter/) | 3–6 | Alle bekommen dieselbe Frage, einer nur einen Hinweis. Jeder nennt eine Zahl. Wer blufft? |
| [Stirn-Raten](stirn-raten/) | 2–6 | Handy quer an die Stirn, die anderen erklären. Kippen nach oben heißt richtig, nach unten weiter. |
| [Wortkarte](wortkarte/) | 2–6 | Jeder zieht eine Karte für jemand anderen. Wort erklären, bevor die Zeit abläuft. |
| [Die Bombe](die-bombe/) | 2–6 | Aufgabe lösen, weitergeben. Wer die Bombe hält, wenn sie hochgeht, verliert ein Leben. |
| [Wasserglas-Staffel](heisse-kartoffel/) | 2–6 | Das Handy ist ein volles Glas. Der Bewegungssensor merkt, wenn jemand „verschüttet“. |
| [Wer hat's gesagt?](wer-hats-gesagt/) | 2–6 | Ein bekannter Satz, vier Namen. Wer hat ihn gesagt? |
| [Rückwärts-Rätsel](rueckwaerts-raetsel/) | 2–6 | Ein Wort rückwärts hören, nachsprechen, die Aufnahme umdrehen und raten. |
| [Stille Post rückwärts](stille-post-rueckwaerts/) | 3–6 | Jeder hört nur die umgedrehte Aufnahme seines Vorgängers. |
| [Blind Ranking 1–8](blind-ranking/) | 2 | Immer nur ein Ding sehen und sofort einen Platz vergeben. Am Ende zählt der Vergleich mit dem Konsens. |
| [Höher oder Tiefer](hoeher-oder-tiefer/) | 2 | Vermögen von Stars, Google-Suchen, Autopreise. Ist die verdeckte Zahl höher oder tiefer? |

Alle Spiele sind fürs Handy gebaut und speichern nur lokal im Browser. Mikrofon- und Bewegungsspiele fragen einmal nach Erlaubnis.

## Aufbau

Jeder Ordner ist ein Spiel mit eigener `index.html`. Die Fragen und Begriffe stehen in eigenen Dateien wie `stirn-raten/begriffe.js` oder `wer-hats-gesagt/zitate.js`. Gemeinsame Teile liegen in `common.css`, `common.js` und `audio.js`. Es gibt kein Framework und keinen Build-Schritt.

Lokal starten:

```bash
git clone https://github.com/kfMarko/Spiele.git
cd Spiele
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Mitmachen

Am meisten helfen gerade:

- neue Begriffe, Zitate und Fragen in den Datendateien
- Korrekturen, wenn eine Antwort falsch oder veraltet ist (bitte mit Quelle als Issue)
- neue Spiele als eigener Ordner mit einer `index.html`

## Über das Projekt

Ich bin Elektriker und bringe mir das Programmieren gerade selbst bei. Die Spiele baue ich mit Claude als Hilfe. Das Projekt ist noch jung.

## Lizenz

[MIT](LICENSE)

---

### English summary

A collection of 11 dependency-free browser party games for 2 to 6 players sharing one phone (German UI). Quiz, bluffing, word-explaining, motion-sensor and microphone games. No build step, no accounts, no tracking. MIT licensed. Early-stage project by a self-taught electrician. New words, quotes, corrections and games are welcome.
