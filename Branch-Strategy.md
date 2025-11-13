# Branch Strategy

TTT uses a multi-branch workflow to manage different stability levels and feature development across all four versions hosted on GitHub Pages.

## Branch Overview

### Main Branch
- **Purpose**: Production-ready stable release
- **Stability**: ✅ Fully tested and stable
- **Current Version**: v2.0.0 (November 12, 2025)
- **Updates**: Only receives bug fixes and stable feature releases
- **Deployment**: Auto-deploys to root path on gh-pages (`/`)
- **Testing Requirements**: Must pass testing in at least two browsers and mobile
- **Firebase Compatibility**: Guaranteed stable room structure

### Beta Branch
- **Purpose**: Pre-release testing and user feedback
- **Stability**: 🟡 Feature-complete but undergoing final testing
- **Updates**: Features from Alpha after initial development completion
- **Deployment**: Auto-deploys to `/beta` path on gh-pages
- **Testing Requirements**: Core functionality verified, edge cases under review
- **Firebase Compatibility**: May have data structure changes vs Main

### Alpha Branch
- **Purpose**: Active feature development
- **Stability**: 🟠 May contain bugs and incomplete features
- **Updates**: New features under active development
- **Deployment**: Auto-deploys to `/alpha` path on gh-pages
- **Testing Requirements**: Basic functionality working, but not fully polished
- **Firebase Compatibility**: Data structure may change without warning

### Experimental Branch
- **Purpose**: Experimental features, prototypes, and major refactors
- **Stability**: 🔴 Unstable, breaking changes expected
- **Updates**: Proof-of-concept features, architectural experiments
- **Deployment**: Auto-deploys to `/experimental` path on gh-pages
- **Testing Requirements**: None - may not work at all
- **Firebase Compatibility**: May use completely different data structures

### gh-pages Branch
- **Purpose**: Hosting all versions via GitHub Pages
- **Structure**: Contains subdirectories for each branch version
- **Deployment**: Automated via GitHub Actions on every push
- **Access**: All versions available at `https://stevenfarless.github.io/ttt/{branch}/`
- **Maintenance**: Managed automatically by deployment workflow

## Promotion Flow

```
Experimental → Alpha → Beta → Main
```

Features move through branches as they mature and gain stability:

1. **Prototype in Experimental** - Test wild ideas, breaking changes OK
2. **Develop in Alpha** - Refine features, make them functional
3. **Test in Beta** - Polish UX, fix bugs, gather feedback
4. **Release to Main** - Stable, production-ready code only

### Example: v2.0.0 Role-Based Architecture

```
Experimental (Oct 2025)
└─> Prototype role-based tracking instead of emoji-based
    
Alpha (Oct 2025)
└─> Implement Host/Guest system, add gradient effects
    
Beta (Nov 2025)
└─> Test duplicate emoji support, fix z-index issues
    
Main (Nov 12, 2025)
└─> v2.0.0 released with stable role-based architecture
```

## Deployment Architecture

### GitHub Actions Workflow

The repository uses GitHub Actions to automatically deploy all branches to the `gh-pages` branch:

**File**: `.github/workflows/deploy-gh-pages.yml`

```
name: Deploy Main to GitHub Pages

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
        with:
          fetch-depth: 0
      
      - name: Deploy to GitHub Pages (main)
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.PERSONAL_TOKEN }}
          publish_branch: gh-pages
          publish_dir: ./
          destination_dir: .
          keep_files: true
```

**Note**: Similar workflows exist for Beta, Alpha, and Experimental branches with different `destination_dir` values.

### URL Structure

| Branch | Path | URL |
|--------|------|-----|
| Main | `/` | `https://stevenfarless.github.io/ttt/` |
| Beta | `/beta` | `https://stevenfarless.github.io/ttt/beta/` |
| Alpha | `/alpha` | `https://stevenfarless.github.io/ttt/alpha/` |
| Experimental | `/experimental` | `https://stevenfarless.github.io/ttt/experimental/` |

## When to Use Each Branch

### For Developers

**Use Experimental when:**
- Testing radical new ideas (e.g., AI opponent, 4x4 grid mode)
- Prototyping major architectural changes
- Experimenting with new Firebase features
- Breaking changes are acceptable

**Use Alpha when:**
- Developing new features for next release
- Implementing feature requests from GitHub Issues
- Adding new emoji packs or visual effects
- Code is functional but may have bugs

**Use Beta when:**
- Preparing for the next stable release
- Conducting final integration testing
- Gathering user feedback on new features
- Code is feature-complete but needs polish

**Use Main when:**
- Making hotfix patches for production bugs
- Merging fully tested features from Beta
- Updating documentation
- Releasing stable version updates

### For Testers

**Test Beta for:**
- Upcoming features before they hit production
- Providing feedback on UX changes
- Verifying bug fixes before release
- Compatibility testing across browsers

**Test Alpha for:**
- Early access to in-development features
- Stress testing new multiplayer functionality
- Reporting bugs during active development

**Avoid Experimental unless:**
- You're specifically asked to test a prototype
- You understand it may not work at all
- You're comfortable with breaking changes

### For Users

**Use Main for:**
- Stable, reliable gameplay experience
- Production games with friends
- Consistent Firebase room structure
- Best mobile performance

**Try Beta to:**
- Preview upcoming features
- Get early access to new emoji packs
- Test experimental UI changes
- Help identify bugs before release

**Try Alpha if:**
- You want bleeding-edge features
- You're comfortable with occasional bugs
- You want to influence feature development
- You're a power user or contributor

**Avoid Experimental:**
- This branch is for development prototypes only
- Not recommended for actual gameplay
- Use at your own risk

## Branch Protection Rules

### Main Branch
- **Direct pushes**: ❌ Blocked
- **Pull requests**: ✅ Required
- **Reviews**: Recommended (1+ approvals)
- **Status checks**: Must pass (if configured)
- **Force pushes**: ❌ Blocked

### Beta, Alpha, Experimental Branches
- **Direct pushes**: ✅ Allowed (for rapid iteration)
- **Pull requests**: Optional but recommended
- **Reviews**: Not required
- **Force pushes**: ⚠️ Allowed but discouraged

## Contributing Guidelines by Branch

### Contributing to Main
1. Fork the repository
2. Create feature branch: `feature/amazing-feature`
3. Develop and test thoroughly (2+ browsers, mobile)
4. Open PR to `main` with detailed description
5. Address review feedback
6. Merge after approval

### Contributing to Beta/Alpha
1. Clone the repository
2. Checkout the target branch: `git checkout alpha`
3. Create feature branch: `alpha/new-feature`
4. Develop and test locally
5. Open PR to `alpha` (or push directly if you have access)
6. Merge when feature is functional

### Contributing to Experimental
1. Clone the repository
2. Checkout experimental: `git checkout experimental`
3. Push experiments directly (breaking changes OK)
4. Document major changes in commit messages
5. No PR required for prototypes

## Version Compatibility Matrix

| Your Version | Can Play With | Firebase Compatible |
|--------------|---------------|---------------------|
| Main (v2.0.0) | Main only | ✅ Yes |
| Beta | Beta only | ⚠️ Maybe |
| Alpha | Alpha only | ⚠️ Maybe |
| Experimental | Experimental only | ❌ Unlikely |
| Main (v1.x) | None (deprecated) | ❌ No (incompatible structure) |

**Important**: Players must be on the same branch version to play together due to potential Firebase schema differences.

## Hotfix Workflow

For urgent production bugs:

1. Create hotfix branch from `main`: `hotfix/fix-room-code-bug`
2. Fix the bug with minimal changes
3. Test thoroughly on `main` deployment
4. Open PR to `main` with `[HOTFIX]` prefix
5. Fast-track review and merge
6. Cherry-pick to `beta` and `alpha` if applicable

## Release Workflow

### Creating a New Stable Release

1. Ensure Beta is stable and tested
2. Update version number in README.md
3. Update CHANGELOG with new features/fixes
4. Open PR from `beta` to `main`
5. Final review and approval
6. Merge to `main` - auto-deploys to production
7. Create GitHub Release with version tag (e.g., `v2.0.0`)
8. Announce release in repository discussions

### Post-Release

1. Pull latest `main` into `beta`, `alpha`, and `experimental`
2. Clear old Firebase test rooms if needed
3. Monitor GitHub Issues for bug reports
4. Begin next development cycle in Alpha

## Branch Lifecycle

```
main (v2.0.0 stable) ─────────────────────────────> (v2.1.0 stable)
                                                            ↑
beta ─────────> (v2.1.0-beta testing) ─────────────────────┘
                        ↑
alpha ──> (v2.1.0-alpha dev) ──────────┘
              ↑
experimental ─┘
```

## Firebase Room Management by Branch

### Main
- Production Firebase project
- Room data persists long-term
- Should implement cleanup for old rooms

### Beta/Alpha/Experimental
- Shared development Firebase project (recommended)
- Room data can be cleared frequently
- Use branch-specific room code prefixes if sharing Firebase instance

**Example**: 
- Main rooms: `ABCD`
- Beta rooms: `B-ABCD`
- Alpha rooms: `A-ABCD`
- Experimental rooms: `X-ABCD`

## Best Practices

### Do's ✅
- Keep Main stable at all times
- Test new features in Alpha/Beta before promoting
- Use semantic versioning (e.g., v2.1.0)
- Document breaking changes in commit messages
- Merge Beta → Main for releases
- Clear experimental Firebase rooms regularly

### Don'ts ❌
- Don't push untested code to Main
- Don't break backward compatibility without incrementing major version
- Don't mix v1.x and v2.x Firebase structures
- Don't force push to Main
- Don't deploy to Main without testing on Beta first
- Don't leave dead branches in the repository

## Questions?

For questions about the branch strategy:
- Open a GitHub Discussion
- Reference this wiki page
- Check [[Contributing Guidelines]] for PR workflow
- See [[Architecture]] for technical implementation details