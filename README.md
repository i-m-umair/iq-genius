# IQ Genius

A premium IQ test web game with 4 difficulty levels (Apprentice, Sage, Mastermind, Oracle), animated 3D visuals, streak-based scoring, and a global leaderboard.

**Live site:** https://i-m-umair.github.io/iq-genius/

## Levels
- **Apprentice** — 15 questions, 25s each.
- **Sage** — 15 questions, 30s each.
- **Mastermind** — 20 questions, 35s each.
- **Oracle** — 25 questions, 40s each. Unlocks at IQ 130.

## Stack
React, Vite, Tailwind, Framer Motion, React Three Fiber, Wouter, shadcn/ui.

## Notes
This is the production build. The global leaderboard reads/writes to a small JSON
API. To point the deployed frontend at a custom API, rebuild with
`VITE_LEADERBOARD_API=https://your-api.example.com/api`.
