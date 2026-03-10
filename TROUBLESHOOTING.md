# Troubleshooting Guide - Memory Maker

## Quick Fixes for Common Issues

### Issue: "Next Section" Button Not Working

**Symptoms:**

- Button appears but doesn't do anything when clicked
- Console shows "sec1 loaded" but nothing when clicking button

**Root Cause:**
The button is disabled because only 1 section has media loaded.

**Diagnostic Steps:**

1. Open Console (F12)
2. Start Slideshow
3. Look for:
   ```
   === SLIDESHOW STARTING ===
   Total sections with media: 1  ← PROBLEM: Should be > 1
   ```

**Solutions:**

**A. If loading from folder:**

- Check console for "Missing media file: ..." warnings
- Verify folder structure:
  ```
  YourProjectFolder/
  ├── project.json
  ├── media/
  │   ├── media_0_photo1.jpg
  │   ├── media_1_video1.mp4
  │   └── ...
  └── audio/
      └── ...
  ```
- Make sure you're selecting the PROJECT FOLDER (not individual files)

**B. Check each section in editor:**

- Scroll through all sections
- Verify each has images/videos in the grid
- If a section grid is empty, that section won't appear in slideshow

**C. Re-save and reload:**

- Save project as folder
- Close and reopen MemoryMaker.html
- Load from folder again

---

### Issue: Videos Play to End (Ignoring Timer)

**Symptoms:**

- Set "Sec/Media" to 5 seconds
- Video plays for 30+ seconds instead

**Root Cause:**
The "Play to end" checkbox is checked on the video.

**Diagnostic Steps:**

1. Open Console (F12)
2. Start Slideshow
3. Look for:
   ```
   Video "clip.mp4" set to play to end  ← PROBLEM
   ```
   Should say:
   ```
   Video "clip.mp4" using transition speed: 5s
   ```

**Solutions:**

**A. Check the video thumbnail in editor:**

- Look at the bottom of the video thumbnail
- You should see:
  ```
  ☐ Mute
  ☐ Play to end  ← Make sure this is UNCHECKED
  ```

**B. If checkbox is already unchecked:**

- Try checking it, then unchecking it again
- Save and reload the project

**C. For background videos:**

- Same issue - check "Play to end" checkbox
- Background videos also respect this setting

---

### Issue: Master Play/Pause Doesn't Pause Everything

**Symptoms:**

- Click Pause but backgrounds keep changing
- Or music keeps playing

**Root Cause:**
Fixed in this version, but if it still happens:

**Solution:**

- Close slideshow (Escape key)
- Reload the page (Ctrl+R or Cmd+R)
- Start slideshow again

---

### Issue: Media Missing After Loading from Folder

**Symptoms:**

- Sections show in editor but grids are empty
- Console shows "Missing media file: media_0_photo.jpg"

**Root Cause:**
Files aren't being found in the selected folder.

**Solutions:**

**A. Verify you're selecting the RIGHT folder:**

- When clicking "Load from Folder"
- Select the PROJECT folder (e.g., "MemoryMaker_2026-03-10...")
- NOT the parent folder
- NOT the media/ or audio/ subfolders

**B. Check folder structure:**

```bash
# Open Terminal and run:
cd "path/to/your/project/folder"
ls -R
```

Should show:

```
project.json

./media:
media_0_something.jpg
media_1_something.mp4

./audio:
audio_0_something.mp3
```

**C. File permissions:**

- Make sure files aren't read-protected
- Try moving project folder to Desktop and loading from there

---

### Issue: Music Timer Not Working

**Symptoms:**

- Set Music Timer to 60 seconds
- Song plays for only 5 seconds (or wrong duration)

**Root Cause:**
Music timer is working, but the SECTION timer is also active.

**Understanding the Timers:**

| Timer           | Controls                                  | Default    |
| --------------- | ----------------------------------------- | ---------- |
| **Sec/Media**   | How long each image/video shows           | 3 seconds  |
| **Music Timer** | How long each song plays before crossfade | 60 seconds |

**How They Interact:**

- Images advance every "Sec/Media" seconds
- Music plays for "Music Timer" seconds, then fades to next song
- They work independently!

**Solution:**
If you want music to play through multiple images:

- Set **Music Timer** = 60 seconds (or longer)
- Set **Sec/Media** = 5 seconds (or whatever you want)
- Music will play through 12 images (60 ÷ 5 = 12)

---

### Issue: Can't Save Large Projects

**Symptoms:**

- "Save Project (JSON)" shows error about file size
- Browser shows "Out of memory" error

**Solution:**

**Use "📁 Save as Folder" instead:**

1. Click "📁 Save as Folder" button
2. Choose location on your computer
3. Project saves as a folder with separate files
4. No size limits!

**If "Save as Folder" is grayed out:**

- You're using Firefox or Safari
- Use Chrome or Edge browser instead
- Or compress videos before uploading (use HandBrake)

---

### Issue: Folder Load Takes Forever

**Symptoms:**

- "Load from Folder" loads for minutes
- Page becomes unresponsive

**Root Cause:**
Very large video files being converted to base64.

**Solutions:**

**A. Compress videos BEFORE uploading:**

- Use HandBrake (free): https://handbrake.fr
- Preset: "Fast 720p30"
- Reduces size by 70-90%

**B. Be patient:**

- First load takes longest (converting files)
- Watch console for progress:
  ```
  Loaded media: media_0_video.mp4 -> video.mp4
  Loaded media: media_1_photo.jpg -> photo.jpg
  ```

**C. Use smaller test project:**

- Create new project with just 2-3 photos per section
- Test that everything works
- Then add full videos

---

## Console Commands for Advanced Users

Open Console (F12) and try these commands:

### Check current slideshow state:

```javascript
console.log({
  sections: slideshowSections.length,
  currentSection: currentSectionIndex,
  currentMedia: currentImageIndex,
  playing: slideshowPlaying,
});
```

### Check loaded sections:

```javascript
sections.forEach((s, i) => {
  console.log(`Section ${i}: "${s.label}"`, {
    media: s.media.length,
    backgrounds: s.backgroundMedia.length,
    audio: s.audio.length,
  });
});
```

### Force next section:

```javascript
showNextSection();
```

### Check button states:

```javascript
console.log({
  nextSectionBtn: slideshowNextSectionBtn.disabled,
  prevSectionBtn: slideshowPrevSectionBtn.disabled,
  totalSections: slideshowSections.length,
});
```

---

## Still Having Issues?

### Collect Diagnostic Info:

1. **Open Console** (F12)
2. **Clear Console** (trash can icon)
3. **Perform the action that fails**
4. **Copy all console messages**
5. **Send to support with:**
   - Browser name and version
   - Operating system
   - What you were trying to do
   - What happened instead

### Browser Info:

- Chrome/Edge: Help → About
- Firefox: Help → About Firefox
- Safari: Safari → About Safari

---

## Quick Reference

### ✅ What SHOULD Work:

- Multiple sections with media in slideshow
- Next/Previous section navigation
- Videos respecting timer settings (when "Play to end" unchecked)
- Master play/pause controlling all media
- Folder save/load in Chrome/Edge

### ⚠️ Known Limitations:

- Folder save/load requires Chrome/Edge (not Firefox/Safari)
- Very large videos (>100MB) take time to load
- Some video codecs not supported (use MP4 H.264)

### 📝 Best Practices:

- Compress videos before uploading
- Keep projects under 200 MB for JSON format
- Use folder format for larger projects
- Test with small project first
- Save often!

---

**Remember:** The console (F12) is your friend! Most issues can be diagnosed by checking what messages appear there.
