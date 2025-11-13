# Contributing Guidelines

Thank you for your interest in contributing to TTT! This guide will help you make meaningful contributions to the best open-source multiplayer Tic-Tac-Toe game.

## Ways to Contribute

- 🐞 Report bugs and issues
- 💡 Suggest new features
- 📝 Improve documentation
- 🎨 Add new emojis or visual effects
- 🔧 Fix bugs and implement features
- 🧪 Test new releases
- 💬 Help others in discussions

## Getting Started

### Prerequisites

- GitHub account
- Git installed locally
- Modern web browser (Chrome, Firefox, Safari, or Edge)
- Text editor or IDE
- Basic knowledge of HTML, CSS, and JavaScript
- (Optional) Firebase account for testing multiplayer features

### Setup

1. **Fork the repository**
   - Visit [github.com/stevenfarless/ttt](https://github.com/stevenfarless/ttt)
   - Click the "Fork" button in the upper right

2. **Clone your fork locally**
   ```
   git clone https://github.com/YOUR-USERNAME/ttt.git
   cd ttt
   ```

3. **No build process needed!**
   - This project uses vanilla JavaScript with ES6 modules
   - Simply open `index.html` in a browser to test locally
   - For multiplayer testing, you'll need to configure Firebase (see [[Firebase Setup]])

4. **Create a feature branch**
   ```
   git checkout -b feature/amazing-new-feature
   ```

## How to Contribute

### Reporting Bugs

Found a bug? Help us squash it!

1. **Search existing issues first**
   - Check [GitHub Issues](https://github.com/stevenfarless/ttt/issues)
   - Maybe someone already reported it

2. **Use the bug report template**
   - Click "New Issue" → "Bug Report"
   - Fill out all required fields

3. **Provide clear information**
   - **Bug summary**: Brief description of the problem
   - **Steps to reproduce**: Exact steps to trigger the bug
   - **Expected behavior**: What should happen
   - **Actual behavior**: What actually happens
   - **Browser**: Chrome, Firefox, Safari, Edge, or Other
   - **Operating System**: Windows, macOS, Linux, Android, iOS
   - **Console logs**: Open DevTools (F12) and paste any errors
   - **Screenshots**: Visual proof helps immensely

4. **Label appropriately**
   - Use `bug` label (auto-applied by template)
   - Add `priority: high` for critical issues
   - Add `priority: medium` for important bugs
   - Add `priority: low` for minor issues

**Example Bug Report:**
```
Title: [BUG] Emoji picker shows blank on Safari

Bug summary: Emoji picker modal opens but displays no emojis on Safari 14

Steps to reproduce:
1. Open game on Safari 14 (macOS Big Sur)
2. Click "Create Room" button
3. Click on emoji display to open picker
4. Modal opens but is completely blank

Expected behavior: Modal should show 20 emojis to choose from

Browser: Safari
OS: macOS Big Sur 11.6

Console logs:
TypeError: emojis.map is not a function
  at initEmojiPicker (multiplayer.js:45)
```

### Suggesting Features

Have a great idea? We'd love to hear it!

1. **Search existing feature requests**
   - Check if someone already suggested it
   - Upvote existing requests by commenting "+1" or 👍

2. **Use the feature request template**
   - Click "New Issue" → "Feature Request"
   - Fill out all required fields

3. **Explain the value**
   - **Feature summary**: Brief description
   - **Why is this important**: Use case and benefits
   - **Possible implementation**: Technical approach (optional)
   - **Additional context**: Mockups, references, or examples

4. **Label appropriately**
   - Use `enhancement` label (auto-applied)
   - Add `priority: high/medium/low`
   - Add `discussion` if you want feedback first

**Example Feature Request:**
```
Title: [FEATURE] Add in-game chat between players

Feature summary: Allow players to send text messages during the game

Why is this important:
Players want to communicate during matches beyond just emoji selection. 
This would improve engagement and make the game more social.

Possible implementation:
- Add a chat panel below the game board
- Use Firebase Realtime Database for message sync
- Limit messages to 100 characters
- Add profanity filter

Additional context:
Similar games like Chess.com have this feature and users love it.
```

### Submitting Code Changes

Ready to code? Follow these steps:

#### 1. Choose the Right Branch

Refer to [[Branch Strategy]] for details:

- **`experimental`** - For radical new ideas, breaking changes OK
- **`alpha`** - For new feature development
- **`beta`** - For bug fixes to upcoming release
- **`main`** - For critical production hotfixes only

**Example branch selection:**
- Adding AI opponent → `experimental` (major new feature)
- Adding new emoji pack → `alpha` (regular feature)
- Fixing z-index overlap → `beta` (polish bug)
- Fixing room code generation crash → `main` (critical hotfix)

#### 2. Create Your Feature Branch

```
# For new features (from alpha)
git checkout alpha
git pull origin alpha
git checkout -b feature/new-emoji-pack

# For hotfixes (from main)
git checkout main
git pull origin main
git checkout -b hotfix/room-code-crash
```

#### 3. Make Your Changes

Follow our coding standards (see below) and make focused, atomic commits.

#### 4. Test Thoroughly

**Minimum testing requirements:**
- ✅ Test in **at least 2 browsers** (Chrome + Firefox/Safari)
- ✅ Test on **mobile** (responsive design)
- ✅ Test **multiplayer sync** (open in 2 tabs/devices)
- ✅ Check **browser console** for errors (F12)
- ✅ Verify no **broken functionality** in existing features

**Testing checklist:**
- [ ] Room creation works
- [ ] Room joining works
- [ ] Emoji selection works
- [ ] Game board displays correctly
- [ ] Turn-taking works properly
- [ ] Win/draw detection works
- [ ] Visual gradients render correctly
- [ ] Mobile layout is responsive
- [ ] No console errors

#### 5. Commit Your Changes

Use clear, descriptive commit messages:

```
# Good commit messages
git commit -m "Add 5 new food-themed emojis to picker"
git commit -m "Fix room code validation allowing special characters"
git commit -m "Improve mobile layout for emoji picker modal"

# Bad commit messages (avoid these)
git commit -m "fixed stuff"
git commit -m "updates"
git commit -m "WIP"
```

**Commit message format:**
- Use present tense: "Add feature" not "Added feature"
- Be descriptive but concise (50 chars or less)
- Reference issue numbers: "Fix emoji picker bug (#42)"
- Use conventional commits (optional): `feat:`, `fix:`, `docs:`, `style:`

#### 6. Push to Your Fork

```
git push origin feature/new-emoji-pack
```

#### 7. Submit a Pull Request

1. Go to your fork on GitHub
2. Click "Compare & pull request"
3. **Target the correct base branch** (alpha, beta, or main)
4. Fill out the PR template with:
   - Clear title: `[FEATURE] Add 5 new food emojis`
   - Description of changes
   - Related issue numbers: `Closes #42`
   - Testing performed
   - Screenshots (if UI changes)

5. Wait for review and address feedback

**Example PR description:**
```
## Changes
- Added 5 new food-themed emojis: 🌮 🍔 🍰 🍜 🥗
- Updated emoji array in multiplayer.js
- Updated README with new emoji count (25 total)

## Testing
- ✅ Tested in Chrome 120 and Firefox 121
- ✅ Tested on mobile (Android Chrome)
- ✅ Verified emoji picker displays all 25 emojis
- ✅ Verified new emojis sync correctly between players

## Screenshots
[Attach screenshot of emoji picker with new emojis]

Closes #42
```

## Coding Standards

### JavaScript

**Style Guidelines:**
```
// Use ES6+ features
const emojis = ["❌", "⭕", "❤️"];
const selectedEmoji = emojis.find(e => e === "❤️");

// Use meaningful names
// Good
function generateRoomCode() { ... }
const isHost = sessionStorage.getItem("isHost") === "true";

// Bad
function gen() { ... }
const x = sessionStorage.getItem("isHost") === "true";

// Add comments for complex logic
// Generate 4-character room code excluding ambiguous characters
function generateRoomCode() {
  const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789"; // No O, I, 1, 0
  return Array.from({ length: 4 }, () => 
    chars[Math.floor(Math.random() * chars.length)]
  ).join("");
}

// Use consistent indentation (2 spaces for this project)
function updateBoard(board) {
  cells.forEach((cell, index) => {
    if (board[index]) {
      cell.textContent = getEmojiForRole(board[index]);
    }
  });
}
```

**Best Practices:**
- Keep functions small and focused (single responsibility)
- Avoid global variables (use modules)
- Use `const` by default, `let` when needed, never `var`
- Handle errors gracefully with try/catch
- Add console logs for debugging (use `[MODULE_NAME]` prefix)
- Use destructuring for cleaner code
- Prefer template literals over string concatenation

### HTML

**Semantic HTML5:**
```
<!-- Good: Semantic elements -->
<main>
  <section id="lobby">
    <h1>Join a Game</h1>
    <button type="button" id="createRoomBtn">Create Room</button>
  </section>
</main>

<!-- Bad: Generic div soup -->
<div>
  <div id="lobby">
    <div class="title">Join a Game</div>
    <div class="button" id="createRoomBtn">Create Room</div>
  </div>
</div>
```

**Accessibility:**
- Use ARIA labels where appropriate
- Ensure keyboard navigation works
- Use semantic HTML for screen readers
- Add alt text for images (if any)

### CSS

**Style Guidelines:**
```
/* Use CSS custom properties (variables) */
:root {
  --primary: #bd93f9;
  --background: #282a36;
  --foreground: #f8f8f2;
}

/* Mobile-first responsive design */
.emoji-picker {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(60px, 1fr));
  gap: 10px;
}

@media (max-width: 768px) {
  .emoji-picker {
    grid-template-columns: repeat(4, 1fr);
  }
}

/* Use meaningful class names (BEM optional) */
.cell--mine { ... }
.cell--opponent { ... }

/* Keep selectors simple */
/* Good */
.emoji-button:hover { ... }

/* Avoid */
#lobby > section > div.container > button.btn-primary:hover { ... }
```

**Best Practices:**
- Use Flexbox or Grid for layouts
- Avoid inline styles (use classes)
- Use transitions for smooth animations
- Test cross-browser compatibility
- Optimize for mobile (touch targets 44x44px minimum)

### File Organization

Keep the flat file structure clean:
```
ttt/
├── index.html              # Lobby page
├── game.html               # Game board page
├── style.css               # Game styles
├── home.css                # Lobby styles
├── multiplayer.js          # Lobby logic
├── game-multiplayer.js     # Game logic
└── utils.js                # Shared utilities
```

**Guidelines:**
- Don't create nested directories (keep it flat)
- One concern per file (separation of concerns)
- Shared code goes in `utils.js`
- CSS is split: `home.css` for lobby, `style.css` for game

## Pull Request Process

### Review Checklist

Before submitting, verify:

- [ ] Code follows project style guidelines
- [ ] Changes are focused and atomic (one feature per PR)
- [ ] Tested in multiple browsers (Chrome, Firefox, Safari/Edge)
- [ ] Mobile responsive
- [ ] No console errors or warnings
- [ ] Existing features still work (regression testing)
- [ ] Documentation updated if needed (README, comments)
- [ ] Commit messages are clear and descriptive
- [ ] PR targets the correct base branch

### What Reviewers Look For

**Code Quality:**
- Readable and maintainable code
- Follows project conventions
- Proper error handling
- No unnecessary complexity

**Functionality:**
- Feature works as intended
- No breaking changes (unless documented)
- Edge cases handled
- Firebase sync works correctly

**Testing:**
- Cross-browser compatibility
- Mobile responsiveness
- Multiplayer synchronization
- No performance regressions

**Documentation:**
- Code comments for complex logic
- README updated if needed
- Wiki pages updated if architecture changes

### Review Timeline

- Most PRs reviewed within **2-3 days**
- Hotfixes reviewed within **24 hours**
- Large features may take up to **1 week**

### Addressing Feedback

When reviewers request changes:

1. **Read feedback carefully** - Understand the concern
2. **Ask questions** - If unclear, ask for clarification
3. **Make changes** - Address all review comments
4. **Push updates** - Add commits to the same branch
5. **Respond** - Comment when changes are ready for re-review

```
# Make requested changes
git add .
git commit -m "Address review feedback: improve error handling"
git push origin feature/new-emoji-pack
```

## Code Review

All contributions require review before merging.

### As a Contributor

**Responding to reviews:**
- Be open to feedback and suggestions
- Explain your reasoning if you disagree
- Don't take it personally - it's about the code, not you
- Thank reviewers for their time

**Example response:**
```
> Can you add validation for empty room codes?

Good catch! Added validation in commit abc1234. 
Room code now requires exactly 4 alphanumeric characters.
```

### As a Reviewer

**Reviewing others' code:**
- Be respectful and constructive
- Explain why something should change
- Offer suggestions, not demands
- Praise good work when you see it

**Example review comment:**
```
This looks great! One suggestion:

Instead of:
let roomCode = input.value;

Consider:
const roomCode = input.value.trim().toUpperCase();

This ensures consistent room code format even if users 
enter lowercase or extra spaces.
```

## Issue Labels Reference

Understanding labels helps you navigate and contribute effectively. See [[Label Guidelines]] for complete details.

### Priority Labels (Required)

- **priority: high** 🔴 - Critical bugs, must fix next
- **priority: medium** 🟡 - Important features, plan for soon
- **priority: low** 🟢 - Nice to have, backlog items

### Type Labels (Required)

- **bug** - Something broken
- **enhancement** - New feature or improvement
- **documentation** - Docs or README updates
- **question** - Need more information

### Status Labels (Optional)

- **status: in-progress** - Currently being worked on
- **status: needs-review** - Ready for feedback
- **status: blocked** - Blocked by dependencies

### Community Labels

- **good first issue** - Great for newcomers!
- **help wanted** - Extra attention needed

## Getting Help

Stuck? Need guidance? Here's how to get help:

### Before Asking

1. Check the [[FAQ]] for common questions
2. Read [[Architecture]] to understand the codebase
3. Search existing [[GitHub Issues](https://github.com/stevenfarless/ttt/issues)](https://github.com/stevenfarless/ttt/issues)
4. Review [[Troubleshooting]] for common problems

### How to Ask

**Create a GitHub Issue:**
- Use the "Question" label
- Provide context about what you're trying to do
- Include code snippets or screenshots
- Mention what you've already tried

**Start a Discussion:**
- For open-ended questions
- For ideas that aren't quite feature requests
- For architectural decisions

**Comment on Existing Issues:**
- If your question relates to an existing issue
- Tag with `@stevenfarless` if urgent

### Response Time

- Questions answered within **1-3 days**
- Urgent issues tagged with `priority: high` get faster response
- Community members often help too!

## First-Time Contributors

Welcome! We love first-time contributors.

### Finding Your First Issue

Look for issues labeled **`good first issue`**:
- These are specifically chosen for beginners
- Clear scope and requirements
- Low complexity
- Good learning opportunities

**Examples of good first issues:**
- Add new emojis to the picker
- Fix typos in documentation
- Improve CSS styling
- Add accessibility features

### Your First PR

1. Pick a `good first issue`
2. Comment "I'd like to work on this"
3. Wait for assignment (usually same day)
4. Follow the steps above to submit your PR
5. Be patient with review feedback

**Pro tip:** Start small! A successful small PR is better than an abandoned large one.

## Code of Conduct

### Our Standards

**Be Respectful:**
- Use welcoming and inclusive language
- Respect differing viewpoints and experiences
- Accept constructive criticism gracefully
- Focus on what's best for the community

**Be Collaborative:**
- Help others learn and grow
- Share knowledge and resources
- Give credit where credit is due
- Work together towards common goals

**Be Professional:**
- Keep discussions on-topic
- Avoid personal attacks or harassment
- Don't spam or promote unrelated content
- Follow GitHub's [[Community Guidelines](https://docs.github.com/en/site-policy/github-terms/github-community-guidelines)](https://docs.github.com/en/site-policy/github-terms/github-community-guidelines)

### Reporting Issues

If someone violates the code of conduct:
1. Contact the maintainer privately
2. Provide evidence (screenshots, links)
3. Maintainer will investigate and take appropriate action

## Recognition

### Contributors List

Active contributors are recognized in:
- README.md Contributors section
- GitHub's contributor graph
- Release notes for major contributions

### How to Get Recognized

Your contributions will be automatically tracked by GitHub. For significant contributions, you may be added to a CONTRIBUTORS.md file (if created).

## Additional Resources

- [[Architecture]] - Technical overview of the codebase
- [[Branch Strategy]] - Multi-branch workflow explained
- [[Firebase Setup]] - Configure Firebase for local testing
- [[API Reference]] - Firebase data structures and functions
- [[Troubleshooting]] - Common issues and solutions

## Questions?

Still have questions about contributing?

- 📝 Create an issue with the `question` label
- 💬 Start a GitHub Discussion
- 📖 Check the [[FAQ]]
- 🔍 Search existing issues

---

**Thank you for contributing to TTT!** 
