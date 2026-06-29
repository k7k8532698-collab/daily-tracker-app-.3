# 📊 Daily Tracker Pro

A powerful, mobile-first personal tracking app to manage your daily tasks, set goals, and achieve your dreams.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-Active-brightgreen.svg)

## ✨ Features

✅ **Daily Task Tracking**
- Track fitness, work, food, sleep, and learning
- Checkboxes for quick marking
- 1-5 star ratings for effort
- Auto-save progress

✅ **Smart Goal Setting**
- Create daily, weekly, monthly, or 90-day goals
- Visual progress bars
- Track multiple goals simultaneously
- Achievement badges and streaks

✅ **Progress Analytics**
- Real-time completion percentage
- Weekly/monthly trends
- Visual progress charts
- Goal completion tracking

✅ **Mobile-First Design**
- Works on iPhone, iPad, Android
- Install as app (no download needed)
- Full offline support
- Touch-optimized interface

✅ **Google Calendar Sync**
- Export to Google Calendar
- Sync reminders
- Backup data automatically
- Download as .ics files

✅ **Custom Categories**
- Add unlimited custom categories
- Organize by your preferences
- Emoji support
- Flexible task structure

✅ **Reminders & Notifications**
- Set multiple daily reminders
- Choose frequency (daily/weekdays/weekends)
- Test reminders before enabling
- Calendar integration

✅ **Data Privacy**
- 100% local storage
- No cloud required
- Your data stays on your device
- Export/backup anytime

## 🚀 Quick Start

### Option 1: Use Online (No Installation)
1. Visit: `https://yourusername.github.io/daily-tracker-app`
2. Start tracking immediately!
3. Data saves automatically

### Option 2: Install as Mobile App

**iPhone/iPad:**
1. Open Safari
2. Visit the app URL
3. Tap Share → Add to Home Screen
4. Name it "Daily Tracker"
5. Open from home screen

**Android:**
1. Open Chrome
2. Visit the app URL
3. Tap Menu (⋮) → Install app
4. Confirm installation
5. Open from app drawer

### Option 3: Download & Use Locally
1. Download `index.html`
2. Save to your device
3. Open in browser
4. Works offline!

## 📱 How to Use

### Daily Tracking
```
1. Open the app
2. Check off completed tasks
3. Rate your effort (⭐)
4. See completion % update
5. Data saves automatically
```

### Goal Setting
```
1. Tap 🎯 Goals tab
2. Click ➕ Add Goal
3. Fill in goal details
4. Set target number
5. Track progress daily
6. Celebrate when complete! 🎉
```

### View Progress
```
1. Tap 📈 Progress tab
2. See all goal progress bars
3. Check completion percentages
4. Review by category
```

### Achievements
```
1. Build streaks (1, 7, 30 days)
2. Complete goals
3. Unlock badges
4. Celebrate wins! 🏆
```

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript
- **Storage:** Local Storage (browser)
- **Offline:** Works completely offline
- **Framework:** Vanilla JS (no dependencies)
- **Responsive:** Mobile-first design

## 📦 Installation from GitHub

### Clone the Repository
```bash
git clone https://github.com/yourusername/daily-tracker-app.git
cd daily-tracker-app
```

### Open Locally
```bash
# Simple HTTP server (Python 3)
python -m http.server 8000

# Then visit: http://localhost:8000
```

### Deploy to GitHub Pages
1. Push to `main` branch
2. Go to Settings → Pages
3. Select `main` branch as source
4. Your app is live at: `https://yourusername.github.io/daily-tracker-app`

## 📂 Project Structure

```
daily-tracker-app/
├── index.html          # Main app file
├── manifest.json       # PWA manifest
├── sw.js              # Service Worker (offline support)
├── README.md          # This file
├── LICENSE            # MIT License
└── docs/
    ├── INSTALL.md     # Detailed installation guide
    ├── USAGE.md       # Complete user guide
    ├── GOALS.md       # Goal setting guide
    └── TROUBLESHOOTING.md
```

## 🌟 Features in Detail

### Daily Tasks
- 💪 Fitness tracking
- 💼 Work progress
- 🍎 Nutrition & water
- 😴 Sleep & rest
- 🇬🇧 Learning & development
- ➕ Add custom categories

### Goals System
- 🎯 Create unlimited goals
- 📈 Track progress visually
- 🏆 Unlock achievements
- 🔥 Build streaks
- 📊 See analytics

### Reminders
- 🔔 Multiple reminder times
- 📅 Choose frequency
- 🔊 Test before enabling
- 📱 Push notifications
- 🎯 Goal-specific alerts

### Data Management
- 💾 Auto-save to device
- 📤 Export as JSON
- 📥 Import from backup
- 🗑️ Clear data safely
- ☁️ Google Calendar sync

## 🎨 Customization

### Change Colors
Edit `index.html` - modify CSS variables:
```css
--primary: #1e40af;
--success: #10b981;
--accent: #3b82f6;
```

### Add Tasks
Modify the task categories in the HTML form section.

### Change App Name
Update `<title>` and manifest.json

## 📊 Data Storage

All data stored locally:
- Tasks: `localStorage['YYYY-MM-DD']`
- Goals: `localStorage['trackerGoals']`
- Settings: `localStorage['trackerSettings']`

**Backup automatically:**
- Download data as JSON
- Import into Google Calendar
- Export to CSV format

## 🔒 Privacy & Security

✅ No server required
✅ No data collection
✅ No tracking
✅ 100% private
✅ Local storage only
✅ Open source code

## 🐛 Troubleshooting

### Data not saving?
- Clear browser cache
- Check localStorage is enabled
- Try different browser

### App not working offline?
- Install as PWA first
- Check service worker status
- Enable offline in settings

### Can't add to home screen?
- Use Safari (iPhone) or Chrome (Android)
- Have latest browser version
- Clear browser data

See [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for more help.

## 🤝 Contributing

Issues and Pull Requests welcome!

1. Fork the repository
2. Create feature branch
3. Make changes
4. Submit PR with description

## 📝 License

MIT License - Feel free to use, modify, and share!

See [LICENSE](LICENSE) file for details.

## 🎯 Roadmap

- [ ] Dark mode
- [ ] Cloud sync (Firebase)
- [ ] Multi-device sync
- [ ] Social sharing
- [ ] Analytics dashboard
- [ ] Widget support
- [ ] Native mobile app

## 💬 Support

- 📧 Issues tab for bugs
- 💡 Discussions for features
- 📖 Check docs folder for guides

## 🌍 Live Demo

Visit: **[https://yourusername.github.io/daily-tracker-app](https://yourusername.github.io/daily-tracker-app)**

## ⭐ Show Your Support

If you find this app useful, please:
- ⭐ Star this repo
- 🔗 Share with friends
- 📣 Spread the word
- 💬 Leave feedback

## 👨‍💻 Author

Created with ❤️ for personal productivity

---

**Made with ❤️ for people who want to track and achieve their goals.**

Start your journey today! 🚀
