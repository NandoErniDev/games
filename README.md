# games

Quelle für https://games.naerdev.ch — der Index aller Browser-Spiele.

Eine Seite, kein Framework: `index.html` und `base.css` liegen hier. Die Screenshots
(`shots/*.webp`) werden beim Build aus dem aktuell ausgelieferten Deployment übernommen,
weil sie zu groß für dieses Repo sind. Nur der neue SKYPORT-Screenshot liegt hier als
Base64-Text (`shots/skyport.webp.b64`) und wird beim Build zurück in WebP gewandelt.

Das Cloudflare-Pages-Projekt `games-hub` baut beim Build in `out/`:

```
mkdir -p out/shots && curl -fsSL https://raw.githubusercontent.com/NandoErniDev/games/main/index.html -o out/index.html && curl -fsSL https://raw.githubusercontent.com/NandoErniDev/games/main/base.css -o out/base.css && curl -fsSL https://games-hub-9xg.pages.dev/index-page.css -o out/index-page.css && for s in velocity nightshift crosscut echo orbit drift afterlight hyperdrift ai-games apexgp neon-swarm; do curl -fsSL "https://games-hub-9xg.pages.dev/shots/$s.webp" -o "out/shots/$s.webp"; done && curl -fsSL https://raw.githubusercontent.com/NandoErniDev/games/main/shots/skyport.webp.b64 -o out/skyport.b64 && base64 -d out/skyport.b64 > out/shots/skyport.webp && rm out/skyport.b64
```

Output-Verzeichnis: `out`. Nach einem Push auf `main` genügt ein neues Deployment im
Pages-Projekt (`games-hub`).

## Spiele

VELOCITY, SKYPORT: AETHERIS, NIGHTSHIFT, CROSSCUT, ECHO, ORBIT, DRIFT, AFTERLIGHT,
HYPERDRIFT, AI-GAMES, APEX GP, NEON SWARM.
