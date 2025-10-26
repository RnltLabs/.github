# RNLT Labs Organization Templates

This repository contains **organization-wide workflow templates** for all RNLT Labs repositories.

## 🚀 Available Workflow Templates

### 1. Auto Versioning (PR Labels) ⭐ Recommended

**File**: `version-bump-label.yml`

Automatically bumps version based on **PR labels** when merging to `main`.

**How to use**:
1. Add ONE label to your PR before merging:
   - `release:major` - Breaking changes (1.0.3 → 2.0.0)
   - `release:minor` - New features (1.0.3 → 1.1.0)
   - `release:patch` - Bugfixes (1.0.3 → 1.0.4)

2. Merge PR → Version bumps automatically!

**Example**:
```bash
gh pr create --title "Add new feature" --label "release:minor"
# After merge → Version: 1.0.3 → 1.1.0
```

---

### 2. Auto Versioning (Conventional Commits)

**File**: `version-bump-conventional.yml`

Automatically bumps version based on **commit messages** in conventional format.

**How to use**:
1. Use conventional commit messages:
   - `feat: Add new feature` → minor bump
   - `fix: Fix bug` → patch bump
   - `feat!: Breaking change` or `BREAKING CHANGE:` → major bump

2. Push to `main` → Version bumps automatically!

**Example**:
```bash
git commit -m "feat: Add cookie consent banner"
git push origin main
# → Version: 1.0.3 → 1.1.0
```

---

## 📦 How to Add to Your Repository

### Option 1: Use GitHub UI (Easiest)

1. Go to your repository
2. Click **Actions** tab
3. Click **New workflow**
4. Scroll to **Workflows created by RNLT Labs**
5. Click **Configure** on the template you want
6. Commit the workflow file

### Option 2: Manual Setup

```bash
# In your repository:
mkdir -p .github/workflows

# Copy the template you want:
# For PR Label versioning:
curl -o .github/workflows/version-bump.yml \
  https://raw.githubusercontent.com/RnltLabs/.github/main/workflow-templates/version-bump-label.yml

# OR for Conventional Commits:
curl -o .github/workflows/version-bump.yml \
  https://raw.githubusercontent.com/RnltLabs/.github/main/workflow-templates/version-bump-conventional.yml

git add .github/workflows/version-bump.yml
git commit -m "chore: Add auto versioning workflow"
git push
```

---

## 🔧 Requirements

Your repository must have:
- ✅ `package.json` file (for npm version command)
- ✅ `main` branch as default branch
- ✅ Node.js project

---

## 📖 Semantic Versioning (SemVer)

We follow [Semantic Versioning 2.0.0](https://semver.org/):

```
MAJOR.MINOR.PATCH
  |     |     |
  |     |     └─ Bugfixes (1.0.3 → 1.0.4)
  |     └─────── New features (1.0.3 → 1.1.0)
  └───────────── Breaking changes (1.0.3 → 2.0.0)
```

**Rules**:
- **MAJOR**: Incompatible API changes
- **MINOR**: Backwards-compatible new features
- **PATCH**: Backwards-compatible bugfixes

---

## 🎯 Best Practices

### For PR Label Workflow:

1. ✅ Always add a `release:*` label before merging to `main`
2. ✅ Use `release:patch` for most bugfixes
3. ✅ Use `release:minor` for new features
4. ✅ Use `release:major` sparingly (breaking changes only)
5. ✅ Write good PR descriptions (they become release notes!)

### For Conventional Commits Workflow:

1. ✅ Use conventional commit format: `type: description`
2. ✅ Common types:
   - `feat:` - New features
   - `fix:` - Bugfixes
   - `docs:` - Documentation only
   - `chore:` - Maintenance tasks
3. ✅ Add `!` or `BREAKING CHANGE:` for breaking changes
4. ✅ Example: `feat!: Redesign authentication API`

---

## 🔍 Troubleshooting

### Q: Version didn't bump after merging PR
**A**:
- For **PR Labels**: Check if PR had a `release:*` label
- For **Conventional Commits**: Check if commit message followed format

### Q: Wrong version bump
**A**: Manually fix:
```bash
git tag -d v1.1.0  # Delete wrong tag locally
git push origin :refs/tags/v1.1.0  # Delete from GitHub
npm version 1.0.4  # Correct version
git push --follow-tags
```

### Q: Can I skip version bump?
**A**:
- For **PR Labels**: Don't add any `release:*` label
- For **Conventional Commits**: Use `chore:` or `docs:` commit type

---

## 📊 What Gets Created

When version bumps:

1. ✅ `package.json` version updated
2. ✅ Git tag created (e.g., `v1.1.0`)
3. ✅ Tag pushed to GitHub
4. ✅ GitHub Release created with release notes
5. ✅ Commit message: `chore(release): Release v1.1.0 [skip ci]`

---

## 🔐 Permissions

The workflows use `GITHUB_TOKEN` which has permissions to:
- ✅ Read repository code
- ✅ Create commits and tags
- ✅ Create releases

No additional secrets required!

---

## 🆘 Support

For questions or issues:
- **GitHub Issues**: [RnltLabs/.github/issues](https://github.com/RnltLabs/.github/issues)
- **Email**: hello@rnltlabs.de
- **Documentation**: See individual workflow files for detailed comments

---

## 📝 License

These templates are available for use across all RNLT Labs repositories.

**Last Updated**: 2025-10-26
**Maintained By**: RNLT Labs DevOps Team
