# Tier Master OS 🎮

**A sleek, single-file tier list management application with a cyberpunk aesthetic.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

> Create, organize, and manage tier lists with style. No dependencies, no build process, just open and use.

---

## ✨ Features

### 🎨 **Beautiful UI**
- Cyberpunk dark theme with purple/pink gradients
- Glassmorphism effects
- Smooth animations and transitions
- Fully responsive (mobile, tablet, desktop)

### 📁 **Folder Management**
- Create unlimited folders
- Organize tier lists by category
- Quick folder switching
- Global export/import all folders

### 🗂️ **Tier List System**
- Create custom tiers (S, A, B, C, D, F or any name)
- Drag & drop items between tiers (desktop)
- Long-press drag on mobile devices
- Reorder tiers easily

### 🎴 **Item Cards**
- 120×160px cards with images
- Name + subtitle support
- Automatic image compression
- Copy item names to clipboard
- Context menu (move, edit, delete)

### 💾 **Data Management**
- LocalStorage persistence (5MB quota)
- Export individual folders as JSON
- Export all data as backup
- Import & merge with conflict resolution
- Cross-tab synchronization

### 🚀 **Performance**
- Single HTML file (83.81 KB)
- No external dependencies
- Debounced auto-save
- Optimized image compression
- Instant load time

---

## 🚀 Quick Start

### Option 1: Download & Open
1. Download `index.html`
2. Double-click to open in your browser
3. Start creating tier lists!

### Option 2: Clone Repository
```bash
git clone https://github.com/yourusername/tier-master-os.git
cd tier-master-os
# Open index.html in your browser
```

### Option 3: Run Local Server
```bash
# Python 3
python -m http.server 8000

# Then visit: http://localhost:8000
```

---

## 📖 Usage Guide

### 1️⃣ Create Your First Folder
```
Dashboard → "+ Create New Folder" → Name it → "Create"
```

### 2️⃣ Add Tiers
- **Quick**: Click "Initialize Standard Tiers (S-F)"
- **Custom**: Click "Start from Scratch" → "+ Add Tier"

### 3️⃣ Add Items
```
Click purple "+" button → Enter details → Upload image → "Add Item"
```

### 4️⃣ Organize
- **Desktop**: Drag & drop cards between tiers
- **Mobile**: Long-press card, then drag to new tier

### 5️⃣ Backup Your Data
```
Dashboard → "💾 Export All Data" → Save JSON file
```

📚 **[Full Documentation](docs/START_HERE.md)** | 🚀 **[Quick Start Guide](docs/QUICKSTART.md)** | 📋 **[Feature List](docs/FEATURES.md)**

---

## 🎯 Key Controls

| Action | Desktop | Mobile |
|--------|---------|--------|
| **Open Menu** | Click ⋮ | Tap ⋮ |
| **Drag Item** | Click & drag | Long-press & drag |
| **Copy Name** | Click card | Tap card |
| **Close Modal** | Esc / Click X | Tap X |
| **Submit Form** | Enter / Click button | Tap button |

---

## 🛠️ Technical Stack

```
Single HTML File (83.81 KB)
├── HTML5 (Semantic, Drag & Drop API)
├── CSS3 (Flexbox, Grid, Animations)
└── JavaScript ES6+ (No frameworks!)
    ├── LocalStorage API
    ├── Canvas API (compression)
    ├── Touch Events API
    └── File API
```

### Browser Support
| Browser | Version | Status |
|---------|---------|--------|
| Chrome | 90+ | ✅ Fully Supported |
| Firefox | 88+ | ✅ Fully Supported |
| Safari | 14+ | ✅ Fully Supported |
| Edge | 90+ | ✅ Fully Supported |
| Mobile Safari | iOS 13+ | ✅ Fully Supported |
| Chrome Mobile | Android 5+ | ✅ Fully Supported |

---

## 📦 Project Structure

```
tier-master-os/
├── index.html              # Main application (83.81 KB) ⭐
├── README.md               # This file
├── LICENSE                 # MIT License
├── .gitignore              # Git ignore rules
├── docs/
│   ├── START_HERE.md       # Project overview
│   ├── QUICKSTART.md       # 5-minute tutorial
│   ├── FEATURES.md         # Complete feature list
│   ├── QUICK_REFERENCE.md  # Feature reference
│   ├── IMPLEMENTATION_SUMMARY.md  # Technical changes
│   └── COMPLETION_REPORT.md       # Development report
└── archive/
    └── plan.md             # Development roadmap
```

---

## 🎨 Screenshots

### Dashboard
Manage folders and organize your tier lists by category.

### Tier Manager
Create tiers, add items, and organize with drag & drop.

### Mobile View
Fully responsive with touch-optimized controls.

---

## 🐛 Known Limitations

| Limitation | Workaround |
|------------|------------|
| 5MB localStorage limit | Export data, clean up, re-import |
| No cloud sync | Use export/import manually |
| Single-tab saves win | Use cross-tab sync carefully |

---

## 🤝 Contributing

Contributions welcome! Here's how:

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing`)
5. Open Pull Request

### Ideas for Contributions
- [ ] Cloud sync (Firebase, Supabase)
- [ ] PWA support
- [ ] Custom themes
- [ ] Advanced search
- [ ] CSV import/export
- [ ] Print/PDF export
- [ ] Keyboard navigation
- [ ] ARIA accessibility

---

## 📜 License

MIT License - see [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Design inspired by cyberpunk aesthetics
- Built with vanilla web technologies
- Tested across modern browsers

---

## 📞 Support

- 📖 **Docs**: [docs/START_HERE.md](docs/START_HERE.md)
- 🐛 **Issues**: [GitHub Issues](https://github.com/yourusername/tier-master-os/issues)
- 💬 **Questions**: Open a discussion

---

<div align="center">

**Made with ❤️ using pure HTML, CSS, and JavaScript**

⭐ **Star this repo if you find it useful!** ⭐

</div>
- **Notifications**: Toast notifications for all actions
- **Keyboard Support**: ESC to close modals

## 🚀 How to Use

### Getting Started
1. **Open** `index.html` in a modern web browser
2. **Create a Folder** by clicking "+ Create New Folder"
3. **Open the Folder** and add tiers (or click "Initialize Standard Tiers")
4. **Add Items** by clicking the **+** FAB button (bottom-right)

### Managing Items
1. **Add Item**: Click the floating **+** button to open the form
   - Enter name and subtitle
   - Add image by URL or file upload
2. **Edit Item**: Tap the **⋮** menu on any card → "Edit"
3. **Move Item**: Tap **⋮** → "Move to [Tier]" or drag-and-drop
4. **Delete Item**: Tap **⋮** → "Delete" or long-press on mobile

### Drag & Drop (Desktop)
- Click and drag a card to another tier
- Drop zone highlights when hovering
- Release to complete the move

### Touch Drag (Mobile)
- Long-press a card for 500ms
- A ghost element follows your finger
- Release over a tier to move the item
- Scrolling is disabled during drag for better control

### Data Backup
1. Click the floating **+** button to open the item form
2. Scroll to "Folder Actions" section
3. **Export Folder**: Download JSON backup
4. **Import/Merge**: Upload a JSON file to merge data

## 📊 Data Structure

```json
{
  "folders": [
    {
      "id": "1234567890-abc123",
      "name": "My Tier List",
      "data": {
        "mangaTiers": [
          {
            "id": "tier-1",
            "name": "S",
            "items": [
              {
                "id": "item-1",
                "name": "Attack on Titan",
                "subtitle": "Isayama Hajime",
                "image": "data:image/jpeg;base64,..."
              }
            ]
          }
        ],
        "authorTiers": [
          {
            "id": "tier-2",
            "name": "A",
            "items": []
          }
        ]
      }
    }
  ]
}
```

## ⌨️ Keyboard Shortcuts

- **ESC**: Close any open modal
- **Click Card**: Copy item name to clipboard
- **⋮ Menu**: Open context menu for item options

## 🎨 Theme

- **Primary Gradient**: Purple (#a78bfa) → Pink (#ec4899)
- **Background**: Deep grey (#0f0f0f)
- **Glassmorphism**: Blur (10px) with transparent glass panels
- **Accent Colors**: Success (Green), Danger (Red), Neutral (Grey)

## 📱 Browser Compatibility

**Recommended:**
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (iOS 13+)
- Samsung Internet

**Desktop:** All modern browsers
**Mobile:** Android Chrome, Firefox, Safari iOS

## 💾 Storage

- **LocalStorage**: 5MB quota (typical browser limit)
- **Auto-Save**: Changes saved automatically with debouncing
- **Persistence**: Data survives browser restarts
- **Cross-Tab**: Changes sync across browser tabs in real-time

## 🔧 Technical Details

### Single File Architecture
- **No Dependencies**: Pure HTML, CSS, and vanilla JavaScript
- **Optimized**: ~100KB file size
- **Self-Contained**: Works offline after initial load

### Performance Features
- **Debounced Saves**: Batch updates for better performance
- **Lazy Rendering**: DOM updates only when necessary
- **Touch Optimization**: Separate mobile drag system
- **Image Compression**: Reduces file size for storage

### Accessibility
- **Color Contrast**: WCAG AA compliant
- **Keyboard Navigation**: All features accessible via keyboard
- **Touch-Friendly**: 48px minimum touch targets
- **Semantic HTML**: Proper heading hierarchy and labels

## 🐛 Known Limitations

1. **Storage Quota**: 5MB limit (typical browser localStorage)
2. **Image Compression**: Images resized to max 250px width
3. **No Cloud Sync**: Data stored locally only (use export/import for backup)
4. **Browser Specific**: Data not shared across browsers on same device

## 📈 Future Enhancements

Potential features for future versions:
- Cloud synchronization (Firebase/Supabase)
- Image cropping tools
- Custom color themes
- Sharing/collaboration features
- Search and filter functionality
- Tier list templates

## 📝 License

This project is provided as-is for personal use.

## 🙏 Credits

Built with pure web technologies:
- HTML5 for structure
- CSS3 for glassmorphism effects
- Vanilla JavaScript for all functionality

---

**Version**: 1.0.0 (Complete)  
**Last Updated**: December 2025
