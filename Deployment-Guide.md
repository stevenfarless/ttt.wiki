# Deployment Guide

## GitHub Pages Deployment

TTT uses GitHub Pages to host all four versions from a single repository.

### Automatic Deployment

When you push to any of the main branches, GitHub Actions (if configured) automatically deploys to the corresponding path on gh-pages.

### Manual Deployment

To manually deploy a branch to gh-pages:

\`\`\`bash
# Ensure you're on the branch you want to deploy
git checkout alpha  # or beta, main, experimental

# Build process (if applicable)
# npm run build

# Switch to gh-pages branch
git checkout gh-pages

# Create/update the appropriate directory
mkdir -p alpha  # or beta, main, experimental
cp -r ../alpha-build/* alpha/  # Copy built files

# Commit and push
git add .
git commit -m "Deploy alpha version"
git push origin gh-pages
\`\`\`

### gh-pages Structure

\`\`\`
gh-pages/
├── index.html          # Landing page with version selector
├── main/               # Production version
├── beta/               # Beta version
├── alpha/              # Alpha version
└── experimental/       # Experimental version
\`\`\`

### Access URLs

- **Landing Page**: `https://stevenfarless.github.io/ttt/`
- **Main**: `https://stevenfarless.github.io/ttt/main/`
- **Beta**: `https://stevenfarless.github.io/ttt/beta/`
- **Alpha**: `https://stevenfarless.github.io/ttt/alpha/`
- **Experimental**: `https://stevenfarless.github.io/ttt/experimental/`

## Deployment Checklist

Before deploying to production (Main):

- [ ] All tests pass
- [ ] Code reviewed and approved
- [ ] Documentation updated
- [ ] Changelog updated
- [ ] No console errors or warnings
- [ ] Cross-browser testing completed
- [ ] Mobile responsiveness verified
- [ ] Performance metrics acceptable

## Rollback Procedure

If a deployment causes issues:

1. Identify the last working commit
2. Revert to that commit on the affected branch
3. Redeploy to gh-pages
4. Create a hotfix branch to address the issue
5. Document the incident

## Version Release Process

### From Experimental to Alpha
1. Feature is functional
2. Merge experimental branch into alpha
3. Update alpha changelog

### From Alpha to Beta
1. Feature is complete and tested
2. Merge alpha branch into beta
3. Request beta testing

### From Beta to Main
1. Beta testing complete
2. All critical bugs resolved
3. Merge beta branch into main
4. Create release tag
5. Deploy to production
