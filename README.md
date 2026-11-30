# games

Quelle für https://games.naerdev.ch — der Index aller Browser-Spiele.

Eine Datei, kein Build-Schritt. Das Cloudflare-Pages-Projekt `games-hub` holt beim Build `index.html` aus diesem Repo:

```
mkdir -p out && curl -fsSL https://raw.githubusercontent.com/NandoErniDev/games/main/index.html -o out/index.html
```

Output-Verzeichnis: `out`. Nach einem Push auf `main` genügt ein neues Deployment im Pages-Projekt.

## Spiele

NEON SWARM, VELOCITY, NIGHTSHIFT, CROSSCUT, ECHO, ORBIT, DRIFT, AFTERLIGHT, HYPERDRIFT, APEX RUSH, AI-GAMES.
