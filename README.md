# Tic-Tac-2.0

Tic-tac-toe against a bot that cannot lose. You play X and move first. The house plays O, and it cheats whenever fair play isn't enough.

## Modes

- **Classic 3×3:** three in a row. The house cheats mostly when it has to.
- **Rigged 4×4:** four in a row, and the house cheats more often.
- **Chaos 5×5:** four in a row on a big board, with the house cheating most of the time.

## The house's tricks

- **Convert:** one of your X's becomes an O.
- **Erase:** your move is wiped from the board.
- **Swap:** one of your X's trades places with one of its O's.
- **Freeze:** a square is closed to you for three turns.
- **Double move:** the house takes two turns in a row.
- **Overrule:** if you complete a line, it breaks the line.
- **No draws:** if the board fills up, it converts your marks until it has a line.

Every trick adds a clause, with a counter, to the fine print under the board.

Plain HTML, CSS and JavaScript. No build step, no dependencies.
