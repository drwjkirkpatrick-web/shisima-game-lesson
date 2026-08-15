# Shisima — Lesson Plan: Building a Game with Code

## A Complete Curriculum for Students Ages 10–17

---

## Course Overview

| Field | Detail |
|-------|--------|
| **Game** | Shisima (traditional strategy game from Kenya) |
| **Subject** | Computer Science / Coding |
| **Ages** | 10–17 (middle and high school) |
| **Duration** | 4–6 sessions × 45–60 minutes |
| **Prerequisites** | Basic computer literacy; some exposure to any programming language is helpful but not required |
| **Language** | HTML + CSS + JavaScript (all in one file, runs in any browser) |
| **Materials** | Any computer with a text editor and web browser (no installation needed) |
| **Skills Taught** | Data structures, algorithms (minimax), game logic, UI design, debugging, cultural learning |

---

## Learning Objectives

By the end of this unit, students will be able to:

1. **Describe** how a board game can be represented as data (arrays, adjacency lists)
2. **Implement** game rules as functions (valid moves, win detection)
3. **Explain** the minimax algorithm and how computers make decisions in games
4. **Build** a playable web game with a graphical board, click interaction, and AI opponent
5. **Debug** and modify existing code to change game behavior
6. **Appreciate** the cultural origins of Shisima and locate Kenya on a map

---

## Cultural Background — Shisima

### Where It Comes From

Shisima is a traditional board game from the **Tiriki people** of **western Kenya**. The word *shisima* means **"well"** or **"source of water"** in the Tiriki language. The game pieces are called *imbalavali*, which means **"water bugs"** — because water bugs are attracted to wells, just as the pieces are drawn toward the center of the board.

### The Story Behind the Game

The Tiriki people observed how water bugs gather around a water source. This inspired a game where pieces move toward and through a central point — the "well." The game teaches strategic thinking: you must control the center to win, but occupying it makes you vulnerable.

### Why It Matters

Shisima is part of a rich African tradition of abstract strategy games. Like mancala games (Bao, Giuthi, Kiothi), it develops planning, foresight, and spatial reasoning. These games have been played for centuries, passed down through oral tradition, and continue to be enjoyed across East Africa today.

### Connection to Other Kenyan Games

Shisima is the simplest of Kenya's traditional board games. It belongs to the "three-in-a-row" family, similar to tic-tac-toe but with movement instead of placement. More complex Kenyan games include:

- **Giuthi** (Kikuyu) — a 2-row mancala with relay sowing
- **Kiothi** (Meru) — a mancala with a pre-game setup phase and chain captures
- **Bao la Kiswahili** (Swahili coast) — "The King of Mancala," one of the most complex board games ever devised

---

## The Rules of Shisima

### Equipment
- An **octagonal board** with 8 outer points and 1 center point (9 total positions)
- **6 pieces** total: 3 for each player, in two different colors

### Setup
- Player 1 places their 3 pieces on three consecutive outer positions (e.g., top edge)
- Player 2 places their 3 pieces on the **opposite** side (bottom edge)
- The center point (the *shisima*) starts empty

### Gameplay
1. Players **take turns** moving one piece
2. A piece moves **one space** along a line to an **adjacent empty position**
3. Pieces **cannot jump** over each other
4. Pieces **cannot be captured** or removed — they only move

### Winning
- The first player to get **3 of their pieces in a row** wins
- The row **must pass through the center** (the shisima)
- Getting 3 in a row on the outer ring (without going through center) does **not** count

### Draw Rule
- If the **same board position repeats 3 times**, the game is a draw
- This prevents endless back-and-forth cycling

### The 9 Positions

```
       7 --- 0 --- 1
        \    |    /
         \   |   /
    6 ---  8  --- 2       8 = center (shisima)
         /   |   \
        /    |    \
       5 --- 4 --- 3
```

### The 4 Winning Lines (all through center)

| Line | Positions | Description |
|------|-----------|-------------|
| 1 | 0 → 8 → 4 | Top to bottom (vertical) |
| 2 | 1 → 5 (through 8) | Top-right to bottom-left (diagonal) |
| 3 | 2 → 6 (through 8) | Right to left (horizontal) |
| 4 | 3 → 7 (through 8) | Bottom-right to top-left (diagonal) |

---

## Lesson Structure

### Session 1: Playing the Game (30–45 min)

**Goal:** Students understand the rules by playing, not by reading rules.

#### Activity 1: Introduction (10 min)
- Show students where Kenya is on a map
- Tell the story of Shisima: the Tiriki people, water bugs, the well
- Explain: "Today we're going to learn this game by playing it, then we'll learn how to build it in code"

#### Activity 2: Play on Paper (15–20 min)
- Give each pair of students a printed Shisima board (or have them draw one)
- Use coins, beans, or colored tokens as pieces
- Let them play 2–3 games, switching colors
- Ask: "What's the key to winning?" (Answer: controlling the center)

#### Activity 3: Class Discussion (10 min)
- Ask students to describe the rules in their own words
- Write the rules on the board as a class
- Key questions:
  - "How many positions are on the board?" (9)
  - "How many ways can you win?" (4 — all through center)
  - "Why is the center so important?" (It's on every winning line)
  - "Can you win without the center?" (No!)
  - "What happens if players just move back and forth forever?" (Draw rule)

#### Homework / Extension
- Play the digital version (`index.html`) at home
- Try to beat the AI on Easy, then Medium
- Write down 3 observations about what the AI does well or poorly

---

### Session 2: How Games Become Code (45–60 min)

**Goal:** Students learn to translate game rules into data structures and functions.

#### Activity 1: Representing the Board (15 min)

Open `index.html` in a text editor. Scroll to **Section 1: Data Structures**.

Explain the core idea:

> "The computer doesn't see a board with circles and lines. It sees **numbers in a list**. Our job is to connect those numbers to the pictures on the screen."

Walk through the board representation:

```javascript
// Position 0 = top, 1 = top-right, ... 8 = center
const EMPTY = 0;
const PLAYER1 = 1;  // Red
const PLAYER2 = 2;  // Blue

// The board is just an array of 9 numbers:
let board = [1, 1, 0, 2, 2, 2, 0, 1, 0];
//             0  1  2  3  4  5  6  7  8   ← position numbers
```

**Exercise:** Give students a blank 9-element array and ask them to write the board state for:
- Starting position
- A position where Player 1 has won (line 0→8→4)
- A position where Player 2 has won (line 2→8→6)

#### Activity 2: Adjacency — The Movement Graph (15 min)

Scroll to **Section 2: Adjacency**.

Explain:

> "The board has lines connecting positions. In code, we store this as an **adjacency list** — a list that says, for each position, which positions are next to it."

```javascript
const ADJACENCY = [
  [7, 1, 8],       // Position 0 connects to 7, 1, and center (8)
  [0, 2, 8],       // Position 1 connects to 0, 2, and center
  // ...
  [0, 1, 2, 3, 4, 5, 6, 7],  // Center connects to EVERYTHING
];
```

**Exercise:**
- "If your piece is at position 3, where can it move?" (Answer: 2, 4, or 8)
- "Why is the center so powerful?" (It has 8 neighbors; outer positions only have 3)
- "If the center is occupied by the opponent, how many moves does that eliminate?" (It blocks a connection for all 6 outer pieces)

#### Activity 3: Win Detection (10 min)

Scroll to **Section 3: Winning Lines** and the `checkWinner()` function.

```javascript
const WINNING_LINES = [
  [0, 8, 4],  // vertical
  [1, 8, 5],  // diagonal
  [2, 8, 6],  // horizontal
  [3, 8, 7],  // diagonal
];
```

Explain the function:

> "To check for a win, we look at each winning line. If all three positions on that line have the same player's piece, that player wins."

**Exercise:** Trace through `checkWinner()` with a sample board:
```
board = [1, 0, 0, 2, 1, 2, 0, 2, 1]
         0  1  2  3  4  5  6  7  8
```
- Line [0, 8, 4]: positions 0=1, 8=1, 4=1 → all PLAYER1 → Player 1 wins!

#### Activity 4: The `makeMove()` Function (10 min)

Show `makeMove()` and explain **immutability** (creating a copy, not changing the original):

> "When the AI thinks ahead, it needs to try moves without actually changing the real board. So `makeMove` creates a **copy** of the board, changes the copy, and returns it. The original board stays the same."

**Exercise:** What does `board.slice()` do? Why not just `newBoard = board`? (Answer: assignment would make both variables point to the same array; `.slice()` creates an independent copy)

---

### Session 3: Teaching the Computer to Play — Minimax (45–60 min)

**Goal:** Students understand the minimax algorithm and how AI makes decisions.

This is the most conceptually challenging session. Use lots of visual examples.

#### Activity 1: The Big Idea (10 min)

Ask students:

> "When you play a game, how do you decide what move to make?"

Typical answers: "I think about what happens next," "I try to guess what my opponent will do," "I look a few moves ahead."

Explain:

> "That's exactly what the minimax algorithm does. It looks ahead several moves, considers what the opponent might do, and picks the move that's best for the computer — assuming the opponent also plays well."

#### Activity 2: The Game Tree (15 min)

Draw a simple game tree on the board:

```
                    [Computer's turn]
                   /        |        \
              Move A     Move B    Move C
                 |          |          |
            [Human's turn] ...      ...
               /   \
           Move X  Move Y
             |       |
         Score: +100  Score: -100
```

Walk through:
1. Computer tries Move A → then human can respond with Move X (score +100) or Move Y (score -100)
2. Human will pick Move Y (worst for computer) → score = -100
3. Computer tries Move B → similar analysis → score = 0
4. Computer tries Move C → similar analysis → score = +50
5. Computer picks Move C (highest score: +50)

Key terms:
- **Maximizing player** — the computer (wants the highest score)
- **Minimizing player** — the human (wants the lowest score for the computer)
- **Depth** — how many moves ahead we look
- **Terminal node** — a position where the game ends (win, loss, or depth limit)

#### Activity 3: Reading the Code (15 min)

Scroll to **Section 5: Minimax**. Walk through the `minimax()` function:

```javascript
function minimax(board, depth, isMaximizing, alpha, beta) {
  // Base case: someone won or we've searched deep enough
  const winner = checkWinner(board);
  if (winner === PLAYER2) return 100;   // AI wins → great!
  if (winner === PLAYER1) return -100;  // Human wins → terrible!
  if (depth === 0) return 0;            // Stop searching → neutral

  // Generate all possible moves
  const player = isMaximizing ? PLAYER2 : PLAYER1;
  const moves = getValidMoves(board, player);

  if (isMaximizing) {
    // Computer's turn: pick the move with the HIGHEST score
    let bestScore = -Infinity;
    for (const [from, to] of moves) {
      const newBoard = makeMove(board, from, to);
      const score = minimax(newBoard, depth - 1, false, alpha, beta);
      bestScore = Math.max(bestScore, score);
      // ... alpha-beta pruning
    }
    return bestScore;
  } else {
    // Human's turn: pick the move with the LOWEST score (worst for AI)
    // ...
  }
}
```

**Key questions for students:**
- "What does `depth` do?" (Controls how far ahead we look; when it hits 0, we stop)
- "Why do we decrease depth by 1 each time?" (Each move uses up one level of lookahead)
- "What does `-Infinity` mean?" (Worst possible score — we can only go up from there)
- "What happens if `getValidMoves` returns an empty list?" (Return 0 — it's a draw)

#### Activity 4: Alpha-Beta Pruning (10 min — advanced, optional for younger students)

Explain the optimization using a simple analogy:

> "Imagine you're choosing between three restaurants. You rate the first one 7/10. At the second restaurant, your friend says 'I hated it, 2/10.' Do you need to read the full menu of the second restaurant? No — you already know it's worse than the first. That's alpha-beta pruning: we skip searching branches that can't beat our current best option."

This is why the AI has `alpha` and `beta` parameters. They track the best scores found so far. If `beta <= alpha`, we `break` out of the loop — that branch can't change the answer.

**Demonstration:** Have students change the AI difficulty dropdown in the game (depth 1 vs 5) and observe:
- Depth 1: AI is easy to beat (only looks one move ahead)
- Depth 5: AI is very hard to beat (looks 5 moves ahead)
- Does the AI respond faster or slower at higher depth? (Slower — more positions to evaluate)

---

### Session 4: Building the Visual Board (45–60 min)

**Goal:** Students understand how code connects to visuals (HTML/CSS/SVG).

#### Activity 1: The Three Layers (10 min)

Explain the three technologies at work:

| Technology | Role | Analogy |
|------------|------|---------|
| **HTML** | Structure (what elements exist) | The frame of a car |
| **CSS** | Style (how things look) | The paint job |
| **JavaScript** | Behavior (how things work) | The engine |

#### Activity 2: SVG — Drawing with Code (15 min)

Scroll to the SVG board section. Explain:

> "SVG stands for Scalable Vector Graphics. It's a way to draw shapes using XML tags. Each `<circle>` is a dot on the board, each `<line>` is a connection."

Show how position 0 is drawn:

```html
<circle cx="250" cy="50" r="22" fill="#1a2a4e" stroke="#445" stroke-width="2"
        class="position-dot" data-pos="0"/>
```

- `cx="250" cy="50"` → x and y coordinates (center of the top of the board)
- `r="22"` → radius (size of the dot)
- `fill="#1a2a4e"` → inner color (dark blue)
- `data-pos="0"` → custom attribute that JavaScript reads to know which position this is

**Exercise:** Have students change the color of the center dot by modifying its `fill` attribute. Reload the page to see the change.

#### Activity 3: Dynamic Pieces with JavaScript (15 min)

Scroll to the `renderPieces()` function. Explain:

> "The pieces aren't drawn in HTML — they're created by JavaScript when the game runs. The function loops through the board array, and for each non-empty position, it creates a `<circle>` element and places it on the SVG."

Walk through:
1. `document.getElementById('pieces-layer')` — find the SVG group where pieces go
2. `while (layer.firstChild) layer.removeChild(layer.firstChild)` — clear old pieces
3. Loop through positions 0–8
4. For each piece, create a circle with the right color and position
5. `piece.addEventListener('click', ...)` — make it clickable

**Exercise:** Have students change the piece colors by modifying the hex color codes in `renderPieces()`. Try making Player 1 green and Player 2 orange.

#### Activity 4: Click Handling — The Game Loop (10 min)

Scroll to `handlePositionClick()`. Walk through the logic:

1. **No piece selected?** → Try to select the clicked piece (if it's yours)
2. **Piece already selected?**
   - Click same piece → Deselect
   - Click another own piece → Switch selection
   - Click empty adjacent spot → Move!
   - Click non-adjacent spot → Show error message

**Exercise:** Have students trace what happens when you click position 0 (your piece), then position 8 (center, empty, adjacent). What functions get called?

---

### Session 5: Modifying and Extending the Game (45–60 min)

**Goal:** Students modify the code to make the game their own, reinforcing understanding.

#### Activity 1: Change the Colors (10 min — easy)

Find `renderPieces()` and change the piece colors:
```javascript
// Original
const color = currentBoard[pos] === PLAYER1 ? '#e04040' : '#40b0e0';
// Make it green vs orange:
const color = currentBoard[pos] === PLAYER1 ? '#40d040' : '#e08040';
```

#### Activity 2: Change the Board Theme (15 min — medium)

Find the CSS `<style>` section. Have students change:
- `background` on `body` (the page background)
- `background` on `svg` (the board background)
- The line color (`stroke` on the `<line>` elements)
- Position dot colors

#### Activity 3: Add a Move Counter (15 min — medium)

Challenge students to add a counter that shows how many moves have been made:

```javascript
// Add a variable at the top
let moveCount = 0;

// In handlePositionClick, after a successful move:
moveCount++;
document.getElementById('status').textContent =
    "Move " + moveCount + " — Your turn";

// In newGame, reset it:
moveCount = 0;
```

They'll need to add a display element in the HTML or use the existing status text.

#### Activity 4: Make the AI Easier or Harder (10 min — easy)

Change the default AI depth or add new difficulty levels:

```html
<option value="8">Unbeatable (depth 8)</option>
```

Discuss: "Why does higher depth make the AI slower?" (More positions to evaluate — exponential growth)

#### Activity 5: Add Sound Effects (extension — advanced)

Challenge advanced students to add a sound when a piece moves:

```javascript
// Create a simple beep using the Web Audio API
function playMoveSound() {
  const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  const oscillator = audioCtx.createOscillator();
  oscillator.connect(audioCtx.destination);
  oscillator.frequency.value = 440;  // A4 note
  oscillator.start();
  oscillator.stop(audioCtx.currentTime + 0.1);  // 0.1 second beep
}
```

Call `playMoveSound()` after each move.

---

### Session 6: Reflection and Showcase (30–45 min)

#### Activity 1: Code Review (15 min)

Have students pair up and explain one section of the code to their partner:
- Pair 1: Data structures and adjacency
- Pair 2: Game rules (getValidMoves, checkWinner)
- Pair 3: Minimax AI
- Pair 4: Game loop and UI

#### Activity 2: Showcase (15 min)

Each student or pair shows their modified game to the class. Highlights:
- What colors/theme did they choose?
- What features did they add?
- Could they beat the AI? At what difficulty?

#### Activity 3: Reflection Questions (15 min)

Discuss as a class:
1. "How does the computer 'think' when it plays a game?" (Explores possible futures, scores them, picks the best)
2. "Why can't the AI always win?" (Depth limit — it can't see far enough; also, with perfect play Shisima may be a draw)
3. "What would you need to change to make this a 4-player game?" (More players in the data, different starting positions, turn order logic)
4. "What other games could you build with the same approach?" (Tic-tac-toe, checkers, connect 4 — same pattern: represent board, rules, AI)
5. "What did you learn about Kenya and the Tiriki people?" (Open discussion)

---

## Assessment

### Formative (During Sessions)
- **Observation:** Can students explain what the board array represents?
- **Code tracing:** Can students trace through `checkWinner()` with a given board?
- **Modification:** Can students successfully change colors, add features?

### Summative Options

**Option A: Modified Game (Project-Based)**
Students submit their modified version of `index.html` with:
- At least 2 visual changes (colors, board theme)
- At least 1 functional addition (move counter, sound, new difficulty level)
- A 1-paragraph writeup explaining what they changed and why

**Scoring Rubric:**

| Criterion | 4 (Exemplary) | 3 (Proficient) | 2 (Developing) | 1 (Beginning) |
|-----------|---------------|-----------------|-----------------|----------------|
| Code Understanding | Explains all 6 sections accurately | Explains 4-5 sections | Explains 2-3 sections | Explains 0-1 sections |
| Modifications | 3+ working changes with explanation | 2 working changes | 1 working change | No working changes |
| Game Logic | Can trace minimax and explain scoring | Can explain minimax basics | Can identify minimax section | Cannot locate AI code |
| Cultural Awareness | Describes Shisima origins and connects to other African games | Describes Shisima origins | Knows it's from Kenya | No cultural knowledge demonstrated |

**Option B: Written Quiz**

1. How many positions are on a Shisima board? (9)
2. Why must a winning line pass through the center? (It's the design of the game — only 4 lines, all through center)
3. What does `ADJACENCY[0]` return, and what does it mean? (`[7, 1, 8]` — position 0 connects to 7, 1, and center)
4. Explain what `makeMove()` does and why it returns a new board instead of changing the original. (Copies board, applies move, returns copy — needed for AI to simulate moves)
5. In minimax, what does "maximizing" mean? (Picking the move with the highest score — the AI's turn)
6. What is alpha-beta pruning and why is it useful? (Skips branches that can't change the answer; makes AI faster)
7. What does `depth` control in the minimax function? (How many moves ahead to look)
8. Name two other traditional board games from Kenya. (Giuthi, Kiothi, Bao la Kiswahili)

---

## Differentiation

### For Younger Students (Ages 10–12)
- Focus on Sessions 1–2 and 4 (playing, data structures, visual board)
- Skip alpha-beta pruning in Session 3 — just explain "the computer looks ahead"
- Use more visual diagrams and fewer code traces
- Emphasize the modification activities (colors, themes) over algorithm understanding
- Provide more step-by-step guidance during coding activities

### For Older Students (Ages 14–17)
- Include full alpha-beta pruning explanation
- Challenge them to implement a **transposition table** (cache of already-evaluated positions) to speed up the AI
- Ask them to calculate the branching factor: "If each position has ~3 moves on average, how many positions does depth 5 examine?" (3^5 = 243, but with alpha-beta pruning, far fewer)
- Have them research and compare minimax to other AI approaches (Monte Carlo Tree Search, reinforcement learning)
- Challenge: implement a 2-player mode (no AI) as an additional feature

### For Advanced Students
- Have them research **Bao la Kiswahili** and compare its complexity to Shisima
- Challenge: add a "hint" button that uses minimax to suggest the best move for the human player
- Challenge: implement the game in Python instead of JavaScript and compare
- Research: "What is game theory? How does minimax relate to Nash equilibrium?"

---

## Teacher's Quick Reference

### Key Functions in the Code

| Function | What It Does | Line Reference |
|----------|-------------|----------------|
| `getValidMoves(board, player)` | Finds all legal moves | Section 4 |
| `checkWinner(board)` | Returns 0, 1, or 2 | Section 4 |
| `makeMove(board, from, to)` | Returns new board with move applied | Section 4 |
| `minimax(board, depth, ...)` | Scores a position by looking ahead | Section 5 |
| `getAIMove(board, depth)` | Picks the AI's best move | Section 5 |
| `renderPieces()` | Draws pieces on the SVG board | Section 6 |
| `handlePositionClick(pos)` | Processes player clicks | Section 6 |
| `newGame()` | Resets the game | Section 6 |

### Common Student Questions

**"Why do we use 0, 1, 2 instead of 'empty', 'red', 'blue'?"**
Numbers are faster for the computer to compare and store. We could use strings, but numbers make the code cleaner and the AI faster.

**"What does `Infinity` mean?"**
It's a special JavaScript value representing the largest possible number. We start with `-Infinity` because any real score will be higher, so the first move we find becomes our best.

**"Why does the AI sometimes not take the center?"**
The AI evaluates the full position, not just the center. Sometimes leaving the center empty is strategically better because it threatens multiple winning lines simultaneously. At low depth, the AI might also miss long-term threats.

**"Can the AI ever lose?"**
At depth 1, yes — it only looks one move ahead. At depth 5+, it's very hard to beat. With perfect play from both sides, Shisima is likely a draw (like tic-tac-toe), but proving this requires exhaustive analysis.

**"Why `slice()` instead of just `=`?"**
In JavaScript, arrays are passed by reference. If you do `newBoard = board`, both variables point to the **same** array. Changing one changes both. `.slice()` creates a true copy.

---

## Files in This Repository

| File | Description |
|------|-------------|
| `index.html` | Complete playable Shisima game with AI opponent. All HTML, CSS, and JavaScript in one file. Heavily commented for teaching. |
| `LESSON_PLAN.md` | This document — a complete lesson plan for teaching students ages 10–17. |
| `starter/` | A student template with TODO comments, for students who want to build from scratch. |
| `README.md` | Quick-start guide and project overview. |

---

## Extension Path: From Shisima to Bao

Students who master Shisima can progress through Kenya's traditional games in order of complexity:

1. **Shisima** (this lesson) — 9 positions, 6 pieces, 4 winning lines
2. **Giuthi** — 2-row mancala, relay sowing, variable board size
3. **Kiothi** — 2-row mancala, pre-game setup, chain captures
4. **Bao la Kiswahili** — 4×8 board, two game phases, multi-lap sowing, directional captures

Each game adds new programming concepts:
- Shisima → arrays, adjacency, minimax, UI
- Giuthi → relay sowing loops, variable board sizes
- Kiothi → state tracking (which pits have been sown from), setup phase
- Bao → complex game phases, directional rules, special pieces (nyumba), proven non-terminating positions

This progression mirrors how students learn: start simple, add one new concept at a time, build toward mastery.

---

## Standards Alignment

This lesson plan addresses the following standards:

### CSTA K-12 Computer Science Standards
- **2-AP-10** — Use flowcharts to create algorithms
- **2-AP-13** — Decompose problems into smaller parts
- **2-AP-16** — Incorporate existing code into programs
- **3A-AP-13** — Use algorithms to solve problems
- **3B-AP-08** — Describe how artificial intelligence drives software

### ISTE Standards for Students
- **1.4 Innovative Designer** — Students use design processes to solve problems
- **1.5 Computational Thinker** — Students develop and employ strategies for understanding
- **1.6 Creative Communicator** — Students communicate clearly and express themselves creatively

### NGSS / Cross-Cutting
- **Patterns** — Recognizing patterns in game positions and AI behavior
- **Systems and System Models** — Understanding a game as a system with interacting parts

---

*This lesson plan was created as an educational resource. Shisima is a traditional game of the Tiriki people of Kenya, shared here with respect for its cultural origins. Teachers are encouraged to present the cultural context authentically and to acknowledge the Tiriki community as the creators and custodians of this game.*