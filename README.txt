# Ships War – 8086 Assembly Battleship Game

Ships War is a Battleship-style game implemented in **8086 Assembly (TASM syntax)**.  
The player and the computer compete on a 7×7 grid, each having 10 ships placed on the board.

---

## Features
- 7×7 battlefield (49 cells)
- Player vs Computer
- 10 ships per side (single-cell)
- Hit/Miss detection
- Score tracking
- Move history logging
- Input validation (A–G, 1–7)

---

## How to Play
1. Place your ships on the grid (10 positions).
2. Enter attack coordinates during your turn.
3. The computer selects its moves automatically.
4. The winner is the first to destroy all 10 enemy ships.

**Input format:**  
- Letter + Number → e.g., A1, C5, G7  
- Letters: A–G  
- Numbers: 1–7  
- Case-insensitive

---

## Requirements
- TASM (Turbo Assembler)
- TLINK
- DOSBox (recommended)

---

## Assemble - Build & Run
SHIPSWAR.asm 

