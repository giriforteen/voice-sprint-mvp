# 🎯 Voice Sprint MVP - Quick Start

**Single Scenario Prototype: "Asking for Clarity"**

---

## 🚀 Get Running in 5 Minutes

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm start
```

Opens at `http://localhost:3000`

---

## 📦 What's Included

- ✅ **1 Complete Scenario** - Asking for Clarity (90 seconds)
- ✅ **4-Dimension Feedback** - Clarity, Respect, Solution-Focus, Assertiveness
- ✅ **3 Alternative Responses** - Passive, Aggressive, Assertive examples
- ✅ **Mobile-First PWA** - Forteen Design System v1.0
- ✅ **Rule-Based Scoring** - Instant feedback engine

---

## 🎨 Design System

Colors:
- **Primary:** Purple #5B5F97 (Voice Sprint branding)
- **Success:** Green #4CAF50 (high scores)
- **Alert:** Orange #FF9800 (needs work)

Components from `forteen-components.jsx`:
- Button, Card, Badge, ProgressTracker, AudioToggle

---

## 📱 Test on Mobile

**Chrome DevTools:**
1. Open DevTools (F12)
2. Toggle device toolbar (Ctrl+Shift+M)
3. Select "iPhone 12 Pro" or "Pixel 5"
4. Test touch interactions

**Test URLs:**
- Local: `http://localhost:3000`
- Your IP: `http://[your-ip]:3000` (access from phone on same network)

---

## 🌐 Deploy to GitHub Pages

```bash
# Update package.json homepage:
"homepage": "https://yourusername.github.io/voice-sprint-mvp"

# Deploy
npm run deploy
```

Live at: `https://yourusername.github.io/voice-sprint-mvp`

---

## ✅ Beta Test Checklist

- [ ] 5-10 users recruited (junior analysts, 20-25 years old)
- [ ] Share link + Google Form feedback
- [ ] Collect: completion rate, scores, testimonials
- [ ] Success = 70%+ complete + 3.5+/5 rating

**Success → Build Option 2 (Scenarios 1-4)**

---

## 🐛 Troubleshooting

**"Module not found" error:**
```bash
# Make sure these files are in src/:
- forteen-components.jsx
- forteen-design-system.css
- scenarios.js
- feedbackEngine.js
```

**Styling broken:**
```javascript
// Check index.js has:
import './forteen-design-system.css';
```

**Build fails:**
```bash
rm -rf node_modules package-lock.json
npm install
```

---

## 📊 View Analytics

```javascript
// In browser console:
JSON.parse(localStorage.getItem('voiceSprintAnalytics'))

// Shows all user attempts with scores
```

---

## 📁 Project Structure

```
src/
├── App.jsx               ← Main component (3 screens: landing, scenario, feedback)
├── scenarios.js          ← Scenario 1 data + alternatives
├── feedbackEngine.js     ← Rule-based scoring logic
├── forteen-components.jsx    ← Reusable UI components
└── forteen-design-system.css ← Styles & utilities

public/
├── index.html            ← PWA meta tags
└── manifest.json         ← PWA config (purple theme)
```

---

## 🎯 Key Features to Test

1. **Landing → Scenario:** "Start Scenario" button works
2. **View Examples:** Shows 3 alternatives with scores
3. **Text Input:** Type response, can't submit empty
4. **Feedback:** 4 dimensions scored, visual progress bars
5. **Try Again:** Returns to scenario, clears previous response
6. **Mobile:** 320px width works, buttons are 44px+ touch targets

---

## 📞 Next Steps

**After Beta Test:**
1. Analyze feedback (what worked, what confused users)
2. Collect testimonials (1-2 sentence quotes)
3. Decide: Option 2 (build scenarios 2-4) or iterate on Scenario 1
4. Soft launch: Instagram story, LinkedIn post, email list

**If Beta Successful (70%+ completion, 3.5+/5 rating):**
→ **Proceed to Option 2: Surviving Level Complete (Scenarios 1-4)**

---

## 📚 Documentation

- **DEPLOYMENT_GUIDE.md** - Complete setup, testing, deployment instructions
- **Voice_Sprint_Development_Plan.md** - Full product vision, roadmap, all 12 scenarios
- **forteen-components.jsx** - Component usage examples in comments

---

## 🎉 You Built This!

A working Voice Sprint MVP with:
- Professional design system
- Smart feedback engine  
- Mobile-first PWA
- Ready for beta testing

**Time investment:** 1 day setup + 3-5 days beta = Launch in 1 week!

**Let's go! 🚀**
