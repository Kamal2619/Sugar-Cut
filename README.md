# 🍬 SugarCut — Your Personal Sugar Monitor

A beautiful, fully private sugar intake monitoring app that runs 100% in your browser.
No server, no account, no data leaving your device. Host it free on GitHub Pages.

---

## ✨ Features

| Feature | Details |
|---|---|
| 📋 Daily food log | Add any food/drink with sugar content |
| ⚡ Quick-add chips | 12 common Indian/global foods pre-loaded |
| 📊 Progress ring | Live ring shows your daily budget at a glance |
| 🔥 Streak tracker | Consecutive days under goal |
| 📈 7-day history | Bar chart + daily breakdown |
| 💡 Smart insights | Personalised tips based on your data |
| 📤 Export data | Download your full history as JSON |
| 🔒 100% private | All data in browser localStorage only |

---

## 🚀 Host on GitHub Pages (Free — 5 Steps)

### Step 1 — Create a GitHub account
Go to [github.com](https://github.com) → Sign Up (free).

### Step 2 — Create a new repository
1. Click the **+** icon → **New repository**
2. Name it exactly: `sugarcut` (or any name you like)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the file
1. In your new repository, click **Add file → Upload files**
2. Drag and drop `index.html` into the upload box
3. Scroll down → click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to **Settings** (top menu of your repo)
2. Scroll to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Choose **main** branch → **/ (root)** folder
5. Click **Save**

### Step 5 — Your site is live!
Wait ~60 seconds. Your URL will be:
```
https://YOUR-USERNAME.github.io/sugarcut/
```
Bookmark it. Open it every day to log your sugar.

---

## 📱 Add to Home Screen (Make it feel like an app)

**iPhone/iPad:** Open in Safari → Share icon → "Add to Home Screen"  
**Android:** Open in Chrome → Menu (⋮) → "Add to Home screen"

Now it opens full-screen like a native app!

---

## 🧠 Parametric Design — How It Works

SugarCut is built around these key parameters you control:

### 1. Daily Sugar Goal (g)
The central parameter. All visualisations, status indicators, and insights adapt to this.
- **WHO strict:** 25g (recommended for health benefits)
- **AHA Men:** 36g
- **AHA Women:** 24g
- **Moderate:** 40g (good starting point if you consume a lot now)
- **Gradual cut:** 50g (step-down over months)

**Strategy:** Start at your current average, then reduce by 5g every 2 weeks.

### 2. Food Sugar Values (g per serving)
Each log entry captures the sugar grams per serving. Reference:

| Food | Sugar |
|---|---|
| Coke 330ml | 35g |
| Minute Maid OJ 200ml | 18g |
| Chai with sugar+milk | 10g |
| Mango 100g | 14g |
| Packaged biscuits (2) | 6g |
| Plain dahi 100g | 4g |
| Ketchup 1 tbsp | 4g |
| Sports drink 500ml | 32g |

### 3. Streak (days)
Number of consecutive days you stayed under your goal. Resets if you go over.

### 4. Weekly Score (days under goal / 7)
Your consistency score for the past week. Aim to improve it by 1 day each week.

---

## 🔄 Suggested Reduction Plan

| Week | Goal |
|---|---|
| Week 1–2 | Measure only. Log everything, no target pressure. |
| Week 3–4 | Set goal at your average − 10g |
| Month 2 | Reduce by 5g |
| Month 3 | Reduce by another 5g |
| Month 4+ | Maintain WHO/AHA target |

---

## 🛠 Customisation

Want to add your own quick-add foods? Open `index.html` in a text editor and find the `QUICK_FOODS` array near line 210. Add entries like:
```javascript
{ name: 'Lassi 200ml', sugar: 22 },
{ name: 'Samosa 1pc', sugar: 3 },
```

---

*SugarCut stores all data in your browser's localStorage. Clearing browser data will erase it — use the Export feature regularly.*
