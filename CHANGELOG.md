# Changelog

All notable changes to Tier Master OS will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2025-12-14

### Fixed
- **Critical**: Fixed localStorage persistence bug
  - `debouncedSave()` was recursively calling itself instead of `originalSave()`
  - Data now properly persists across page refreshes
  - Moved `originalSave` declaration before `debouncedSave()` function

### Changed
- Reorganized project structure for GitHub
  - Created `docs/` folder for documentation
  - Created `archive/` folder for development files
  - Improved README.md with badges and better formatting

### Added
- `.gitignore` file for Git repository
- `LICENSE` file (MIT)
- `CONTRIBUTING.md` with contribution guidelines
- `CHANGELOG.md` (this file)

## [1.0.0] - 2025-12-09

### Added - Phase 1: Foundation
- Single-file HTML application architecture
- Folder-based data organization
- LocalStorage persistence layer
- Image compression system (Canvas API)
- Storage quota progress bar
- Dark cyberpunk theme with glassmorphism

### Added - Phase 2: Features
- Dashboard view with folder grid
- Tier manager with dual tabs (Manga/Author lists)
- Item card system (120×160px)
- Context menu for items (move, edit, delete)
- Add/Edit item modals with forms
- FAB (Floating Action Button)
- Export folder data as JSON
- Import and merge folder data
- Duplicate detection during import
- Click-to-copy item names

### Added - Phase 3: Polish
- Desktop drag & drop (HTML5 API)
- Mobile touch drag (500ms long-press)
- Cross-tab synchronization
- Debounced auto-save (300ms)
- Responsive design (320px - 4K)
- Touch device detection
- Legacy data migration
- Performance optimizations
- Comprehensive documentation

### Added - December 9 Enhancement
- **Global Export/Import**: Export and import all folders at once
- **Dashboard Backup Buttons**: 
  - "💾 Export All Data" button
  - "📂 Import / Merge" button
- **Smart Merge Logic**: Handles folder ID/name conflicts
- **Improved Empty State**: Two options when folder has no tiers
  - "Initialize Standard Tiers (S-F)"
  - "Start from Scratch"
- **Fixed Form Submission**: Removed form tags causing page refresh
- **File Input Fix**: Properly clears file input for repeated selections

### Features
- ✅ Folder management (create, delete, open)
- ✅ Tier management (create, reorder, delete)
- ✅ Item management (add, edit, delete, move)
- ✅ Image support (URL, upload, compression)
- ✅ Drag & drop (desktop + mobile)
- ✅ Export/Import (folder + global)
- ✅ Cross-tab sync
- ✅ LocalStorage persistence
- ✅ Responsive design
- ✅ Touch-optimized UI
- ✅ Zero dependencies

### Technical Specs
- File size: 83.81 KB
- Lines of code: ~2,300
- Functions: 60+
- Browser support: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- Mobile support: iOS 13+, Android 5+

## [0.1.0] - Initial Development

### Added
- Initial project setup
- Basic HTML structure
- Core CSS styling
- JavaScript state management

---

## Version History Summary

| Version | Date | Key Changes |
|---------|------|-------------|
| **1.1.0** | 2025-12-14 | Fixed localStorage bug, GitHub preparation |
| **1.0.0** | 2025-12-09 | Complete application with all features |
| **0.1.0** | Development | Initial setup |

---

## Upgrade Guide

### From 1.0.0 to 1.1.0

No breaking changes. Simply replace `index.html` with the new version. Your data in localStorage will automatically work.

**What you get:**
- ✅ Reliable data persistence (localStorage fix)
- ✅ Better project organization
- ✅ Improved documentation

---

## Future Roadmap

### v1.2.0 (Planned)
- [ ] PWA support (installable app)
- [ ] Service worker (offline mode)
- [ ] Custom theme colors
- [ ] Keyboard shortcuts overlay

### v1.3.0 (Planned)
- [ ] Search and filter
- [ ] Bulk operations
- [ ] CSV import/export
- [ ] Print/PDF export

### v2.0.0 (Future)
- [ ] Cloud sync (Firebase/Supabase)
- [ ] User accounts
- [ ] Collaborative editing
- [ ] Public tier list sharing

---

## Bug Fixes by Version

### v1.1.0
- Fixed localStorage not persisting data (recursive call bug)

### v1.0.0
- Fixed form submission page refresh
- Fixed file input not clearing
- Fixed empty folder state UX

---

## Breaking Changes

None yet! All versions maintain backward compatibility with localStorage data.

---

For detailed implementation notes, see [IMPLEMENTATION_SUMMARY.md](docs/IMPLEMENTATION_SUMMARY.md)
