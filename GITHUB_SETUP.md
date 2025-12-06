# GitHub Setup Guide

This guide will help you publish this project to GitHub.

## Initial Setup

### 1. Initialize Git Repository (if not already done)

```bash
cd /Users/ahnaflabib/School/2025/FALL\ 2025/Machine\ Learning/Final_Project_Ahnaf
git init
```

### 2. Add All Files

```bash
git add .
```

### 3. Create Initial Commit

```bash
git commit -m "Initial commit: VMMR classification pipeline with comprehensive ML experiments"
```

## Publishing to GitHub

### Option 1: Create New Repository on GitHub

1. Go to [GitHub](https://github.com) and create a new repository
2. **Do NOT** initialize with README, .gitignore, or license (we already have these)
3. Copy the repository URL

### Option 2: Use GitHub CLI (if installed)

```bash
gh repo create Final_Project_Ahnaf --public --source=. --remote=origin --push
```

### Option 3: Manual Push

```bash
# Add remote (replace <username> with your GitHub username)
git remote add origin https://github.com/<username>/Final_Project_Ahnaf.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

## File Organization Summary

The following files have been created/updated for GitHub:

✅ **README.md** - Comprehensive project documentation  
✅ **LICENSE** - MIT License  
✅ **requirements.txt** - Python dependencies  
✅ **.gitignore** - Excludes virtual environments, cache files, etc.  
✅ **.gitattributes** - Ensures proper line endings for cross-platform compatibility

## What's Included

- All Jupyter notebooks (`.ipynb` files)
- CSV data files (features and labels)
- Documentation files
- Project requirements PDF

## What's Excluded (via .gitignore)

- Virtual environment (`.venv/`)
- Python cache files (`__pycache__/`)
- Jupyter checkpoints (`.ipynb_checkpoints/`)
- IDE files (`.vscode/`, `.idea/`)
- OS files (`.DS_Store`)
- Test predictions (can be regenerated)

## Large Files Note

The `train_images/` folder contains ~5,000 images. These are **NOT** excluded by default. If you want to exclude them:

1. Uncomment the line in `.gitignore`:
   ```
   VMMR_subset_images 2/train_images/
   ```

2. Or use Git LFS for large files:
   ```bash
   git lfs install
   git lfs track "VMMR_subset_images 2/train_images/**"
   git add .gitattributes
   ```

## Verification

After pushing, verify your repository:

1. Check that all files are visible on GitHub
2. Ensure README.md renders correctly
3. Verify that .gitignore is working (no .venv/ folder visible)
4. Test cloning the repository in a new location to ensure it works

## Next Steps

1. Add a description to your GitHub repository
2. Add topics/tags: `machine-learning`, `classification`, `scikit-learn`, `vehicle-recognition`
3. Consider adding a GitHub Actions workflow for automated testing (optional)
4. Update README with your repository URL if needed

## Troubleshooting

### If you get "repository not found" error:
- Check that the repository name matches
- Verify you have push access
- Try using SSH instead: `git@github.com:<username>/Final_Project_Ahnaf.git`

### If files are too large:
- Use Git LFS for large files
- Or exclude large directories in .gitignore

### If you want to update later:
```bash
git add .
git commit -m "Update: <description of changes>"
git push
```

