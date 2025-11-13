# Architecture

## Project Structure

```
ttt/
├── index.html              # Main menu/lobby interface
├── game.html               # Game board interface
├── style.css               # Game board styling (gradient effects)
├── home.css                # Menu/lobby styling
├── multiplayer.js          # Room creation & joining logic
├── game-multiplayer.js     # Game logic & Firebase sync
├── utils.js                # Utility functions & Firebase config
├── svg-icons.html          # SVG icon definitions
├── README.md               # Project documentation
├── CONTRIBUTING.md         # Contribution guidelines
├── LICENSE                 # GPL-3.0 License
└── .github/
    ├── workflows/
    │   └── deploy-gh-pages.yml    # GitHub Pages deployment
    └── ISSUE_TEMPLATE/
        ├── bug_report.yml
        └── feature_request.yml
```

## Core Components

### Lobby System (`multiplayer.js`)
Handles room creation, joining, and emoji selection.

**Key Responsibilities**:
- 4-character room code generation (alphanumeric, no ambiguous chars)
- Emoji picker initialization (20+ emojis)
- Room existence validation
- Host/Guest role assignment
- Firebase room data structure setup
- Session storage management

**Key Functions**:
- `initEmojiPicker()` - Dynamically creates emoji selection buttons
- `selectEmoji(emoji)` - Updates player's chosen emoji
- `createRoomBtn` event - Generates room code, creates Firebase room
- `joinRoomBtn` event - Validates room code, joins as guest
- Room code copy/paste functionality

### Game Engine (`game-multiplayer.js`)
Manages game state, turn logic, win detection, and Firebase synchronization.

**Key Responsibilities**:
- Real-time board state synchronization
- Role-based turn management (host/guest)
- Win/draw detection algorithms
- Player perspective rendering (blue for you, red for opponent)
- Visual gradient effect application
- Game reset and navigation

**Key Features**:
- Firebase listeners for board updates
- 3x3 grid win pattern checking
- Player indicator updates
- Back-to-menu navigation
- Session persistence across page loads

### UI Controller (`style.css` + `home.css`)
Manages visual presentation, animations, and responsive design.

**Key Styles**:
- Dracula-inspired dark theme
- CSS Grid for 3x3 game board
- Radial gradient overlays (blue/red)
- Emoji picker modal
- Mobile-responsive layouts
- Button hover/active states
- Smooth transitions and animations

## Data Flow

```
User Action → UI Event Handler → multiplayer.js/game-multiplayer.js
                                         ↓
                                 Firebase Realtime Database
                                         ↓
                                 Firebase Listener
                                         ↓
                          Update Local State → Render UI
```

### Example: Making a Move

1. Player clicks a cell in `game.html`
2. `game-multiplayer.js` validates turn and cell availability
3. Firebase updates `rooms/{roomCode}/board/{cellIndex}` with role ('host' or 'guest')
4. Firebase listener detects change on both clients
5. UI updates cell content with emoji and gradient effect
6. Turn indicator switches to opponent

## State Management

### Session Storage
Player-specific data stored locally:
- `roomCode` - Current game room (4-char code)
- `isHost` - Boolean indicating host/guest role
- `mySymbol` - Player's chosen emoji
- `opponentSymbol` - Opponent's emoji

### Firebase Realtime Database Structure

```
rooms/
  └── {ROOM_CODE}/
      ├── roomCode: "AB3X"
      ├── hostJoined: true
      ├── guestJoined: true
      ├── hostEmoji: "🚀"
      ├── guestEmoji: "🍕"
      ├── board: {
      │     0: "host",
      │     1: null,
      │     2: "guest",
      │     3: "guest",
      │     4: "host",
      │     5: null,
      │     6: null,
      │     7: null,
      │     8: "host"
      │   }
      ├── turn: "guest"       // 'host' or 'guest'
      └── winner: null        // 'host', 'guest', 'draw', or null
```

## Architecture Evolution: v1.x → v2.0.0

### v1.x (Emoji-Based)
```
// OLD: Players identified by emoji
board: { 0: "🚀", 1: "🍕", 2: null, ... }
turn: "🚀"
winner: "🚀"
// Problem: Both players can't choose the same emoji
```

### v2.0.0 (Role-Based)
```
// NEW: Players identified by role
board: { 0: "host", 1: "guest", 2: null, ... }
turn: "host"
winner: "host"
hostEmoji: "🚀"
guestEmoji: "🚀"  // ✅ Same emoji now supported!
```

**Benefits**:
- Duplicate emoji support
- Cleaner game logic
- More reliable synchronization
- Separation of identity (role) from display (emoji)

## Design Patterns

### Module Pattern
ES6 modules keep code organized:
- `multiplayer.js` - Lobby logic
- `game-multiplayer.js` - Game logic
- `utils.js` - Shared utilities and Firebase config

### Observer Pattern
Firebase listeners automatically update UI when data changes:
```
roomRef.on('value', (snapshot) => {
  const room = snapshot.val();
  updateGameBoard(room.board);
  updateTurnIndicator(room.turn);
});
```

### Event-Driven Architecture
DOM event listeners handle all user interactions:
- Button clicks (create, join, reset)
- Emoji selection
- Cell clicks on game board
- Navigation actions

## Visual Effects System

### Gradient Overlays
CSS pseudo-elements create role-based glows:
```
.cell.mine::before {
  background: radial-gradient(circle, rgba(98, 114, 164, 0.4) 0%, transparent 70%);
}

.cell.opponent::before {
  background: radial-gradient(circle, rgba(255, 85, 85, 0.4) 0%, transparent 70%);
}
```

### Player Perspective Colors
- **Your moves**: Blue text (`color: var(--info)`)
- **Opponent's moves**: Red text (`color: var(--danger)`)
- Works regardless of emoji choice
- Combined with gradient for enhanced accessibility

## Deployment Architecture

### GitHub Pages Multi-Branch Hosting
```
gh-pages branch structure:
├── main/          # Production (stable)
├── beta/          # Testing (feature-complete)
├── alpha/         # Development (new features)
└── experimental/  # Unstable (cutting-edge)
```

**GitHub Actions Workflow** (`deploy-gh-pages.yml`):
- Automatically deploys all branches
- Single URL with branch-specific paths
- No build process needed (vanilla JS/HTML/CSS)

## Performance Considerations

- **Firebase listeners** - Use `.on('value')` for real-time updates, `.off()` when leaving
- **Session storage** - Minimizes Firebase reads on page refresh
- **Emoji rendering** - Browser-native, no external assets
- **CSS animations** - GPU-accelerated transforms
- **No dependencies** - Pure vanilla JS, fast load times

## Security & Data Integrity

- Room codes use non-ambiguous character set (no O/0, I/1/L)
- Input sanitization on room code entry
- Firebase rules should restrict room writes to valid structure
- No authentication required (public anonymous games)
- Room data persists but should be cleaned up periodically

## Error Handling

- Room not found validation
- Room full detection
- Firebase connection errors
- Clipboard API fallbacks
- Session storage availability checks

## Browser Compatibility

- **Modern JavaScript** - ES6+ modules, async/await
- **CSS Features** - Grid, Flexbox, CSS variables, radial gradients
- **APIs Used** - Firebase SDK, Clipboard API, Session Storage
- **Target Browsers** - Chrome 90+, Firefox 88+, Safari 14+, Edge 90+

## Future Architecture Considerations

- Room cleanup service (Cloud Functions)
- Player authentication (Firebase Auth)
- Spectator mode (additional Firebase listeners)
- AI opponent (client-side minimax algorithm)
- Reconnection handling (better session recovery)