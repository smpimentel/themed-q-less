# SPEC.md — Word Puzzle Game (Working Title: "CrossRoll")

> **Version:** 1.0.0-draft
> **Author:** Stephen (Game Designer) + Claude (Technical Architect)
> **Date:** February 26, 2026
> **Status:** Pre-Development Specification
> **Audience:** AI agent development team

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Game Design](#2-game-design)
3. [Core Gameplay Loop](#3-core-gameplay-loop)
4. [Puzzle System](#4-puzzle-system)
5. [Attempt & Scoring System](#5-attempt--scoring-system)
6. [Share Card System](#6-share-card-system)
7. [User Interface & UX](#7-user-interface--ux)
8. [Technical Architecture](#8-technical-architecture)
9. [Data Models](#9-data-models)
10. [Puzzle Content Pipeline](#10-puzzle-content-pipeline)
11. [Project Structure](#11-project-structure)
12. [Development Phases](#12-development-phases)
13. [Future Considerations](#13-future-considerations)
14. [Open Questions & Decisions](#14-open-questions--decisions)
15. [Glossary](#15-glossary)

---

## 1. Project Overview

### 1.1 Elevator Pitch

A themed word puzzle game that combines the thematic discovery of **NYT Strands**, the "use every letter" constraint of **Q-Less**, and the interlocking grid-building of **crossword puzzles**. Players roll 12 letter dice, receive a theme clue, then figure out the hidden words and arrange them into a valid interlocking grid — all using every single letter.

### 1.2 Core Pillars

- **Discovery** — Players must deduce the themed words from only a theme phrase and a set of letters.
- **Construction** — Players physically build their own crossword grid by dragging tiles, creating a tactile, satisfying experience.
- **Constraint** — Every letter must be used. Words must interlock. The puzzle is tight and complete.
- **Shareability** — Wordle-style share cards show the grid shape and color-coded performance without spoiling the answer.

### 1.3 Target Platforms

- **Primary (Launch):** Web application (responsive, mobile-first)
- **Secondary (Post-Launch):** Native iOS app via App Store
- **Tertiary (Future):** Android app

### 1.4 Target Audience

- Casual word game players (Wordle, Strands, NYT Games audience)
- Ages 14+
- Mobile-first users who play in short sessions (3–10 minutes)

---

## 2. Game Design

### 2.1 High-Level Concept

Each puzzle consists of:

1. **12 letter dice** — Each die has 6 faces with curated letter distributions. The dice are "rolled" to reveal 12 letters.
2. **A theme phrase** — A short clue (e.g., "Ocean Life", "Kitchen Tools", "Classic Rock Bands") that hints at the words the player must find.
3. **A set of target words** — Pre-defined words that relate to the theme and are spelled using exactly the 12 rolled letters with no letters left over.
4. **A grid canvas** — A blank surface where the player drags letter tiles to build an interlocking crossword arrangement of the target words.

### 2.2 Key Constraints

| Rule | Description |
|------|-------------|
| **All Letters Used** | Every one of the 12 rolled letters must appear in the final grid. No leftovers. |
| **Words Must Interlock** | All words must be connected via shared letters, forming a single connected crossword structure. No isolated words. |
| **Theme Words Only** | The player must form the specific target words defined by the puzzle. Arbitrary dictionary words do not count. |
| **Multiple Valid Arrangements** | The same set of words may be arrangeable in different valid grid shapes. Any valid interlocking arrangement is accepted. |
| **Single Connected Component** | The entire grid must be one connected structure — you cannot have two separate clusters of words. |

### 2.3 Dice Design

Each of the 12 dice has 6 letter faces. The dice are **curated per puzzle** — meaning the "roll" is a reveal animation, not true randomness. The letters always land on the faces needed for that puzzle's solution. This ensures puzzle quality and solvability while giving players the satisfying feeling of a dice roll.

**Dice letter distribution philosophy:**
- Common consonants and vowels are spread across dice to feel natural
- Each die should feel plausible (no die with Q, X, Z, J together)
- The roll animation should show actual tumbling before landing on the target face

### 2.4 Difficulty Tiers (Future)

| Tier | Dice Count | Typical Word Count | Typical Word Length |
|------|-----------|-------------------|-------------------|
| **Easy** | 12 | 3–4 words | 3–4 letters avg |
| **Medium** | 12 | 3–5 words | 3–5 letters avg |
| **Hard** | 14 | 4–5 words | 3–6 letters avg |
| **Expert** | 16 | 4–6 words | 3–7 letters avg |

> **Launch scope:** Only 12-dice puzzles. Difficulty scaling is a post-launch feature.

---

## 3. Core Gameplay Loop

```
┌─────────────────────────────────────────────────────┐
│                    GAME START                         │
│                                                       │
│  1. Player taps "New Puzzle"                         │
│  2. Dice roll animation plays → 12 letters revealed  │
│  3. Theme phrase displayed (e.g., "Ocean Life")      │
│                                                       │
│  ┌─────────── SOLVE LOOP (max 4 attempts) ────────┐ │
│  │                                                   │ │
│  │  4. Player studies letters + theme               │ │
│  │  5. Player mentally identifies candidate words   │ │
│  │  6. Player drags letter tiles onto grid canvas   │ │
│  │  7. Player arranges tiles into crossword shape   │ │
│  │  8. Player taps "Submit"                         │ │
│  │  9. Validation runs:                             │ │
│  │     ✓ Correct words → lock in with attempt color │ │
│  │     ✗ Incorrect → tiles return to pool           │ │
│  │  10. If all words found → VICTORY                │ │
│  │  11. If attempts remain → back to step 4         │ │
│  │  12. If no attempts remain → offer auto-solve    │ │
│  │                                                   │ │
│  └───────────────────────────────────────────────────┘ │
│                                                       │
│  13. Results screen + share card generated           │
│  14. Player can share or start new puzzle            │
│                                                       │
└─────────────────────────────────────────────────────┘
```

### 3.1 Detailed Flow Notes

- **Step 2 (Dice Roll):** The roll is theatrical. Each die tumbles independently with a staggered animation. Letters appear one by one. This is a key "moment" in the UX and should feel physical and satisfying.
- **Step 6-7 (Grid Building):** The player drags individual letter tiles from a "tile tray" onto a grid canvas. Tiles snap to grid cells. The canvas is free-scrollable and zoomable on mobile. Players can rearrange tiles freely before submitting.
- **Step 9 (Validation):** On submit, the system checks which placed words match target words AND are in valid interlocking positions. Correct words lock visually (colored border + slight animation). Their tiles become immovable. Incorrect arrangements return tiles to the tray.

---

## 4. Puzzle System

### 4.1 Puzzle Definition

Each puzzle is a self-contained data object:

```json
{
  "id": "puzzle_20260226_001",
  "theme": "Ocean Life",
  "letters": ["S", "H", "A", "R", "K", "W", "H", "A", "L", "E", "E", "L"],
  "targetWords": ["SHARK", "WHALE", "EEL"],
  "difficulty": "easy",
  "dice": [
    { "faces": ["S", "T", "N", "R", "P", "B"], "lockedFace": 0 },
    { "faces": ["H", "M", "D", "G", "F", "V"], "lockedFace": 0 },
    ...
  ],
  "validArrangements": [
    {
      "words": [
        { "word": "SHARK", "startRow": 0, "startCol": 0, "direction": "across" },
        { "word": "WHALE", "startRow": 0, "startCol": 4, "direction": "down" },
        { "word": "EEL", "startRow": 2, "startCol": 2, "direction": "across" }
      ]
    }
  ],
  "metadata": {
    "author": "curated",
    "createdAt": "2026-02-26T00:00:00Z",
    "tags": ["animals", "nature"],
    "averageSolveTime": null
  }
}
```

### 4.2 Puzzle Validation Rules

A submitted grid is **valid** if and only if:

1. **Word Recognition** — Every horizontal and vertical sequence of 2+ consecutive letters in the grid must form one of the target words. No accidental words allowed.
2. **All Target Words Present** — All target words from the puzzle must appear in the grid.
3. **All Letters Used** — Every one of the 12 letters must be placed on the grid.
4. **Single Connected Component** — All tiles must be reachable from any other tile by moving horizontally or vertically through adjacent occupied cells.
5. **Standard Crossword Rules** — Words read left-to-right (across) or top-to-bottom (down). No diagonal words. No reversed words.

### 4.3 Multi-Solution Validation

Because multiple grid arrangements can be valid, the validation engine does NOT compare against pre-computed arrangements. Instead, it runs the validation rules above dynamically against the player's submitted grid. The `validArrangements` field in the puzzle data is used for:
- Confirming the puzzle is solvable during content creation
- Generating hint data (future feature)
- Analytics on which arrangements players discover most often

### 4.4 Word Identification from Grid

When the player submits their grid, the system must:

1. Scan all rows left-to-right for contiguous letter sequences (length ≥ 2)
2. Scan all columns top-to-bottom for contiguous letter sequences (length ≥ 2)
3. Compare extracted words against the target word list
4. Words that match → marked correct
5. Sequences that don't match any target word → the grid is invalid (return tiles)

This is important: if a player accidentally creates a 2-letter sequence that isn't a target word, the submission is rejected even if all target words are present. This prevents ambiguous grids.

---

## 5. Attempt & Scoring System

### 5.1 Attempt Structure

Players have **4 total attempts** to solve the puzzle. Each attempt evaluates the entire grid and locks in correctly placed words.

| Attempt | Color for Correct Words | Meaning |
|---------|------------------------|---------|
| 1 | 🟩 **Green** | Solved on first try |
| 2 | 🟨 **Yellow** | Solved on second try |
| 3 | 🟧 **Orange** | Solved on third try |
| 4 | Final attempt | Last chance |
| Auto-Solve | ⬛ **Black** | Player could not solve; puzzle was auto-completed |

### 5.2 Attempt Flow

```
Attempt 1:
  Player submits grid
  → Words A, B correctly placed → Lock as GREEN
  → Words C, D incorrect → Tiles return to tray
  → Player now has 10 remaining tiles + 2 locked words on grid

Attempt 2:
  Player rearranges remaining tiles
  → Word C correctly placed → Lock as YELLOW
  → Word D still incorrect → Tiles return to tray

Attempt 3:
  Player rearranges remaining tiles
  → Word D correctly placed → Lock as ORANGE

  PUZZLE COMPLETE — all words found within 3 attempts
```

### 5.3 Locked Word Behavior

- Once a word locks in, its tiles become fixed on the grid and are visually distinguished (colored background, slight glow or border).
- The player can no longer move these tiles.
- The remaining unlocked tiles return to the tile tray.
- The player must now build around the locked words, fitting remaining tiles into the existing grid structure.
- This creates an evolving puzzle-within-a-puzzle — each attempt constrains the next.

### 5.4 Attempt 4 Failure & Auto-Solve

If after attempt 4 any words remain unsolved:

1. A modal appears: *"Would you like to see the solution?"*
2. **If Yes:** The remaining words animate into place. These words display as ⬛ **Black** in the share card.
3. **If No:** The puzzle remains unsolved. The player can still view the results screen, but unsolved words show as ⬛ **Black**.

### 5.5 Important Edge Case: Grid Restructuring Between Attempts

When words lock in, they anchor to specific grid positions. The player must connect new words to these anchored words. However, it's possible that the locked arrangement from attempt 1 makes it geometrically impossible to fit the remaining words.

**Recommended approach:** During validation, the system should verify that the locked words + remaining letters CAN form at least one valid complete arrangement before locking. If locking a word would create an unsolvable state, the system should still lock the word (the player got it right) but the grid canvas should allow the player to request a "rearrange" — where the locked words are repositioned into a solvable configuration while maintaining their locked/colored status.

> ⚠️ **Implementation Note:** This is a non-trivial algorithmic challenge. See Section 8.5 for the recommended solving algorithm.

---

## 6. Share Card System

### 6.1 Share Card Design

After completing a puzzle (by solving or auto-solve), the player sees a results screen with a shareable card:

```
CrossRoll #42 — "Ocean Life"
🟩🟩🟩🟩🟩
     🟩
     🟩
     🟩🟨🟨🟨
     🟩
```

The card shows:
- **Game name + puzzle number**
- **Theme phrase**
- **Grid shape** — Each cell shows the color of the attempt on which that word was solved. Shared letters show the color of the word that was solved first.
- **No letters revealed** — The shape is visible but no actual letters, preventing spoilers.

### 6.2 Share Format (Copyable Text)

```
CrossRoll #42 — "Ocean Life"
🟩🟩🟩🟩🟩
        🟩
        🟩
    🟨🟨🟩🟨
        🟩
Solved in 2/4 attempts
crossroll.game/play
```

### 6.3 Color Legend in Results Screen

| Color | Meaning |
|-------|---------|
| 🟩 Green | Word solved on attempt 1 |
| 🟨 Yellow | Word solved on attempt 2 |
| 🟧 Orange | Word solved on attempt 3 |
| 🔵 Blue | Word solved on attempt 4 |
| ⬛ Black | Auto-solved / not solved by player |

> Note: Blue was added for attempt 4 to give players credit for still solving it themselves, distinguishing from the auto-solve black.

---

## 7. User Interface & UX

### 7.1 Screen Flow

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│   Home   │───▶│ Dice Roll│───▶│  Puzzle  │───▶│ Results  │
│  Screen  │    │ Animation│    │  Board   │    │  Screen  │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                                     │               │
                                     │               ▼
                                     │          ┌──────────┐
                                     └─────────▶│  Share   │
                                                │  Card    │
                                                └──────────┘
```

### 7.2 Home Screen

- Game logo/title
- "New Puzzle" button (primary CTA)
- Stats button (local stats: games played, win %, attempt distribution)
- Settings gear icon (future: sound, theme, accessibility)
- Clean, minimal design — the game is the star

### 7.3 Dice Roll Screen

- 12 dice rendered in a 3×4 or 2×6 grid
- Tap or swipe to roll (or auto-roll after brief delay)
- Each die tumbles with staggered physics-like animation
- Letters land one by one with satisfying feedback (haptic on mobile)
- Theme phrase fades in after all dice settle
- "Start" button appears to transition to puzzle board

### 7.4 Puzzle Board Screen (Primary Game Screen)

**Layout (mobile portrait):**

```
┌─────────────────────────────┐
│  Theme: "Ocean Life"    ≡   │  ← Header: theme + menu
│  Attempt: 1/4  ●●●●        │  ← Attempt indicator dots
├─────────────────────────────┤
│                             │
│                             │
│     ┌───┬───┬───┐          │
│     │ S │ E │ A │          │  ← Grid Canvas
│     └───┼───┼───┘          │     (scrollable, zoomable)
│         │ E │              │
│         ├───┤              │
│         │ L │              │
│         └───┘              │
│                             │
├─────────────────────────────┤
│  ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐│
│  │S│ │H│ │A│ │R│ │K│ │W│ │  ← Tile Tray
│  └─┘ └─┘ └─┘ └─┘ └─┘ └─┘│     (draggable tiles)
│  ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐│
│  │H│ │A│ │L│ │E│ │E│ │L│ │
│  └─┘ └─┘ └─┘ └─┘ └─┘ └─┘│
├─────────────────────────────┤
│         [ SUBMIT ]          │  ← Submit button
└─────────────────────────────┘
```

**Interaction Model:**
- **Drag & Drop:** Player long-presses a tile in the tray, drags it onto the grid canvas, releases to place. Tiles snap to nearest grid cell.
- **Grid Canvas:** Infinite (or large) grid that the player can pan and pinch-to-zoom. Grid lines are subtle until a tile is placed.
- **Tile Removal:** Tap a placed tile to return it to the tray, or drag it off the grid.
- **Tile Rearrangement:** Drag placed tiles to different grid cells.
- **Submit Button:** Only enabled when all 12 tiles are placed on the grid.
- **Locked Tiles:** After a successful partial submission, locked tiles show their color and cannot be moved.

### 7.5 Results Screen

- Animated reveal of the share card grid
- Statistics: attempt distribution, current streak (future)
- "Share" button → copies text share card to clipboard
- "New Puzzle" button
- "View Solution" button if auto-solved

### 7.6 Accessibility Considerations

- Color-blind mode: Use patterns/icons in addition to colors (e.g., checkmark for green, circle for yellow)
- High contrast mode
- Screen reader support for grid state
- Minimum tap target size of 44×44pt for all interactive elements
- Keyboard support for web (arrow keys to navigate grid, letter keys to place)

---

## 8. Technical Architecture

### 8.1 Recommended Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Framework** | Next.js 14+ (App Router) | React-based, SSR for SEO/sharing, API routes built-in, great mobile web perf |
| **Language** | TypeScript | Type safety critical for game logic, puzzle validation, grid operations |
| **Styling** | Tailwind CSS + Framer Motion | Utility-first for rapid UI, Framer for dice/tile animations |
| **State Management** | Zustand | Lightweight, perfect for game state without Redux boilerplate |
| **Drag & Drop** | @dnd-kit/core | Best React DnD library for touch + mouse, accessible, highly customizable |
| **Grid Rendering** | HTML5 Canvas or CSS Grid | CSS Grid for simplicity at launch; Canvas for performance if needed |
| **Local Storage** | IndexedDB (via idb) | Player stats, puzzle history, progress — all local, no account needed |
| **Haptics** | Navigator.vibrate API | Tactile feedback on mobile for dice roll, tile placement, validation |
| **Testing** | Vitest + Playwright | Unit tests for game logic, E2E for gameplay flows |
| **Deployment** | Vercel | Native Next.js hosting, edge functions, preview deployments |
| **PWA** | next-pwa | Offline support, home screen install, app-like experience |
| **Future: iOS** | Capacitor or React Native | Wrap the web app for App Store, or rebuild in RN if perf demands it |

### 8.2 Architecture Diagram

```
┌─────────────────────────────────────────────┐
│                CLIENT (Browser)              │
│                                              │
│  ┌─────────┐  ┌──────────┐  ┌────────────┐ │
│  │  React   │  │  Zustand  │  │  IndexedDB │ │
│  │   UI     │──│  Store    │──│  (Local)   │ │
│  │Components│  │(GameState)│  │  Stats &   │ │
│  └────┬─────┘  └─────┬────┘  │  Progress  │ │
│       │              │        └────────────┘ │
│       ▼              ▼                       │
│  ┌──────────────────────────┐               │
│  │     Game Engine Layer     │               │
│  │  - Puzzle Validator       │               │
│  │  - Grid Analyzer          │               │
│  │  - Word Extractor         │               │
│  │  - Arrangement Checker    │               │
│  └─────────────┬────────────┘               │
│                │                             │
└────────────────┼─────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────┐
│              SERVER (Next.js API)             │
│                                              │
│  ┌──────────────┐  ┌─────────────────────┐  │
│  │ Puzzle API    │  │ Puzzle Content Store │  │
│  │ /api/puzzle/* │──│ (JSON files or DB)  │  │
│  └──────────────┘  └─────────────────────┘  │
│                                              │
│  ┌──────────────┐  ┌─────────────────────┐  │
│  │ Generator API │  │ Puzzle Generator    │  │
│  │ (admin only)  │──│ Engine (procedural) │  │
│  └──────────────┘  └─────────────────────┘  │
│                                              │
└─────────────────────────────────────────────┘
```

### 8.3 Key Design Principle: Client-Heavy Architecture

The game logic — validation, grid analysis, word extraction — runs **entirely on the client**. The server's only responsibilities are:
- Serving puzzle data (theme, letters, target words)
- Hosting the puzzle content pipeline/editor (admin)
- Future: Leaderboards, accounts, analytics

This means the game works offline (PWA) and has zero-latency validation.

### 8.4 Game State Machine

```
States:
  IDLE          → Player on home screen
  ROLLING       → Dice roll animation playing
  PLAYING       → Player building grid (within an attempt)
  VALIDATING    → Submission being checked
  REVIEWING     → Post-attempt review (locked words shown)
  COMPLETE      → Puzzle finished (solved or auto-solved)
  RESULTS       → Viewing results / share card

Transitions:
  IDLE → ROLLING           (player starts new puzzle)
  ROLLING → PLAYING        (animation complete)
  PLAYING → VALIDATING     (player taps submit)
  VALIDATING → REVIEWING   (validation complete, partial success)
  VALIDATING → COMPLETE    (validation complete, all words found)
  REVIEWING → PLAYING      (player continues next attempt)
  REVIEWING → COMPLETE     (attempt 4 failed, auto-solve offered)
  COMPLETE → RESULTS       (transition to results)
  RESULTS → IDLE           (player returns home)
```

### 8.5 Grid Validation Algorithm

The core validation algorithm is critical and must be performant and correct:

```typescript
interface GridCell {
  row: number;
  col: number;
  letter: string;
  locked: boolean;
  lockedAttempt?: number;
}

interface ValidationResult {
  isValid: boolean;
  correctWords: string[];      // Words that match target words
  incorrectSequences: string[]; // Sequences that don't match
  isFullyConnected: boolean;
  allLettersUsed: boolean;
  allTargetWordsFound: boolean;
}

function validateGrid(
  grid: GridCell[],
  targetWords: string[],
  totalLetters: number
): ValidationResult {
  // Step 1: Extract all horizontal word sequences
  const horizontalWords = extractHorizontalSequences(grid);

  // Step 2: Extract all vertical word sequences
  const verticalWords = extractVerticalSequences(grid);

  // Step 3: Combine all sequences
  const allSequences = [...horizontalWords, ...verticalWords];

  // Step 4: Check each sequence against target words
  const correctWords = allSequences.filter(s => targetWords.includes(s.word));
  const incorrectSequences = allSequences.filter(s =>
    s.word.length >= 2 && !targetWords.includes(s.word)
  );

  // Step 5: Check single connected component (BFS/DFS)
  const isFullyConnected = checkConnectivity(grid);

  // Step 6: Check all letters placed
  const allLettersUsed = grid.length === totalLetters;

  // Step 7: Check all target words found
  const foundWordStrings = correctWords.map(w => w.word);
  const allTargetWordsFound = targetWords.every(tw => foundWordStrings.includes(tw));

  return {
    isValid: incorrectSequences.length === 0 && isFullyConnected && allLettersUsed && allTargetWordsFound,
    correctWords: foundWordStrings,
    incorrectSequences: incorrectSequences.map(s => s.word),
    isFullyConnected,
    allLettersUsed,
    allTargetWordsFound,
  };
}
```

**Connected component check** uses flood-fill (BFS) from any occupied cell. If all occupied cells are visited, the grid is connected.

### 8.6 Solvability Verification (Post-Lock)

After locking words, the system must verify the remaining letters can still form a valid complete grid with the locked words as anchors. This requires a backtracking solver:

```
function canSolveFromState(
  lockedWords: PlacedWord[],
  remainingWords: string[],
  remainingLetters: string[]
): boolean {
  // Backtracking algorithm:
  // 1. Try placing each remaining word at every valid position
  //    that connects to existing locked words
  // 2. Check that letters consumed match available letters
  // 3. Recurse with reduced word/letter sets
  // 4. If all words placed with all letters used → solvable
  // 5. If no valid placement found → unsolvable from this state
}
```

> ⚠️ This algorithm has exponential worst-case complexity but is bounded by the small puzzle size (12 letters, 3-4 words). It should run in <100ms for typical puzzles.

---

## 9. Data Models

### 9.1 Puzzle

```typescript
interface Puzzle {
  id: string;                    // Unique identifier (e.g., "puzzle_20260226_001")
  theme: string;                 // Theme phrase shown to player
  letters: string[];             // The 12 letters (in dice order)
  targetWords: string[];         // Words the player must find
  difficulty: "easy" | "medium" | "hard" | "expert";
  dice: Die[];                   // Full dice definitions for roll animation
  sampleArrangements: GridArrangement[]; // At least one known valid arrangement
  metadata: PuzzleMetadata;
}

interface Die {
  faces: [string, string, string, string, string, string]; // 6 letter faces
  lockedFace: number;            // Index of the face that "lands up" (0-5)
}

interface GridArrangement {
  words: PlacedWord[];
}

interface PlacedWord {
  word: string;
  startRow: number;
  startCol: number;
  direction: "across" | "down";
}

interface PuzzleMetadata {
  author: "curated" | "generated" | "hybrid";
  createdAt: string;             // ISO 8601
  tags: string[];                // Category tags
  reviewedBy?: string;           // Human reviewer (if generated)
}
```

### 9.2 Game Session (Client-Side)

```typescript
interface GameSession {
  puzzleId: string;
  startedAt: string;
  currentAttempt: number;        // 1–4
  maxAttempts: 4;
  grid: GridCell[];              // Current grid state
  tilePool: TileInTray[];       // Tiles not yet placed
  lockedWords: LockedWord[];    // Words locked from previous attempts
  status: "playing" | "complete" | "auto-solved";
  attemptHistory: AttemptRecord[];
}

interface GridCell {
  row: number;
  col: number;
  letter: string;
  tileId: string;               // Maps back to specific die/tile
  locked: boolean;
  lockedAttempt?: number;       // Which attempt locked this cell
}

interface TileInTray {
  id: string;
  letter: string;
  dieIndex: number;             // Which die this came from
}

interface LockedWord {
  word: string;
  attempt: number;              // 1, 2, 3, or 4
  cells: { row: number; col: number }[];
}

interface AttemptRecord {
  attemptNumber: number;
  gridSnapshot: GridCell[];
  wordsFound: string[];
  timestamp: string;
}
```

### 9.3 Player Stats (IndexedDB)

```typescript
interface PlayerStats {
  gamesPlayed: number;
  gamesWon: number;             // Completed without auto-solve
  attemptDistribution: {        // How many games solved in N attempts
    1: number;
    2: number;
    3: number;
    4: number;
    autoSolved: number;
  };
  currentStreak: number;        // Consecutive games won
  maxStreak: number;
  averageSolveTime: number;     // In seconds
  puzzleHistory: {
    puzzleId: string;
    completedAt: string;
    attempts: number;
    autoSolved: boolean;
    shareCard: string;          // The text emoji grid
  }[];
}
```

---

## 10. Puzzle Content Pipeline

### 10.1 Overview

Puzzles can be created through two paths:

```
┌─────────────────┐     ┌───────────────────┐
│  Manual Curation │     │ Procedural        │
│  (Admin Tool)    │     │ Generation        │
│                  │     │                   │
│  Human picks     │     │  Algorithm picks  │
│  theme + words,  │     │  theme + words,   │
│  tool validates  │     │  validates, and   │
│  letter fit +    │     │  finds valid      │
│  solvability     │     │  arrangements     │
└────────┬────────┘     └─────────┬─────────┘
         │                        │
         ▼                        ▼
    ┌────────────────────────────────┐
    │     Human Review Queue         │
    │  (Quality, fun, theme check)   │
    └──────────────┬─────────────────┘
                   ▼
    ┌────────────────────────────────┐
    │     Published Puzzle Pool      │
    │     (Ready to serve)           │
    └────────────────────────────────┘
```

### 10.2 Manual Curation Tool (Admin Interface)

A simple internal web tool where puzzle creators can:

1. Enter a theme phrase
2. Enter target words
3. Tool validates: do the letters total 12? Can they interlock?
4. Tool generates dice faces that include the needed letters
5. Tool finds and displays possible arrangements
6. Creator approves → puzzle saved to content store

### 10.3 Procedural Generation

The generation algorithm:

1. **Pick a theme** from a curated theme database (or LLM-generated themes)
2. **Generate candidate words** for that theme (from word list + optional LLM assist)
3. **Find word combinations** that total exactly 12 letters and share enough common letters to interlock
4. **Validate interlocking** — run the arrangement solver to confirm at least one valid grid exists
5. **Generate dice** — create plausible 6-face dice that include the needed letters
6. **Queue for review** — human reviews for quality, fun factor, theme accuracy

### 10.4 Content Storage

At launch, puzzles are stored as static JSON files bundled with the app:

```
/content/puzzles/
  ├── easy/
  │   ├── puzzle_001.json
  │   ├── puzzle_002.json
  │   └── ...
  ├── medium/
  └── ...
```

Post-launch, migrate to a lightweight database (Supabase, PlanetScale, or even a CMS) for dynamic content delivery.

---

## 11. Project Structure

```
crossroll/
├── public/
│   ├── fonts/
│   ├── images/
│   └── sounds/                    # Dice roll, snap, success, etc.
│
├── src/
│   ├── app/                       # Next.js App Router
│   │   ├── layout.tsx             # Root layout
│   │   ├── page.tsx               # Home screen
│   │   ├── play/
│   │   │   └── page.tsx           # Main game screen
│   │   ├── results/
│   │   │   └── page.tsx           # Results/share screen
│   │   └── api/
│   │       └── puzzle/
│   │           └── route.ts       # Puzzle fetch API
│   │
│   ├── components/
│   │   ├── ui/                    # Generic UI components
│   │   │   ├── Button.tsx
│   │   │   ├── Modal.tsx
│   │   │   └── ...
│   │   ├── game/                  # Game-specific components
│   │   │   ├── DiceRoll.tsx       # Dice roll animation
│   │   │   ├── Die.tsx            # Single die component
│   │   │   ├── GridCanvas.tsx     # The main grid surface
│   │   │   ├── GridCell.tsx       # Individual grid cell
│   │   │   ├── TileTray.tsx       # Letter tile tray
│   │   │   ├── Tile.tsx           # Draggable letter tile
│   │   │   ├── AttemptIndicator.tsx
│   │   │   ├── ThemeDisplay.tsx
│   │   │   └── SubmitButton.tsx
│   │   └── results/
│   │       ├── ShareCard.tsx      # Visual share card
│   │       ├── StatsDisplay.tsx
│   │       └── AttemptHistory.tsx
│   │
│   ├── engine/                    # Pure game logic (no React)
│   │   ├── validator.ts           # Grid validation
│   │   ├── wordExtractor.ts       # Extract words from grid
│   │   ├── connectivityChecker.ts # BFS connected component check
│   │   ├── solvabilityChecker.ts  # Backtracking solver
│   │   ├── shareCardGenerator.ts  # Generate emoji grid
│   │   └── puzzleLoader.ts        # Load/parse puzzle data
│   │
│   ├── store/                     # Zustand stores
│   │   ├── gameStore.ts           # Game session state
│   │   └── statsStore.ts          # Player stats (IndexedDB backed)
│   │
│   ├── hooks/                     # Custom React hooks
│   │   ├── useGameSession.ts
│   │   ├── useDragAndDrop.ts
│   │   ├── useGridCanvas.ts
│   │   └── useHaptics.ts
│   │
│   ├── lib/                       # Utilities
│   │   ├── constants.ts
│   │   ├── types.ts               # Shared TypeScript interfaces
│   │   └── utils.ts
│   │
│   ├── content/                   # Static puzzle data
│   │   └── puzzles/
│   │       ├── easy/
│   │       └── medium/
│   │
│   └── styles/
│       └── globals.css
│
├── tools/                         # Admin/authoring tools
│   ├── puzzle-creator/            # Puzzle curation web tool
│   └── puzzle-generator/          # Procedural generation scripts
│
├── tests/
│   ├── engine/                    # Unit tests for game logic
│   │   ├── validator.test.ts
│   │   ├── wordExtractor.test.ts
│   │   └── connectivityChecker.test.ts
│   ├── components/                # Component tests
│   └── e2e/                       # Playwright E2E tests
│       ├── gameplay.spec.ts
│       └── shareCard.spec.ts
│
├── .env.local
├── .eslintrc.json
├── .prettierrc
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── package.json
├── README.md
└── SPEC.md                        # This file
```

### 11.1 Key Architectural Boundaries

- **`engine/`** — Pure TypeScript. Zero React imports. Zero DOM dependencies. This is the heart of the game and must be independently testable. It should work identically in browser, Node.js, or a React Native runtime.
- **`components/`** — React presentation layer. Consumes engine functions and Zustand state. Handles rendering and interaction only.
- **`store/`** — Single source of truth for all runtime state. Components read from stores; engine functions are called by store actions.
- **`content/`** — Static data. No logic. Easily replaceable with an API call later.

This separation ensures the game logic can be ported to React Native, tested in CI without a browser, and reasoned about independently of the UI.

---

## 12. Development Phases

### Phase 1: Core Engine

**Goal:** Game logic works perfectly in isolation, with tests.

- [ ] Define all TypeScript interfaces (`types.ts`)
- [ ] Implement `wordExtractor.ts` — extract horizontal/vertical sequences from grid
- [ ] Implement `connectivityChecker.ts` — BFS flood-fill connectivity check
- [ ] Implement `validator.ts` — full grid validation combining all checks
- [ ] Implement `solvabilityChecker.ts` — backtracking solver for post-lock verification
- [ ] Implement `shareCardGenerator.ts` — generate emoji share text
- [ ] Implement `puzzleLoader.ts` — load and parse puzzle JSON
- [ ] Write comprehensive unit tests for all engine modules
- [ ] Create 5–10 hand-crafted test puzzles in JSON format

**Exit Criteria:** `npm test` passes. Validator correctly handles all edge cases (partial grids, disconnected grids, accidental words, fully solved grids). Solver confirms solvability of all test puzzles.

### Phase 2: Game UI & Interaction

**Goal:** Playable game in the browser with all core interactions.

- [ ] Set up Next.js project with Tailwind, Zustand, dnd-kit
- [ ] Build `GridCanvas` component with pan/zoom (CSS transforms)
- [ ] Build `Tile` and `TileTray` components with drag-and-drop
- [ ] Build `DiceRoll` animation (Framer Motion)
- [ ] Implement `gameStore` with full state machine
- [ ] Wire up submit flow: submit → validate → lock/return → next attempt
- [ ] Build attempt indicator UI
- [ ] Build auto-solve modal and animation
- [ ] Implement basic home screen
- [ ] Mobile-responsive layout testing

**Exit Criteria:** A player can complete a full game loop on mobile Chrome and desktop — roll dice, drag tiles, submit, get feedback, lock words, retry, see results.

### Phase 3: Results & Polish

**Goal:** Shareable results and a polished feel.

- [ ] Build results screen with share card
- [ ] Implement clipboard copy for share text
- [ ] Implement `statsStore` with IndexedDB persistence
- [ ] Build stats display (games played, attempt distribution chart)
- [ ] Add sound effects (dice roll, tile snap, correct word chime, victory)
- [ ] Add haptic feedback
- [ ] Accessibility pass (color-blind mode, screen reader, keyboard nav)
- [ ] PWA configuration (manifest, service worker, offline puzzle cache)
- [ ] Performance optimization (lazy loading, animation perf)
- [ ] Cross-browser testing (Safari, Chrome, Firefox mobile + desktop)

**Exit Criteria:** Game is fully playable, shareable, and installable as a PWA. Stats persist across sessions. Passes accessibility audit.

### Phase 4: Content Pipeline

**Goal:** Scalable puzzle creation workflow.

- [ ] Build admin puzzle creator tool (simple web form)
- [ ] Implement procedural puzzle generator (theme → words → validation)
- [ ] Integrate LLM for theme/word suggestion (optional, API call to Claude)
- [ ] Create initial puzzle library (50+ puzzles across difficulty tiers)
- [ ] Set up content review workflow

**Exit Criteria:** 50+ reviewed puzzles ready. Generator can produce valid puzzles with minimal human intervention.

### Phase 5: Launch Prep

**Goal:** Production-ready deployment.

- [ ] Deploy to Vercel
- [ ] Set up custom domain
- [ ] Analytics integration (simple: Plausible or Umami)
- [ ] Error monitoring (Sentry)
- [ ] Open Graph / social meta tags for share links
- [ ] Landing page / marketing site
- [ ] Final QA pass
- [ ] Soft launch → gather feedback → iterate

---

## 13. Future Considerations

These are explicitly **out of scope for launch** but should inform architectural decisions:

| Feature | Notes |
|---------|-------|
| **Daily Puzzle Mode** | One puzzle per day, everyone gets the same one. Requires server-side puzzle scheduling. |
| **User Accounts** | Sign-up/login for cross-device stats sync. Auth via Supabase or Clerk. |
| **Multiplayer / Social** | Head-to-head races, shared puzzle challenges. |
| **Difficulty Tiers** | 14-die and 16-die puzzles. |
| **Hint System** | Reveal word count, word lengths, first letters, or show one word's position. |
| **Monetization** | Freemium (free daily + paid unlimited), one-time purchase, or ad-supported. |
| **iOS App Store** | Wrap PWA with Capacitor, or rebuild in React Native if performance requires it. |
| **Achievements / Badges** | "First try master", "10-game streak", "Speed demon" (solved in <60s). |
| **Puzzle Editor (Public)** | Let players create and share their own puzzles. Community content. |
| **Themes / Skins** | Dark mode, seasonal themes, customizable tile/board aesthetics. |
| **Leaderboards** | Global and friends-list leaderboards for speed/score. |

---

## 14. Open Questions & Decisions

These items need resolution before or during development:

| # | Question | Options | Recommendation |
|---|----------|---------|----------------|
| 1 | **Game name** | CrossRoll, Tumble, DiceLock, GridCast, other | Decide before domain purchase. Lean toward "CrossRoll" or "Tumble" |
| 2 | **Minimum word length** | 2 letters, 3 letters | 3 letters minimum. 2-letter words create too many accidental sequences |
| 3 | **Grid size limit** | Unlimited, 8×8, 10×10 | Soft limit of 10×10 for visual clarity. Larger grids feel empty |
| 4 | **What happens with accidental single letters?** | If tiles are placed adjacently but not as part of a word, is that an error? | Only flag sequences of 2+ letters. Single isolated letters adjacent to other tiles are allowed (this is standard crossword behavior where tiles don't form unintended words) |
| 5 | **Animation library** | Framer Motion, React Spring, CSS animations | Framer Motion — best React integration, great gesture support |
| 6 | **Sound design** | Custom sounds, open-source pack, no sound at launch | Minimal sound pack at launch. Can use freesound.org for prototyping |
| 7 | **How many puzzles for launch?** | 20, 50, 100 | Minimum 50 for unlimited mode. ~2 weeks of daily play at 3–4 puzzles/day |
| 8 | **Puzzle repeat prevention** | Track played puzzles locally, serve randomly from pool | Track locally in IndexedDB. Serve random unplayed puzzle. |

---

## 15. Glossary

| Term | Definition |
|------|-----------|
| **Target Words** | The specific words the player must discover and place for a given puzzle |
| **Tile** | A single letter piece, originating from a die, that the player drags onto the grid |
| **Tile Tray** | The holding area below the grid where unplaced tiles sit |
| **Grid Canvas** | The free-form surface where tiles are placed to build the crossword |
| **Lock** | When a correctly placed word becomes fixed on the grid, colored by attempt number |
| **Attempt** | A single submission of the full grid for validation |
| **Share Card** | The emoji-based visual representation of the solved grid for social sharing |
| **Arrangement** | A specific spatial layout of all target words on the grid |
| **Connected Component** | A set of tiles where every tile can be reached from any other tile via adjacent (horizontal/vertical) tiles |
| **Interlocking** | Words sharing one or more letters at their intersection points, crossword-style |

---

*End of specification. This document should be treated as the single source of truth for the initial build. All development decisions should reference this spec, and any deviations should be documented as amendments below.*

---

## Amendments Log

| Date | Author | Change |
|------|--------|--------|
| 2026-02-26 | Stephen + Claude | Initial draft v1.0.0 |