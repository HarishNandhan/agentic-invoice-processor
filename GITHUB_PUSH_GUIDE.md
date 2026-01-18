# 🚀 Complete GitHub Push Guide

This guide will walk you through pushing your Invoice Processor project to GitHub safely.

---

## 📋 Overview

Your project is **almost ready** to push to GitHub, but there's **one critical security issue** that must be fixed first.

---

## 🚨 CRITICAL ISSUE: Hardcoded API Key

**Problem:** Your EURI API key is hardcoded in `invoice_processor.ipynb`

**Why it matters:** If you push this to GitHub, anyone can see and use your API key, potentially costing you money.

**Solution:** You have 2 options:

### Option 1: Fix the Notebook (Recommended)

1. Open `invoice_processor.ipynb` in Jupyter or a text editor
2. Find this line (around line 34):
   ```python
   EURI_API_KEY = "euri-75c4aac4b7d3a150a171612310ceac5a25c0979ae99fbc60222490f3a66883da"
   ```
3. Replace it with:
   ```python
   import os
   from dotenv import load_dotenv
   
   load_dotenv()
   EURI_API_KEY = os.getenv("OPENAI_API_KEY")
   MODEL = "gpt-4.1-nano"
   ```
4. Save the file

### Option 2: Exclude Notebooks from Git

Add this line to `.gitignore`:
```
*.ipynb
```

This will prevent all Jupyter notebooks from being pushed to GitHub.

---

## ✅ Step-by-Step Push Process

### Step 1: Create GitHub Repository

1. Go to [github.com](https://github.com) and log in
2. Click the **"+"** icon (top right) → **"New repository"**
3. Fill in:
   - **Repository name:** `invoice-processor` (or your preferred name)
   - **Description:** "AI-powered invoice processing system with OCR and LangGraph agents"
   - **Visibility:** Choose Public or Private
   - **DO NOT** check "Initialize with README" (you already have one)
4. Click **"Create repository"**
5. **Keep this page open** - you'll need the repository URL

### Step 2: Fix the Security Issue

Choose one of the options above (Option 1 or Option 2) and complete it.

### Step 3: Verify Your .gitignore

Your `.gitignore` is already configured correctly. It excludes:
- ✅ `.env` (your API key file)
- ✅ `*.db` (database files)
- ✅ `processed.json` (processing data)
- ✅ `__pycache__/` (Python cache)
- ✅ Virtual environment folders

### Step 4: Initialize Git and Commit

Open your terminal in the project directory and run:

```bash
# Initialize git repository
git init

# Add all files (respects .gitignore)
git add .

# Verify what will be committed
git status
```

**IMPORTANT:** Check the output of `git status`. Make sure:
- ❌ `.env` is NOT listed
- ❌ `invoice.db` is NOT listed
- ❌ `__pycache__/` is NOT listed

If any of these appear, something is wrong with your `.gitignore`.

```bash
# Create your first commit
git commit -m "Initial commit: Invoice processing system with OCR and Streamlit UI"
```

### Step 5: Connect to GitHub

Replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual values:

```bash
# Add GitHub as remote
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Rename branch to main
git branch -M main

# Push to GitHub
git push -u origin main
```

**Example:**
```bash
git remote add origin https://github.com/johndoe/invoice-processor.git
git branch -M main
git push -u origin main
```

### Step 6: Authenticate

GitHub will ask for authentication:

**Option A: Personal Access Token (Recommended)**
1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Give it a name: "Invoice Processor"
4. Select scopes: `repo` (full control of private repositories)
5. Click "Generate token"
6. **Copy the token** (you won't see it again!)
7. Use this token as your password when pushing

**Option B: GitHub CLI**
```bash
# Install GitHub CLI first, then:
gh auth login
```

### Step 7: Verify the Push

1. Go to your GitHub repository in your browser
2. Refresh the page
3. You should see all your files!

**Check these files are NOT there:**
- ❌ `.env`
- ❌ `invoice.db`
- ❌ `__pycache__/`

**Check these files ARE there:**
- ✅ `README.md`
- ✅ `app.py`
- ✅ `requirements.txt`
- ✅ All other project files

### Step 8: IMMEDIATELY Rotate Your API Key

**This is critical!** Even if you fixed the notebook, it's best practice to rotate the key:

1. Go to your EURI dashboard
2. Generate a new API key
3. **Invalidate/delete the old key** (the one that was in the notebook)
4. Update your local `.env` file with the new key:
   ```
   OPENAI_API_KEY=your_new_key_here
   ```
5. Test that the app still works: `python run.py`

---

## 📝 Complete Command Summary

Here's the complete sequence of commands:

```bash
# 1. Initialize git
git init

# 2. Add all files
git add .

# 3. Check what will be committed (IMPORTANT!)
git status

# 4. Commit
git commit -m "Initial commit: Invoice processing system with OCR and Streamlit UI"

# 5. Add remote (replace with YOUR repository URL)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# 6. Push
git branch -M main
git push -u origin main
```

---

## 🔍 Troubleshooting

### "fatal: remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
```

### ".env file is being tracked"
```bash
git rm --cached .env
git commit -m "Remove .env from tracking"
```

### "Authentication failed"
- Make sure you're using a Personal Access Token, not your password
- Generate a new token with `repo` scope
- Use the token as your password

### "Repository not found"
- Double-check the repository URL
- Make sure the repository exists on GitHub
- Verify you have access to it

---

## 📚 Additional Resources

### Update Your README

After pushing, you might want to update the README with:
- Link to your GitHub repository
- Installation instructions
- Demo screenshots
- License information

### Add a License

Consider adding a license file:
- MIT License (permissive)
- Apache 2.0 (permissive with patent grant)
- GPL (copyleft)

Create `LICENSE` file in your repository.

### Add GitHub Actions (Optional)

You could add CI/CD with GitHub Actions:
- Automated testing
- Code quality checks
- Deployment automation

---

## ✅ Final Checklist

Before pushing:
- [ ] Fixed the API key in `invoice_processor.ipynb` OR excluded notebooks
- [ ] Verified `.env` is in `.gitignore`
- [ ] Verified `invoice.db` is in `.gitignore`
- [ ] Ran `git status` and checked no sensitive files are staged
- [ ] Created GitHub repository
- [ ] Ready to rotate API key after pushing

After pushing:
- [ ] Verified files on GitHub (no `.env`, no `invoice.db`)
- [ ] Rotated API key immediately
- [ ] Updated local `.env` with new key
- [ ] Tested app still works

---

## 🎉 Success!

Once you've completed all steps, your project will be safely on GitHub!

**Remember:**
- Never commit API keys or secrets
- Always use environment variables
- Rotate keys if they're ever exposed
- Keep `.gitignore` up to date

---

## 📞 Need Help?

If you encounter any issues:
1. Check the troubleshooting section above
2. Review the error message carefully
3. Search GitHub documentation
4. Ask for help with the specific error message

**Good luck with your push!** 🚀
