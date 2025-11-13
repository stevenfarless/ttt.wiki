# Branch Strategy

TTT uses a multi-branch workflow to manage different stability levels and feature development.

## Branch Overview

### Main Branch
- **Purpose**: Production-ready stable release
- **Stability**: ✅ Fully tested and stable
- **Updates**: Only receives bug fixes and stable feature releases
- **Deployment**: Auto-deploys to production path on gh-pages

### Beta Branch
- **Purpose**: Pre-release testing
- **Stability**: ⚠️ Feature-complete but undergoing testing
- **Updates**: Features from Alpha after initial testing
- **Deployment**: Auto-deploys to beta path on gh-pages

### Alpha Branch
- **Purpose**: Active development
- **Stability**: ⚠️ May contain bugs
- **Updates**: New features under development
- **Deployment**: Auto-deploys to alpha path on gh-pages

### Experimental Branch
- **Purpose**: Experimental features and prototypes
- **Stability**: ❌ Unstable, breaking changes expected
- **Updates**: Proof-of-concept features, major refactors
- **Deployment**: Auto-deploys to experimental path on gh-pages

### gh-pages Branch
- **Purpose**: Hosting all versions via GitHub Pages
- **Structure**: Contains subdirectories for each version
- **Access**: All versions available at the same base URL

## Promotion Flow

\`\`\`
Experimental → Alpha → Beta → Main
\`\`\`

Features move through branches as they mature:
1. Prototype in **Experimental**
2. Develop in **Alpha**
3. Test in **Beta**
4. Release to **Main**

## When to Use Each Branch

### Developers
- Use **Experimental** for trying new ideas
- Use **Alpha** for feature development
- Use **Beta** for integration testing

### Testers
- Test **Beta** for upcoming releases
- Report bugs against **Main** for production issues

### Users
- Use **Main** for stable experience
- Try **Beta** to preview upcoming features
