# Contributing to Tier Master OS

First off, thank you for considering contributing to Tier Master OS! 🎉

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Coding Guidelines](#coding-guidelines)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)

---

## 📜 Code of Conduct

This project follows a simple code of conduct:

- Be respectful and inclusive
- Accept constructive criticism gracefully
- Focus on what's best for the project
- Show empathy towards other contributors

---

## 🤝 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues. When creating a bug report, include:

- **Clear title and description**
- **Steps to reproduce**
- **Expected vs actual behavior**
- **Browser and version**
- **Screenshots** (if applicable)
- **Console errors** (F12 → Console tab)

### Suggesting Enhancements

Enhancement suggestions are welcome! Please include:

- **Clear use case**
- **Why this would be useful**
- **Potential implementation approach**
- **Examples from other apps** (if applicable)

### Your First Code Contribution

Unsure where to begin? Look for issues tagged with:

- `good first issue` - Simple changes, great for beginners
- `help wanted` - Issues where we need community help
- `documentation` - Improvements to docs

---

## 🛠️ Development Setup

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Text editor (VS Code, Sublime, etc.)
- Basic knowledge of HTML, CSS, JavaScript

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/tier-master-os.git
   cd tier-master-os
   ```

2. **Open in browser**
   ```bash
   # Just open index.html in your browser
   # Or use a local server:
   python -m http.server 8000
   ```

3. **Make changes**
   - Edit `index.html` directly
   - Test in multiple browsers
   - Check browser console for errors

4. **Test thoroughly**
   - Create folders
   - Add tiers and items
   - Test drag & drop
   - Test mobile responsiveness
   - Test export/import
   - Refresh page to test persistence

---

## 📝 Coding Guidelines

### Single-File Architecture

This is a **single HTML file** project. All code goes in `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        /* CSS here */
    </style>
</head>
<body>
    <!-- HTML here -->
    <script>
        // JavaScript here
    </script>
</body>
</html>
```

### JavaScript Style

```javascript
// ✅ Good: Clear function names
function createFolder(folderName) {
    // Implementation
}

// ✅ Good: ES6+ features
const folders = appState.folders.filter(f => f.id !== folderId);

// ✅ Good: Comments for complex logic
// Calculate storage usage percentage
const percentage = Math.min(Math.round((usedMB / quotaMB) * 100), 100);

// ❌ Bad: Unclear names
function cf(n) {
    // What does this do?
}

// ❌ Bad: No error handling
function saveData() {
    localStorage.setItem('data', JSON.stringify(data)); // Can throw!
}
```

### CSS Style

```css
/* ✅ Good: Logical grouping with comments */
/* ===== BUTTONS ===== */
.btn-primary {
    background: linear-gradient(135deg, #a78bfa 0%, #ec4899 100%);
    color: #fff;
}

/* ✅ Good: Consistent naming */
.item-card { }
.item-card-overlay { }
.item-card-image { }

/* ❌ Bad: Random organization */
.btn-primary { }
.tier-row { }
.btn-secondary { }
```

### HTML Style

```html
<!-- ✅ Good: Semantic HTML -->
<section id="contentArea"></section>
<button class="btn-primary" onclick="handleClick()">Save</button>

<!-- ✅ Good: Accessibility -->
<input type="text" id="itemName" placeholder="Enter name..." aria-label="Item name">

<!-- ❌ Bad: Non-semantic -->
<div id="contentArea"></div>
<div class="btn-primary" onclick="handleClick()">Save</div>
```

### Code Organization

Keep functions logically grouped:

```javascript
// ===== DATA LAYER =====
function loadDataFromStorage() { }
function saveDataToStorage() { }

// ===== FOLDER MANAGEMENT =====
function createFolder() { }
function deleteFolder() { }

// ===== ITEM MANAGEMENT =====
function addItem() { }
function deleteItem() { }
```

---

## 💾 Commit Guidelines

### Commit Message Format

```
<type>: <subject>

<body>

<footer>
```

### Types

- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation only
- **style**: Formatting (no code change)
- **refactor**: Code restructuring
- **perf**: Performance improvement
- **test**: Adding tests
- **chore**: Maintenance

### Examples

```bash
# Good commits
git commit -m "feat: add global export all data button"
git commit -m "fix: localStorage persistence with debounced save"
git commit -m "docs: update README with new features"
git commit -m "style: improve mobile responsive breakpoints"

# Bad commits
git commit -m "fixed stuff"
git commit -m "updates"
git commit -m "wip"
```

---

## 🔀 Pull Request Process

### Before Submitting

1. **Test thoroughly**
   - Desktop browsers (Chrome, Firefox, Safari, Edge)
   - Mobile browsers (iOS Safari, Chrome Mobile)
   - Different screen sizes
   - All features still work

2. **Check file size**
   ```bash
   # Should be under 100 KB
   ls -lh index.html
   ```

3. **Verify localStorage works**
   - Create data
   - Refresh page
   - Data should persist

4. **Check console for errors**
   - Open F12 → Console
   - Should be clean (no red errors)

### Submitting PR

1. **Create descriptive title**
   ```
   ✅ feat: Add dark/light theme toggle
   ❌ Update index.html
   ```

2. **Write clear description**
   ```markdown
   ## What does this PR do?
   Adds ability to toggle between dark and light themes.

   ## How to test?
   1. Open app
   2. Click theme toggle button
   3. Verify colors change
   4. Refresh page
   5. Theme should persist

   ## Screenshots
   [Attach screenshots]
   ```

3. **Link related issues**
   ```markdown
   Closes #123
   Related to #456
   ```

4. **Wait for review**
   - Address feedback promptly
   - Make requested changes
   - Keep discussion civil

---

## 🧪 Testing Checklist

Before submitting, verify:

- [ ] **Folder Management**
  - [ ] Create folder works
  - [ ] Delete folder works
  - [ ] Open folder works

- [ ] **Tier Management**
  - [ ] Initialize standard tiers works
  - [ ] Add custom tier works
  - [ ] Reorder tiers works
  - [ ] Delete tier works

- [ ] **Item Management**
  - [ ] Add item works
  - [ ] Edit item works
  - [ ] Delete item works
  - [ ] Move item between tiers works

- [ ] **Drag & Drop**
  - [ ] Desktop drag works
  - [ ] Mobile long-press drag works
  - [ ] Visual feedback appears

- [ ] **Export/Import**
  - [ ] Export folder works
  - [ ] Export all data works
  - [ ] Import merges correctly
  - [ ] Conflicts handled properly

- [ ] **Persistence**
  - [ ] Data saves automatically
  - [ ] Refresh preserves data
  - [ ] Cross-tab sync works

- [ ] **Responsive Design**
  - [ ] Mobile layout works (320px+)
  - [ ] Tablet layout works (768px+)
  - [ ] Desktop layout works (1920px+)

- [ ] **Browser Compatibility**
  - [ ] Chrome
  - [ ] Firefox
  - [ ] Safari
  - [ ] Edge

---

## 💡 Feature Ideas

Looking for something to contribute? Here are some ideas:

### High Priority
- [ ] PWA manifest (make it installable)
- [ ] Service worker (offline support)
- [ ] Keyboard navigation (arrow keys)
- [ ] ARIA labels (screen reader support)

### Medium Priority
- [ ] Custom color themes
- [ ] Import from CSV
- [ ] Export to PDF/Image
- [ ] Undo/Redo functionality
- [ ] Search and filter items

### Low Priority
- [ ] Cloud sync (Firebase/Supabase)
- [ ] Templates (pre-made tier lists)
- [ ] Share tier lists via URL
- [ ] Collaborative editing
- [ ] Animation settings

---

## ❓ Questions?

- 💬 **Discussions**: Use GitHub Discussions for questions
- 🐛 **Bugs**: Open an issue
- 📧 **Email**: (if provided)

---

## 🎉 Recognition

Contributors will be:
- Listed in README.md
- Credited in release notes
- Given a shoutout on social media (if desired)

---

**Thank you for contributing to Tier Master OS! 🚀**
