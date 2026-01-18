# ✅ Pre-Push Checklist

**IMPORTANT:** Complete ALL items before pushing to GitHub!

---

## 🔴 CRITICAL (Must Complete)

- [ ] **Remove API key from `invoice_processor.ipynb`**
  - Open the file
  - Find line with: `EURI_API_KEY = "euri-75c4..."`
  - Replace with: `EURI_API_KEY = os.getenv("OPENAI_API_KEY")`
  - Add imports: `import os` and `from dotenv import load_dotenv; load_dotenv()`

- [ ] **Verify `.env` is NOT being pushed**
  - Run: `git status`
  - Ensure `.env` is NOT in the list
  - If it appears, run: `git reset .env`

- [ ] **Verify `invoice.db` is NOT being pushed**
  - Run: `git status`
  - Ensure `invoice.db` is NOT in the list

---

## 🟡 RECOMMENDED (Should Complete)

- [ ] **Review all files being committed**
  - Run: `git status` to see what will be pushed
  - Run: `git diff` to see changes

- [ ] **Search for any remaining secrets**
  - Search all files for "euri-" 
  - Search all files for your API key pattern

- [ ] **Test the app still works**
  - Run: `python run.py`
  - Process a test invoice
  - Verify everything works

---

## 🚀 AFTER PUSHING

- [ ] **IMMEDIATELY rotate your API key**
  - Go to EURI dashboard
  - Generate a new API key
  - Invalidate the old key (the one that was in the notebook)
  - Update your local `.env` file

- [ ] **Verify the repository**
  - Check GitHub to ensure no sensitive files were pushed
  - Review the files in the web interface

---

## 📝 Git Commands to Use

```bash
# 1. Check what will be committed
git status

# 2. Initialize git (if not already done)
git init

# 3. Add all files (respects .gitignore)
git add .

# 4. Check again what's staged
git status

# 5. If .env or invoice.db appear, remove them:
git reset .env
git reset invoice.db

# 6. Commit
git commit -m "Initial commit: Invoice processing system with OCR and Streamlit UI"

# 7. Add remote (replace with your repo URL)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# 8. Push
git branch -M main
git push -u origin main
```

---

## ⚠️ IMPORTANT NOTES

1. **The notebook contains your API key** - This is the most critical issue
2. **Once pushed, it's in git history forever** - Even if you delete it later
3. **Always rotate exposed keys** - Better safe than sorry
4. **Double-check before pushing** - Take your time

---

## ✅ When All Checked

You're ready to push! Follow the git commands above.

**Remember:** After pushing, immediately rotate your API key!
