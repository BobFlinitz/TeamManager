# ⚽ TeamManager

A Progressive Web App to manage your team roster and create balanced teams for training.

## 🚀 Deploy to GitHub Pages

### Step 1 : Create a GitHub repo

1. Go to [github.com](https://github.com) and log in as **BobFlinitz**
2. Create a **new repository** named `TeamManager`
3. **Important** : Set it to **Public**

### Step 2 : Upload the files

```bash
# Clone the repo (replace with your GitHub link)
git clone https://github.com/BobFlinitz/TeamManager.git
cd TeamManager

# Copy all files from the Juniors folder here:
# - index.html
# - repartiteur-equipes.html
# - manifest.json
# - sw.js
# - .nojekyll

# Push to GitHub
git add .
git commit -m "Initial commit: TeamManager PWA"
git push origin main
```

### Step 3 : Enable GitHub Pages

1. Go to your GitHub repo
2. **Settings** → **Pages**
3. Under "Build and deployment"
   - **Source** : `Deploy from a branch`
   - **Branch** : `main` / `/(root)`
4. **Save**

Wait 1-2 minutes, then your app will be live at:
```
https://BobFlinitz.github.io/TeamManager/
```

---

## 📱 Use on iPhone

### From Safari:
1. Go to: `https://BobFlinitz.github.io/TeamManager/`
2. Tap the **Share** button (at the bottom)
3. Tap **Add to Home Screen**
4. The app installs like a native app ⚽

### Benefits:
- ✅ Works offline
- ✅ Access from home screen
- ✅ Full-screen interface
- ✅ All your data saved locally

---

## 💻 Local Development

```bash
# Start a local Python server
python -m http.server 8000

# Open: http://localhost:8000
```

---

## 📋 Features

✅ Manage team roster (add, edit, delete)  
✅ Prepare training (select who's present)  
✅ Generate balanced teams by skill level  
✅ Data saved locally  
✅ Works offline  
✅ Responsive design  

---

**Version** : PWA v1.0  
**Author** : Thomas (BobFlinitz)
