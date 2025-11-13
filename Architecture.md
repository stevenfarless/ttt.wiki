# Architecture

## Project Structure

\`\`\`
ttt/
├── index.html          # Main HTML file
├── styles/             # CSS files
│   └── main.css        # Main stylesheet
├── scripts/            # JavaScript files
│   ├── game.js         # Core game logic
│   ├── ai.js           # AI opponent logic
│   └── ui.js           # UI interaction handlers
├── assets/             # Images, icons, etc.
└── README.md           # Project documentation
\`\`\`

## Core Components

### Game Engine (`game.js`)
Handles game state management, win detection, and game rules.

**Key Responsibilities**:
- Board state tracking
- Turn management
- Win/draw detection
- Game reset functionality

### AI Logic (`ai.js`)
Implements computer opponent strategies.

**Key Features**:
- Minimax algorithm (or equivalent)
- Difficulty levels
- Move evaluation

### UI Controller (`ui.js`)
Manages user interactions and visual updates.

**Key Functions**:
- Click/touch event handling
- Board rendering
- Animation triggers
- Score display

## Data Flow

\`\`\`
User Input → UI Controller → Game Engine → Update State → Render UI
                                   ↓
                              AI Logic (if applicable)
\`\`\`

## State Management

Game state is managed through a central state object:
- Current player (X or O)
- Board configuration (3×3 array)
- Game status (active, won, draw)
- Score tracking
- Game mode (PvP or PvAI)

## Design Patterns

- **Module Pattern**: Encapsulation of game logic
- **Observer Pattern**: UI updates based on state changes
- **Strategy Pattern**: AI difficulty levels
