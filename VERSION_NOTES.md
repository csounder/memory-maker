# Memory Maker - Version 3.0

## Release Notes - March 10, 2026

---

## 📦 What's in This Folder

```
Dr.C - Memory Maker/
├── MemoryMaker.html          - Main application (open in browser)
├── README.md                 - User guide and features
├── TROUBLESHOOTING.md        - Fix common issues
└── VERSION_NOTES.md          - This file
```

---

## 🎯 About This Version

This is the **latest stable build** with all recent fixes and features including:

### Major Features (Version 3.0)

- ✅ **Folder-based save/load** - No file size limits
- ✅ **Music timer** - Automatic song transitions
- ✅ **Video controls** - Mute and play-to-end for all videos
- ✅ **Master play/pause** - Controls everything simultaneously
- ✅ **Enhanced debugging** - Console logging for troubleshooting

### Recent Fixes (Latest Build)

- ✅ Fixed master play/pause to control background videos
- ✅ Fixed background video mute settings
- ✅ Added extensive console logging for diagnostics
- ✅ Improved section navigation debugging
- ✅ Enhanced video timer logging

---

## 🐛 Known Issues & Workarounds

### Issue 1: Next Section Button Disabled After Folder Load

**Status:** Under investigation

**Symptoms:**

- Only 1 section appears in slideshow after loading from folder
- Next Section button is disabled
- Console shows only 1 section with media

**Current Workaround:**

1. Check console when loading - look for "Missing media file: ..." warnings
2. Verify all sections have media in the editor grids
3. Ensure you're selecting the correct folder when loading

**Debug Info to Collect:**

- Open console (F12) before loading
- Load project from folder
- Copy ALL console messages
- Check which sections loaded media

### Issue 2: Videos Play to End Despite Timer Settings

**Status:** Working as designed, but confusing

**Root Cause:**
Two different settings control video playback:

1. **Play to end** checkbox (per video) - overrides timer
2. **Sec/Media** setting (per section) - normal timer

**Solution:**

- Uncheck "Play to end" on videos that should use timer
- Set "Sec/Media" to desired duration (1-60 seconds)
- Console will show: "Video using transition speed: Xs"

---

## 🔍 How to Debug

### Essential Console Messages

When things work correctly, you should see:

**Loading from folder:**

```
Loaded media: media_0_photo.jpg -> photo.jpg
Loaded section 1: "Section 1" with 3 media, 1 backgrounds, 2 audio
Loaded section 2: "Section 2" with 2 media, 0 backgrounds, 1 audio
Total sections loaded: 2
```

**Starting slideshow:**

```
=== SLIDESHOW STARTING ===
Total sections with media: 2
Section 0: "Section 1" { images: 2, videos: 1, ... }
Section 1: "Section 2" { images: 1, videos: 1, ... }
=========================
```

**Clicking Next Section:**

```
showNextSection called - current index: 0
Moving to section index: 1
Section data: {...}
Section media count: 2
showSlideshowImage called - section index: 1
Current section: "Section 2" media count: 2
Section nav buttons - Total sections: 2, Disabled: false
```

**Video playback:**

```
Video "clip.mp4" using transition speed: 5s - will be interrupted
Creating video: clip.mp4
Video loaded successfully: clip.mp4
```

### When Things Go Wrong

**Only 1 section in slideshow:**

```
Total sections with media: 1  ← PROBLEM
```

**Missing files:**

```
Missing media file: media_0_photo.jpg  ← PROBLEM
```

**Video not using timer:**

```
Video "clip.mp4" set to play to end  ← PROBLEM (unless intended)
```

**Button disabled:**

```
Section nav buttons - Total sections: 1, Disabled: true  ← PROBLEM
```

---

## 📊 Comparison with Previous Versions

| Feature           | v1.0   | v2.0       | v3.0 (Current)     |
| ----------------- | ------ | ---------- | ------------------ |
| Single JSON save  | ✅     | ✅         | ✅                 |
| Folder save       | ❌     | ❌         | ✅                 |
| Background videos | ❌     | ✅         | ✅                 |
| Music timer       | ❌     | ✅         | ✅                 |
| Video play-to-end | ❌     | ✅         | ✅                 |
| Master play/pause | ✅     | ⚠️ Partial | ✅                 |
| Console debugging | ❌     | ⚠️ Basic   | ✅ Extensive       |
| File size limit   | 500 MB | 500 MB     | Unlimited (folder) |

---

## 🔄 Migration from v2.0

### Your Old Projects Still Work!

Old JSON files (v2.0) will load correctly in v3.0. The app automatically detects the version and converts:

- `images[]` → `media[]` (type: "image")
- `videos[]` → `media[]` (type: "video")
- `backgroundImages[]` → `backgroundMedia[]`

### New Features You Can Use

After loading an old project:

1. **Add background videos** - Click "Back Video" button
2. **Set music timer** - Number input next to "Music" button
3. **Save as folder** - Click "📁 Save as Folder" to avoid size limits
4. **Configure video playback** - Use "Play to end" checkboxes

---

## 💡 Tips & Best Practices

### For Best Results:

1. **Start Small**
   - Test with 2-3 sections first
   - Add 2-3 images per section
   - Verify everything works
   - Then add full project

2. **Use Folder Save for Large Projects**
   - Videos over 50 MB each
   - More than 50 total media files
   - Projects you'll edit frequently

3. **Compress Videos First**
   - Use HandBrake (free)
   - Preset: "Fast 720p30"
   - 1080p → 720p usually unnoticeable
   - Size reduction: 70-90%

4. **Check Console Regularly**
   - Open console (F12) before starting
   - Watch for warnings/errors
   - Most issues are immediately visible

5. **Save Often**
   - Use "Save Project (JSON)" for quick backups
   - Use "Save as Folder" for final versions
   - Keep multiple versions if experimenting

---

## 🎓 Understanding the Architecture

### How Sections Work

```
sections[] (Editor)
    ↓ (Filter: has media?)
slideshowSections[] (Slideshow)
```

**Important:**

- Only sections with media appear in slideshow
- This is why button disables with only 1 section
- Check editor grids to ensure all sections have media

### How Timers Work

```
Image/Video → Sec/Media timer → Next image/video
                                      ↓
                              (continues until section end)
                                      ↓
                              Next Section button
```

```
Music → Music Timer → Crossfade → Next song
     (independent of image/video changes)
```

### How Play/Pause Works

```
Master Play/Pause
    ├── Foreground video
    ├── Background video
    ├── Music (Csound)
    ├── Foreground timer
    └── Background timer
```

---

## 🛠️ For Developers

### Console Commands

```javascript
// Check state
console.table(
  sections.map((s) => ({
    id: s.id,
    label: s.label,
    media: s.media.length,
    bg: s.backgroundMedia.length,
  })),
);

// Force section change
showNextSection();

// Check slideshow state
console.log({
  active: slideshowActive,
  section: currentSectionIndex,
  media: currentImageIndex,
  playing: slideshowPlaying,
});
```

### Key Variables

- `sections[]` - All sections (editor)
- `slideshowSections[]` - Sections with media (slideshow)
- `currentSectionIndex` - Current slideshow section
- `currentImageIndex` - Current media in section
- `slideshowActive` - Slideshow running
- `slideshowPlaying` - Auto-advance enabled

---

## 📞 Getting Help

### Before Reporting Issues:

1. ✅ Check `TROUBLESHOOTING.md` first
2. ✅ Try in Chrome/Edge (not Firefox/Safari for folder features)
3. ✅ Collect console messages (F12)
4. ✅ Note exact steps to reproduce

### Information to Include:

- Browser name and version
- Operating system
- What you were trying to do
- What happened instead
- Console messages (copy all)
- Screenshot if helpful

---

## 🚀 Future Enhancements (Planned)

- [ ] Firefox/Safari folder support (pending browser API)
- [ ] Audio waveform display
- [ ] Crossfade duration control
- [ ] Section reordering with drag-and-drop
- [ ] Templates/themes
- [ ] Export to video file

---

## 📝 Changelog

### v3.0 (March 10, 2026) - Current

- Added folder-based save/load
- Fixed master play/pause for backgrounds
- Added extensive console debugging
- Fixed background video mute settings
- Improved error messages

### v2.0 (March 9, 2026)

- Added background video support
- Added music timer
- Added video play-to-end checkbox
- Unified media arrays
- Added opacity control

### v1.0 (Initial Release)

- Basic slideshow functionality
- Image and video support
- Music playback
- Section-based organization

---

**Enjoy creating beautiful multimedia presentations with Memory Maker!** 🎬✨
