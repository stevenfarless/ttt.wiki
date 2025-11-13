# Frequently Asked Questions

Common questions about TTT (Tic-Tac-Toe) answered here.

## General Questions

### What is TTT?

TTT is a modern, real-time multiplayer Tic-Tac-Toe game built with vanilla JavaScript, HTML5, and CSS3. It features custom emoji pieces, Firebase-powered synchronization, visual gradient effects, and a multi-branch deployment strategy for different stability levels.

### Which version should I use?

- **Main** - For the most stable, production-ready experience (currently v2.0.0)
- **Beta** - To preview upcoming features before they hit production
- **Alpha** - To test new features actively under development (may have bugs)
- **Experimental** - Only if you want to try cutting-edge, unstable prototypes (not recommended for actual gameplay)

See [[Branch Strategy]] for detailed information about each branch.

### Is this project open source?

Yes! TTT is fully open source under the **GNU General Public License v3.0 (GPL-3.0)**. You're free to use, modify, and distribute it according to the license terms. See the [LICENSE file](https://github.com/stevenfarless/ttt/blob/main/LICENSE) for complete details.

### Where can I play it?

Play the live version at [https://stevenfarless.github.io/ttt/](https://stevenfarless.github.io/ttt/)

**All versions:**
- Main: `https://stevenfarless.github.io/ttt/`
- Beta: `https://stevenfarless.github.io/ttt/beta/`
- Alpha: `https://stevenfarless.github.io/ttt/alpha/`
- Experimental: `https://stevenfarless.github.io/ttt/experimental/`

### How is it different from other Tic-Tac-Toe games?

- **Custom emoji pieces** - Choose from 20+ emojis (❌ ⭕ ❤️ 💲 😀 💀 🤖 👽 🐶 😺 💩 🦐 🍕 🍣 🍓 🍤 🌙 ☀️ ⭐ 🚀)
- **Real-time multiplayer** - Firebase-powered live synchronization
- **Visual gradients** - Blue glow for your moves, red for opponent's
- **Duplicate emoji support** - Both players can use the same emoji
- **Role-based architecture** - More reliable than traditional emoji-based tracking
- **Multi-branch hosting** - Test different versions simultaneously

## Technical Questions

### What browsers are supported?

All modern browsers:
- **Chrome 90+** ✅
- **Firefox 88+** ✅
- **Safari 14+** ✅
- **Edge 90+** ✅
- **Internet Explorer** ❌ Not supported

The game uses ES6+ JavaScript features (modules, async/await, arrow functions) that aren't available in older browsers.

### Does it work offline?

No, TTT requires an internet connection for multiplayer functionality. The game uses Firebase Realtime Database for synchronization between players, which requires network access.

**Future considerations:** Local single-player mode with AI opponent could work offline.

### Does it work on mobile?

Yes! TTT is fully responsive and works on:
- **Mobile phones** (iOS Safari, Android Chrome)
- **Tablets** (iPad, Android tablets)
- **Desktop computers**

The UI adapts to different screen sizes using CSS Grid and Flexbox.

### Can I use this code in my project?

Yes, subject to the **GPL-3.0 license** terms. Key points:
- ✅ You can use, modify, and distribute the code
- ✅ You can use it commercially
- ⚠️ You must keep the same GPL-3.0 license
- ⚠️ You must make your source code available
- ⚠️ You must document any changes you make

See the [LICENSE file](https://github.com/stevenfarless/ttt/blob/main/LICENSE) for complete legal details.

### What dependencies does it use?

**Zero JavaScript frameworks or libraries!** TTT uses:
- **Vanilla JavaScript (ES6+)** - Pure JavaScript, no jQuery, React, or Vue
- **Firebase SDK** - Realtime Database only (loaded via CDN)
- **Native browser APIs** - Clipboard API, Session Storage

**Why no frameworks?**
- Faster load times
- Smaller file sizes
- Easier to understand for beginners
- No build process required

### Why are there so many branches?

The multi-branch strategy allows parallel development while maintaining production stability:
- **Main** - Stable releases only
- **Beta** - Feature-complete, final testing
- **Alpha** - Active development
- **Experimental** - Prototypes and experiments

This lets developers work on new features without breaking production, and users can choose their preferred stability level. See [[Branch Strategy]] for details.

### Do I need Firebase to run it locally?

For **multiplayer mode**, yes. You'll need:
1. A Firebase account (free tier works)
2. A Firebase Realtime Database
3. Your Firebase config credentials in `utils.js`

See [[Firebase Setup]] for step-by-step instructions.

For **local single-player** (future feature with AI opponent), Firebase won't be required.

## Gameplay Questions

### How do I play with a friend?

**Player 1 (Host):**
1. Open [https://stevenfarless.github.io/ttt/](https://stevenfarless.github.io/ttt/)
2. Select your emoji
3. Click "Create Game"
4. Share the 4-character room code with your friend

**Player 2 (Guest):**
1. Open the same URL
2. Select your emoji (can be the same as Player 1!)
3. Enter the room code
4. Click "Join Game"

The game starts automatically when both players are connected.

### Can I play against a computer?

Not yet! AI opponent is on the roadmap. Currently, TTT only supports **2-player multiplayer**.

**Future plans:** Minimax algorithm for unbeatable AI opponent.

### Can both players choose the same emoji?

**Yes!** As of v2.0.0, both players can select the same emoji. The game distinguishes players using:
- **Visual gradients** - Blue glow for you, red glow for opponent
- **Text colors** - Blue text for your moves, red for opponent's
- **Backend roles** - Host/Guest tracking instead of emoji-based

This was a major feature request and architectural improvement in v2.0.0.

### Can two people play on the same device?

No, TTT is designed for **remote multiplayer** only. Each player needs their own device and internet connection.

**Workaround:** Players on the same device can pass it back and forth, but both would need to stay on the game page (not recommended).

### What happens if I refresh the page?

Currently, **refreshing the page will disconnect you** from the game. The game state persists in Firebase, but your session data is stored locally.

**Workaround:** Don't refresh during a game. Use "Reset Game" button to start over, or "Back to Menu" to return to lobby.

**Future improvement:** Better reconnection handling is on the roadmap.

### How long do room codes last?

Room codes persist in Firebase indefinitely until manually cleared. However:
- **Inactive rooms** take up database space
- **Old rooms** should be cleaned up periodically
- **Future improvement:** Automatic room cleanup after 24 hours of inactivity

### What characters are used in room codes?

Room codes use **4 uppercase alphanumeric characters** excluding ambiguous ones:
- **Allowed:** `ABCDEFGHJKMNPQRSTUVWXYZ123456789`
- **Excluded:** `O` (looks like 0), `I` (looks like 1), `L` (looks like 1), `0` (looks like O)

This prevents confusion when sharing codes verbally or in text.

**Example valid codes:** `AB3X`, `K9M2`, `PQRS`

### Can I spectate a game?

Not currently. Only the 2 players in a room can see the game.

**Future consideration:** Spectator mode with Firebase listeners.

## Development Questions

### How do I contribute?

See the complete [[Contributing Guidelines]] for the full process. Quick summary:

1. **Fork the repository** on GitHub
2. **Create a feature branch** (`feature/amazing-feature`)
3. **Make your changes** following coding standards
4. **Test thoroughly** (2+ browsers, mobile)
5. **Submit a Pull Request** with clear description

First-time contributors: Look for issues labeled `good first issue`!

### Which branch should I base my PR on?

Depends on the type of change:
- **New features** → `alpha` branch
- **Experimental features** → `experimental` branch
- **Bug fixes (upcoming release)** → `beta` branch
- **Critical hotfixes (production)** → `main` branch

See [[Branch Strategy]] for detailed guidelines.

### How do I report a bug?

1. **Search existing issues** first to avoid duplicates
2. **Create a new issue** using the Bug Report template
3. **Provide details:**
   - Steps to reproduce
   - Expected vs actual behavior
   - Browser and OS
   - Console errors (F12 DevTools)
   - Screenshots if applicable
4. **Use appropriate labels:** `bug`, `priority: high/medium/low`

See [[Contributing Guidelines]] for more details.

### How do I request a feature?

1. **Search existing feature requests** - maybe someone already suggested it!
2. **Create a new issue** using the Feature Request template
3. **Explain:**
   - What feature you want
   - Why it's useful
   - How it might work (optional)
4. **Use labels:** `enhancement`, `priority: high/medium/low`

Popular feature requests get prioritized for development.

### Where is the documentation?

- **This Wiki** - Architecture, contributing, troubleshooting
- **README.md** - Project overview, features, setup
- **Inline comments** - Code comments explain complex logic
- **Issue templates** - Bug reports and feature requests

### How long do PRs take to review?

- **Typical PRs:** 2-3 days
- **Hotfixes:** Within 24 hours
- **Large features:** Up to 1 week

Maintainers are volunteers, so review times may vary. Be patient and responsive to feedback!

### Can I become a maintainer?

Possibly! Active contributors who demonstrate:
- Quality code and good judgment
- Helpful code reviews
- Active community participation
- Understanding of project goals

May be invited to join as maintainers. Reach out via GitHub Discussions if interested.

## Troubleshooting

### "Game not found" error when joining

**Possible causes:**
- Room code typed incorrectly (case-sensitive, 4 characters)
- Room doesn't exist yet (host hasn't created it)
- Room was deleted from Firebase
- Typo in room code (O vs 0, I vs 1 vs L)

**Solution:** Double-check the room code with your friend. Use the "Copy" and "Paste" buttons to avoid typos.

### "Game is full" error

The room already has 2 players (host and guest). TTT only supports 2 players per game.

**Solution:** Have Player 1 create a new room with a new code.

### Emoji picker is blank

**Possible causes:**
- JavaScript error in console
- Browser doesn't support the emoji array
- CSS hiding the emoji picker
- Ad blocker interfering

**Solution:**
1. Open browser DevTools (F12)
2. Check Console for errors
3. Disable ad blockers
4. Try a different browser (Chrome recommended)

### Moves aren't syncing

**Possible causes:**
- Lost internet connection
- Firebase database quota exceeded
- Firebase rules blocking writes
- Browser tab went to sleep (mobile)

**Solution:**
1. Check your internet connection
2. Refresh the page (both players)
3. Create a new room
4. Check Firebase console for errors

### Game board looks broken on mobile

**Possible causes:**
- Old browser version
- Viewport meta tag missing
- CSS Grid not supported

**Solution:**
1. Update your mobile browser
2. Try Chrome or Safari (latest versions)
3. Rotate device to landscape orientation
4. Zoom out if board is cut off

### More troubleshooting

For additional help, see [[Troubleshooting]] or create a GitHub Issue.

## Version Questions

### What's the difference between v1.x and v2.0.0?

| Feature | v1.x | v2.0.0 |
|---------|------|--------|
| Emoji selection | Unique emojis only | ✅ Same emoji allowed |
| Player tracking | Emoji-based | ✅ Role-based (Host/Guest) |
| Visual distinction | Color only | ✅ Color + gradient effects |
| Turn management | Less reliable | ✅ More reliable |
| Firebase structure | Emoji keys | ✅ Role keys |
| Accessibility | Basic | ✅ Enhanced |

**Migration:** v1.x games are incompatible with v2.0.0. All players must upgrade together.

### Can v1.x and v2.0.0 players play together?

**No.** The Firebase data structure changed completely:
- **v1.x:** Tracks players by emoji (`board: { 0: "🚀", 1: "🍕" }`)
- **v2.0.0:** Tracks players by role (`board: { 0: "host", 1: "guest" }`)

Both players must be on the same version to play together.

### How do I upgrade from v1.x to v2.0.0?

1. Pull the latest `main` branch from GitHub
2. Clear old Firebase rooms (v1.x structure won't work)
3. Ensure all players update to v2.0.0
4. No code changes needed on your part

### What's next after v2.0.0?

Check the [Roadmap](https://github.com/stevenfarless/ttt#-roadmap) for upcoming features:
- Room cleanup automation
- AI opponent for single-player
- User authentication
- Leaderboard and stats
- Sound effects
- Dark/Light theme toggle
- Tournament mode

## Firebase Questions

### Do I need my own Firebase account?

**To play:** No, the hosted version uses the maintainer's Firebase instance.

**To develop locally:** Yes, you'll need your own Firebase project for testing.

See [[Firebase Setup]] for instructions.

### Is Firebase free?

Yes! Firebase Realtime Database has a generous **free tier (Spark Plan)**:
- 1 GB stored data
- 10 GB/month downloaded data
- 100 simultaneous connections

This is more than enough for development and small-scale use.

**For production:** If the game gets popular, you may need a paid plan.

### Can I use a different database?

Technically yes, but you'd need to rewrite the entire data synchronization layer:
- Replace all `firebase.database()` calls
- Implement real-time listeners
- Handle connection state

**Alternatives:** Socket.io, Pusher, Supabase, or custom WebSocket server.

### How do I clear old Firebase rooms?

**Manually:**
1. Open [Firebase Console](https://console.firebase.google.com)
2. Go to Realtime Database
3. Navigate to `rooms/` node
4. Delete old room entries

**Programmatically (future feature):**
Cloud Functions to auto-delete rooms older than 24 hours.

## Community Questions

### How can I get help?

1. Check this FAQ first
2. Search [[Troubleshooting]]
3. Search [existing GitHub Issues](https://github.com/stevenfarless/ttt/issues)
4. Create a new issue with `question` label
5. Start a GitHub Discussion for open-ended questions

### Can I share this game?

Absolutely! TTT is open source and free to share. You can:
- Share the live URL with friends
- Fork the repo and host your own version
- Embed it in your website (with attribution)
- Use it for educational purposes

Just respect the GPL-3.0 license terms.

### How can I support this project?

- ⭐ **Star the repository** on GitHub
- 🐛 **Report bugs** you find
- 💡 **Suggest features** you want
- 🔧 **Contribute code** improvements
- 📝 **Improve documentation**
- 💬 **Help others** in Discussions
- 📢 **Share the game** with friends

### Is there a community Discord/Slack?

Not currently. All community interaction happens on GitHub:
- **Issues** - Bug reports, feature requests
- **Discussions** - General chat, questions, ideas
- **Pull Requests** - Code contributions

### Who maintains this project?

TTT is maintained by **Steven Farless** ([stevenfarless](https://github.com/stevenfarless)) with help from community contributors.

## Still Have Questions?

- 📖 Check the [[Architecture]] page for technical details
- 🔧 See [[Contributing Guidelines]] for development info
- 🏷️ Learn about [[Label Guidelines]] for issues
- 💬 Start a [GitHub Discussion](https://github.com/stevenfarless/ttt/discussions)
- 🐛 Create a [GitHub Issue](https://github.com/stevenfarless/ttt/issues) with the `question` label