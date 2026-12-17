# Vanish

A strategy puzzle built on tic-tac-toe, played against an AI called the Oracle. Each side keeps only three marks, so placing a fourth removes your oldest one.

- **Objective:** get three in a row.
- **Levels:** Rookie, Tactician and Oracle, each harder than the last.
- **Lives and scoring:** three lives; faster wins and higher levels score more.
- **Timer:** 15 seconds per move.
- **Players:** log in with a player name and log out to switch. Each player keeps their own best scores and habit history in this browser (no server, no password).

## Where AI is built in

| Part | What it does | How it works |
|---|---|---|
| Opponent | Plays against you and gets harder by level | Negamax with alpha-beta pruning, in the browser |
| Habit reader (Oracle level) | Predicts your next move and sets up for it | Counts of your past moves per position, stored in your browser |
| Coach agent | Finds the key moment of each round and gives one tip | Claude Haiku 5.5 with five tools (round summary, move list, board, engine evaluation, playbook) that it calls in a loop; every step is shown on screen. Shows the playbook note when Claude isn't available (e.g. on Vercel) |

## Play it

Play online at https://vanish-tau.vercel.app (Vercel) or https://hritikgani.github.io/vanish/ (GitHub Pages), or open `index.html` in a browser. It's a single file with no build step.
