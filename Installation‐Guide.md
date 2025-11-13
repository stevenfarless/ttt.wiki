# Installation Guide

## Prerequisites

Before you begin, ensure you have:
- A modern web browser (Chrome, Firefox, Safari, or Edge)
- Git installed on your system
- A code editor (VS Code, Sublime Text, etc.)
- Basic knowledge of HTML, CSS, and JavaScript

## Local Development Setup

### 1. Clone the Repository

\`\`\`bash
git clone https://github.com/stevenfarless/ttt.git
cd ttt
\`\`\`

### 2. Choose a Branch

Select the version you want to work with:

\`\`\`bash
# Stable version
git checkout main

# Beta version
git checkout beta

# Alpha version
git checkout alpha

# Experimental version
git checkout experimental
\`\`\`

### 3. Open in Browser

Simply open `index.html` in your web browser:
- Navigate to the project directory
- Double-click `index.html` or right-click and choose "Open with Browser"

### 4. Local Server (Optional)

For a better development experience, use a local server:

\`\`\`bash
# Using Python 3
python -m http.server 8000

# Using Node.js http-server
npx http-server

# Using PHP
php -S localhost:8000
\`\`\`

Then visit `http://localhost:8000` in your browser.

## Project Dependencies

This project uses vanilla JavaScript with no external dependencies for core functionality. Check the specific branch's README for any version-specific requirements.

## Troubleshooting

**Issue**: Game doesn't load  
**Solution**: Check browser console for errors, ensure all files are present

**Issue**: Styles not applying  
**Solution**: Clear browser cache and hard refresh (Ctrl+Shift+R or Cmd+Shift+R)
