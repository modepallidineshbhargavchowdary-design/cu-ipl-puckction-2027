# CU IPL PUCKTION 2027

An IPL 2027 auction simulator you can play in the browser: retain players, trade, then bid live against AI franchises.

**Play it:** https://cu-ipl-puckction-2027.vercel.app (also on GitHub Pages: https://modepallidineshbhargavchowdary-design.github.io/cu-ipl-puckction-2027/)

## Modes
- **IPL 2027 auction (real):** real retained squads and official leftover purses, released players plus new entrants.
- **Custom mini auction:** pick your retentions at 2026 prices within a ₹130 Cr cap, then a trade window.
- **Mega auction:** up to 6 retentions from a ₹120 Cr purse, 2 RTM cards, all players in the pool.

## Features
- Host settings: real players, AI teams, bid clock, break after sale, trade window
- Rotating sets (Marquee, then batters, keepers, bowlers, all-rounders, uncapped) with an "Up next" strip
- Team-colour lot box, gavel bid and "Hammer down" buttons, timer alarm and sold animations
- Minimum squad of 23; leaderboard scores each franchise's whole squad
- Podium reveal for the top 3 and a wooden-spoon moment for last place

## Notes
- The whole game is a single `index.html` with no build step.
- Multiplayer: host a room, share the 4-letter code, and friends join from any device. Inside Claude the game uses Claude's rooms; on the website it relays rooms through the free public MQTT broker broker.emqx.io, so anyone who knows a room code can join it.
- Player ratings, base prices and the 2027 new-entrant list are estimates, not official data. Figures are illustrated; no real player photos or team logos are used.
