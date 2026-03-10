# Memory Maker - Technical Manual
**Version 3.0** • Architecture & Implementation Guide • March 2026

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Data Structures](#data-structures)
3. [Code Organization](#code-organization)
4. [Core Systems](#core-systems)
5. [File Format Specifications](#file-format-specifications)
6. [Browser APIs Used](#browser-apis-used)
7. [Performance Considerations](#performance-considerations)
8. [Extension Guide](#extension-guide)

---

## Architecture Overview

### Design Philosophy

Memory Maker is built as a **single-file web application** that runs entirely in the browser with no server dependencies. The architecture follows these principles:

1. **Zero Dependencies**: No external libraries (except Csound via CDN for audio)
2. **Offline-First**: Fully functional without internet connection
3. **Privacy-First**: All data stays on user's device
4. **Progressive Enhancement**: Core features work everywhere, advanced features in modern browsers

### Tech Stack

```
┌─────────────────────────────────────┐
│     HTML5 Single-File Application    │
├─────────────────────────────────────┤
│  • Vanilla JavaScript (ES6+)        │
│  • CSS3 (Grid, Flexbox, Transitions)│
│  • Csound WebAssembly (audio only)  │
│  • File System Access API (optional)│
│  • FileReader API (required)        │
│  • Drag and Drop API (required)     │
└─────────────────────────────────────┘
```

### Application Structure

```
MemoryMaker.html (5,797 lines)
├── HEAD Section
│   ├── CSS Styles (lines 6-1254)
│   └── Meta tags
│
├── BODY Section  
│   ├── UI Elements (lines 1255-1710)
│   │   ├── Header & Controls
│   │   ├── Sections Container
│   │   └── Slideshow Modal
│   │
│   └── SCRIPT Section (lines 1710-5797)
│       ├── Csound Setup (lines 1710-1820)
│       ├── Application State (lines 1821-1970)
│       ├── Section Management (lines 1972-2365)
│       ├── Media Handling (lines 2366-3800)
│       ├── Slideshow Engine (lines 3801-4750)
│       ├── Save/Load Logic (lines 4751-5330)
│       └── Folder Operations (lines 5331-5797)
```

---

## Data Structures

### Section Object

The core data structure representing a slideshow section:

```javascript
section = {
  id: number,                    // Unique identifier
  label: string,                 // Display name
  bgColor: string,               // Hex color code
  description: string,           // Optional text
  
  // Timing
  transitionSpeed: number,       // 1-60 seconds
  bgTransitionSpeed: number,     // 1-60 seconds
  musicTimer: number,            // 1-600 seconds
  
  // Visual
  foregroundOpacity: number,     // 0.0-1.0
  
  // Media Arrays
  media: [                       // Foreground media
    {
      type: "image" | "video",
      src: string,               // Data URL (base64)
      name: string,              // Original filename
      size?: number,             // File size (videos only)
      muted?: boolean,           // Video audio state
      playToEnd?: boolean        // Video timing control
    }
  ],
  
  backgroundMedia: [             // Background media
    {
      type: "image" | "video",
      src: string,
      name: string,
      size?: number,
      muted?: boolean,           // Default: true
      playToEnd?: boolean
    }
  ],
  
  audio: [                       // Music tracks
    {
      name: string,
      file: File,                // Original File object
      dataUrl: string,           // Base64 data URL
      muted: boolean,
      playToEnd: boolean
    }
  ]
}
```

### Global State Variables

```javascript
// Section Management
sections = []                     // Array of section objects
sectionIdCounter = 0              // Auto-increment ID

// Slideshow State
slideshowActive = false           // Slideshow running
slideshowSections = []            // Sections with media
currentSectionIndex = 0           // Current section
currentImageIndex = 0             // Current media in section
slideshowInterval = null          // Auto-advance timer
slideshowPlaying = true           // Auto-advance enabled

// Background State
backgroundInterval = null         // Background timer
currentBackgroundIndex = 0        // Current background

// Audio State
currentSectionAudio = []          // Current section's audio
currentAudioIndex = 0             // Current song
musicPlaying = false              // Music active
currentAudioFilename = null       // Csound track name
musicTimerTimeout = null          // Song transition timer

// UI State
controlsVisible = true            // Controls shown
captionVisible = true             // Caption shown
lastSectionId = null              // Track section changes

// Preview State
previewPlayingButton = null       // Which preview playing
previewAudioData = null           // Preview audio data
```

---

## Code Organization

### Functional Areas

#### 1. Section Management (Lines 1972-2365)

**Key Functions:**
- `addSection()` - Creates new section with defaults
- `renderSection(sectionData)` - Generates DOM for section card
- `updateTransitionSpeed()` - Updates timing settings
- `updateOpacity()` - Updates foreground transparency
- `updateMusicTimer()` - Updates music crossfade timing
- `removeSection()` - Deletes section and its DOM

**How It Works:**
1. User clicks "Add Section"
2. `addSection()` creates object with defaults
3. Pushes to `sections[]` array
4. Calls `renderSection()` to build DOM
5. DOM element gets `data-section-id` attribute for lookups

#### 2. Media Upload & Display (Lines 2366-3800)

**Foreground Media:**
- `handleImageUpload()` - Processes image file selection
- `handleVideoUpload()` - Processes video file selection
- `displayImageInGrid()` - Creates image thumbnail
- `displayVideoInGrid()` - Creates video thumbnail with controls
- `handleDrop()` - Drag-and-drop reordering
- `removeMediaItem()` - Deletes media from unified array

**Background Media:**
- `handleBackgroundMediaUpload()` - Processes bg upload
- `displayBackgroundImageInGrid()` - Creates bg image thumbnail
- `displayBackgroundVideoInGrid()` - Creates bg video thumbnail
- `handleBgDrop()` - Background drag-and-drop
- `removeBackgroundMediaItem()` - Deletes bg media

**Toggle Functions:**
- `toggleVideoMute()` - Updates video mute state
- `toggleVideoPlayToEnd()` - Updates video timing mode
- `toggleBackgroundVideoMute()` - Updates bg video mute
- `toggleBackgroundVideoPlayToEnd()` - Updates bg video timing

**Implementation Details:**

```javascript
// Unified media array approach (v2.0+)
section.media = [
  { type: "image", src: "data:image/jpeg;base64,...", name: "photo.jpg" },
  { type: "video", src: "data:video/mp4;base64,...", name: "clip.mp4", 
    muted: false, playToEnd: false, size: 5242880 }
]

// FileReader conversion
const reader = new FileReader();
reader.onload = (e) => {
  const dataUrl = e.target.result; // "data:image/jpeg;base64,/9j/4AAQ..."
  section.media.push({ type: "image", src: dataUrl, name: file.name });
};
reader.readAsDataURL(file);
```

#### 3. Audio System (Lines 2950-3200)

**Audio Management:**
- `handleAudioUpload()` - Processes audio file selection
- `loadAudioFile()` - Reads and stores audio as base64
- `displayAudioFile()` - Creates audio list item with controls
- `toggleAudioMute()` - Updates audio mute state
- `toggleAudioPlayToEnd()` - Updates audio timing mode
- `removeAudio()` - Deletes audio file

**Csound Integration (Lines 1710-1820):**

```javascript
// Csound Orchestra (CSD format)
const audioOrchestra = `
  sr=44100
  ksmps=128
  0dbfs=1
  nchnls=2

  instr 1
    Sfile strget p4           ; Get filename from p4
    kvol chnget "musicvol"     ; Get volume control
    a1, a2 diskin Sfile, 1     ; Read stereo audio file
    a1 = a1 * kvol             ; Apply volume
    a2 = a2 * kvol
    out a1, a2                 ; Output stereo
  endin
`;

// Audio playback
await csound.inputMessage(`i 1 0 -1 "${filename}"`);
// i = instrument, 1 = instr number, 0 = start time, -1 = infinite duration
```

**Music Timer Logic:**

```javascript
async function playSongByIndex(index) {
  // Clear existing timer
  if (musicTimerTimeout) {
    clearTimeout(musicTimerTimeout);
    musicTimerTimeout = null;
  }

  // Skip muted songs
  if (audioData.muted) {
    const nextIndex = (index + 1) % currentSectionAudio.length;
    await playSongByIndex(nextIndex);
    return;
  }

  // Play audio
  await loadUserAudioFile(csound, audioData.file, audioData.name);
  await playAudioFile(filename);

  // Set up auto-transition
  if (audioData.playToEnd) {
    // Use long timeout (10 min) for play-to-end
    musicTimerTimeout = setTimeout(() => {
      playSongByIndex((index + 1) % currentSectionAudio.length);
    }, 600000);
  } else {
    // Use section's music timer
    const timerSeconds = currentSection.musicTimer || 60;
    musicTimerTimeout = setTimeout(() => {
      playSongByIndex((index + 1) % currentSectionAudio.length);
    }, timerSeconds * 1000);
  }
}
```

#### 4. Slideshow Engine (Lines 3977-4750)

**Initialization:**
```javascript
function startSlideshow() {
  // Filter sections with media
  slideshowSections = sections.filter(s => 
    s.media && s.media.length > 0
  );

  // Reset state
  slideshowActive = true;
  currentSectionIndex = 0;
  currentImageIndex = 0;
  slideshowPlaying = true;
  lastSectionId = null;

  // Show modal
  slideshowModal.style.display = "flex";

  // Display first media
  showSlideshowImage();
}
```

**Media Display:**
```javascript
async function showSlideshowImage() {
  const currentSection = slideshowSections[currentSectionIndex];
  const currentMedia = currentSection.media[currentImageIndex];

  if (currentMedia.type === "image") {
    // Display image
    slideshowImage.src = currentMedia.src;
    slideshowImage.style.opacity = currentSection.foregroundOpacity;
    
    // Resume auto-advance
    startSlideshowAutoAdvance();
    
  } else if (currentMedia.type === "video") {
    // Create video element
    const video = document.createElement("video");
    video.src = currentMedia.src;
    video.muted = currentMedia.muted;
    video.autoplay = true;
    
    // Handle playback timing
    if (currentMedia.playToEnd) {
      video.addEventListener("ended", () => {
        showNextImage();
      });
    } else {
      startSlideshowAutoAdvance(); // Will interrupt video
    }
    
    imageContainer.appendChild(video);
  }

  // Handle section changes
  if (lastSectionId !== currentSection.id) {
    lastSectionId = currentSection.id;
    currentSectionAudio = currentSection.audio;
    updateBackgroundPhotos();
    await playSongByIndex(0); // Start section's music
  }
}
```

**Auto-Advance:**
```javascript
function startSlideshowAutoAdvance() {
  if (slideshowInterval) {
    clearInterval(slideshowInterval);
  }

  const currentSection = slideshowSections[currentSectionIndex];
  const transitionSpeed = currentSection.transitionSpeed || 3;

  slideshowInterval = setInterval(() => {
    if (slideshowPlaying) {
      showNextImage();
    }
  }, transitionSpeed * 1000);
}
```

**Background Management:**
```javascript
function updateBackgroundPhotos() {
  const currentSection = slideshowSections[currentSectionIndex];
  const bgMedia = currentSection.backgroundMedia || [];

  // Create all background elements
  bgMedia.forEach((mediaData, index) => {
    const bgElement = document.createElement("div");
    bgElement.className = "bg-photo";
    if (index === 0) bgElement.classList.add("active");

    if (mediaData.type === "video") {
      const video = document.createElement("video");
      video.src = mediaData.src;
      video.muted = mediaData.muted !== undefined ? mediaData.muted : true;
      video.loop = true;
      video.autoplay = index === 0;
      bgElement.appendChild(video);
    } else {
      const img = document.createElement("img");
      img.src = mediaData.src;
      bgElement.appendChild(img);
    }

    slideshowBackground.appendChild(bgElement);
  });

  // Cycle backgrounds
  if (bgMedia.length > 1) {
    const bgSpeed = currentSection.bgTransitionSpeed || 3;
    backgroundInterval = setInterval(() => {
      currentBackgroundIndex = (currentBackgroundIndex + 1) % bgMedia.length;
      // Switch active class, pause old video, play new video
    }, bgSpeed * 1000);
  }
}
```

**Master Play/Pause:**
```javascript
async function toggleSlideshowPlayPause() {
  slideshowPlaying = !slideshowPlaying;

  if (slideshowPlaying) {
    // Resume foreground video
    const activeVideo = slideshowImage.parentElement.querySelector("video");
    if (activeVideo) activeVideo.play();

    // Resume background video
    const activeBgVideo = slideshowBackground.querySelector(".bg-photo.active video");
    if (activeBgVideo) activeBgVideo.play();

    // Resume music
    if (musicPlaying) await resumeAudio();

    // Resume timers
    startSlideshowAutoAdvance();
    // Recreate background interval...
    
  } else {
    // Pause everything
    const activeVideo = slideshowImage.parentElement.querySelector("video");
    if (activeVideo) activeVideo.pause();

    const activeBgVideo = slideshowBackground.querySelector(".bg-photo.active video");
    if (activeBgVideo) activeBgVideo.pause();

    await pauseAudio();

    // Stop timers
    if (slideshowInterval) clearInterval(slideshowInterval);
    if (backgroundInterval) clearInterval(backgroundInterval);
  }
}
```

#### 5. Save/Load System (Lines 4962-5330)

**JSON Save (Version 2.0):**
```javascript
async function saveProject() {
  const saveData = {
    version: "2.0",
    timestamp: new Date().toISOString(),
    sections: sections.map(section => ({
      id: section.id,
      label: section.label,
      bgColor: section.bgColor,
      description: section.description,
      transitionSpeed: section.transitionSpeed,
      bgTransitionSpeed: section.bgTransitionSpeed,
      foregroundOpacity: section.foregroundOpacity,
      musicTimer: section.musicTimer,
      
      // Media arrays (includes base64 data)
      media: section.media.map(item => ({
        type: item.type,
        src: item.src,  // Full base64 data URL
        name: item.name,
        size: item.size,
        muted: item.muted,
        playToEnd: item.playToEnd
      })),
      
      backgroundMedia: section.backgroundMedia.map(item => ({...})),
      
      audio: section.audio.map(audio => ({
        name: audio.name,
        dataUrl: audio.dataUrl,  // Full base64 data URL
        muted: audio.muted,
        playToEnd: audio.playToEnd
      }))
    })),
    sectionIdCounter: sectionIdCounter
  };

  const jsonString = JSON.stringify(saveData, null, 2);
  
  // Try File System Access API, fallback to download
  if (window.showSaveFilePicker) {
    const handle = await window.showSaveFilePicker({
      suggestedName: `project_${timestamp}.json`,
      types: [{
        description: 'JSON Files',
        accept: {'application/json': ['.json']}
      }]
    });
    const writable = await handle.createWritable();
    await writable.write(jsonString);
    await writable.close();
  } else {
    // Fallback: trigger download
    const blob = new Blob([jsonString], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `project_${timestamp}.json`;
    a.click();
  }
}
```

**JSON Load:**
```javascript
async function loadProject(event) {
  const file = event.target.files[0];
  const reader = new FileReader();

  reader.onload = async (e) => {
    const saveData = JSON.parse(e.target.result);

    // Clear existing
    sections = [];
    sectionsContainer.innerHTML = "";
    sectionIdCounter = saveData.sectionIdCounter || 0;

    // Restore sections
    for (const savedSection of saveData.sections) {
      // Handle backward compatibility
      let media = savedSection.media || [];
      if (savedSection.images) {
        // v1.0 format: convert to unified
        media = savedSection.images.map(img => ({
          type: "image", ...img
        }));
      }

      const section = {
        ...savedSection,
        media: media,
        audio: []
      };

      // Convert audio dataUrls back to File objects
      for (const audioInfo of savedSection.audio) {
        const response = await fetch(audioInfo.dataUrl);
        const blob = await response.blob();
        const file = new File([blob], audioInfo.name, {type: blob.type});
        
        section.audio.push({
          name: audioInfo.name,
          file: file,
          dataUrl: audioInfo.dataUrl,
          muted: audioInfo.muted,
          playToEnd: audioInfo.playToEnd
        });
      }

      sections.push(section);
      renderSection(section);
    }
  };

  reader.readAsText(file);
}
```

#### 6. Folder Operations (Lines 5331-5797)

**Folder Save (Version 3.0):**
```javascript
async function saveProjectAsFolder() {
  // Request directory
  const dirHandle = await window.showDirectoryPicker({mode: "readwrite"});

  const timestamp = new Date().toISOString().replace(/[:.]/g, "-");
  const projectName = `MemoryMaker_${timestamp}`;

  // Create project folder
  const projectFolder = await dirHandle.getDirectoryHandle(projectName, {create: true});
  const mediaFolder = await projectFolder.getDirectoryHandle("media", {create: true});
  const audioFolder = await projectFolder.getDirectoryHandle("audio", {create: true});

  let mediaFileCounter = 0;
  let audioFileCounter = 0;
  const sectionsData = [];

  // Process each section
  for (const section of sections) {
    const sectionData = {
      id: section.id,
      label: section.label,
      // ... other settings
      media: [],
      backgroundMedia: [],
      audio: []
    };

    // Save foreground media files
    for (const item of section.media) {
      const fileName = `media_${mediaFileCounter++}_${item.name}`;
      const fileHandle = await mediaFolder.getFileHandle(fileName, {create: true});
      const writable = await fileHandle.createWritable();

      // Convert base64 to blob
      const response = await fetch(item.src);
      const blob = await response.blob();
      await writable.write(blob);
      await writable.close();

      sectionData.media.push({
        type: item.type,
        fileName: fileName,  // Reference to file, not embedded data
        name: item.name,
        size: item.size,
        muted: item.muted,
        playToEnd: item.playToEnd
      });
    }

    // Save background media...
    // Save audio files...

    sectionsData.push(sectionData);
  }

  // Create project.json (settings only)
  const settingsData = {
    version: "3.0",
    timestamp: new Date().toISOString(),
    sections: sectionsData,
    sectionIdCounter: sectionIdCounter
  };

  const settingsJson = JSON.stringify(settingsData, null, 2);
  const settingsHandle = await projectFolder.getFileHandle("project.json", {create: true});
  const settingsWritable = await settingsHandle.createWritable();
  await settingsWritable.write(settingsJson);
  await settingsWritable.close();
}
```

**Folder Load:**
```javascript
async function loadProjectFromFolder(event) {
  const files = event.target.files;

  // Parse file structure
  let projectFile = null;
  const mediaFiles = {};
  const audioFiles = {};

  for (const file of files) {
    const path = file.webkitRelativePath || file.name;
    
    if (path.endsWith("project.json")) {
      projectFile = file;
    } else if (path.includes("/media/")) {
      const fileName = path.split("/media/")[1];
      mediaFiles[fileName] = file;
    } else if (path.includes("/audio/")) {
      const fileName = path.split("/audio/")[1];
      audioFiles[fileName] = file;
    }
  }

  // Read project.json
  const jsonText = await projectFile.text();
  const saveData = JSON.parse(jsonText);

  // Restore sections
  for (const savedSection of saveData.sections) {
    const section = {
      id: savedSection.id,
      label: savedSection.label,
      // ... other settings
      media: [],
      backgroundMedia: [],
      audio: []
    };

    // Load foreground media by filename
    for (const mediaInfo of savedSection.media) {
      const file = mediaFiles[mediaInfo.fileName];
      if (file) {
        const dataUrl = await readFileAsDataURL(file);
        section.media.push({
          type: mediaInfo.type,
          src: dataUrl,  // Convert back to base64 for runtime
          name: mediaInfo.name,
          size: mediaInfo.size,
          muted: mediaInfo.muted,
          playToEnd: mediaInfo.playToEnd
        });
      }
    }

    // Load background media...
    // Load audio files...

    sections.push(section);
    renderSection(section);
  }
}
```

---

## File Format Specifications

### JSON Format (Version 2.0)

```json
{
  "version": "2.0",
  "timestamp": "2026-03-10T14:30:00.000Z",
  "sectionIdCounter": 2,
  "sections": [
    {
      "id": 0,
      "label": "Section 1",
      "bgColor": "#f4e4d7",
      "description": "My vacation photos",
      "transitionSpeed": 5,
      "bgTransitionSpeed": 3,
      "foregroundOpacity": 1.0,
      "musicTimer": 60,
      "media": [
        {
          "type": "image",
          "src": "data:image/jpeg;base64,/9j/4AAQSkZJRg...",
          "name": "photo.jpg"
        },
        {
          "type": "video",
          "src": "data:video/mp4;base64,AAAAIGZ0eXBpc29t...",
          "name": "clip.mp4",
          "size": 5242880,
          "muted": false,
          "playToEnd": false
        }
      ],
      "backgroundMedia": [],
      "audio": [
        {
          "name": "song.mp3",
          "dataUrl": "data:audio/mpeg;base64,SUQzAwAAAAA...",
          "muted": false,
          "playToEnd": false
        }
      ]
    }
  ]
}
```

**Size Calculation:**
- Base64 encoding increases size by ~33%
- Image: 3 MB → ~4 MB in JSON
- Video: 50 MB → ~66 MB in JSON
- Audio: 5 MB → ~6.5 MB in JSON
- Pretty-printing adds ~2-5% overhead

### Folder Format (Version 3.0)

**Directory Structure:**
```
MemoryMaker_2026-03-10T14-30-00/
├── project.json
├── media/
│   ├── media_0_photo1.jpg
│   ├── media_1_video1.mp4
│   ├── media_2_photo2.jpg
│   └── media_3_photo3.png
└── audio/
    ├── audio_0_song1.mp3
    └── audio_1_song2.mp3
```

**project.json (Version 3.0):**
```json
{
  "version": "3.0",
  "timestamp": "2026-03-10T14:30:00.000Z",
  "sectionIdCounter": 1,
  "sections": [
    {
      "id": 0,
      "label": "Section 1",
      "bgColor": "#f4e4d7",
      "description": "My vacation",
      "transitionSpeed": 5,
      "bgTransitionSpeed": 3,
      "foregroundOpacity": 1.0,
      "musicTimer": 60,
      "media": [
        {
          "type": "image",
          "fileName": "media_0_photo1.jpg",
          "name": "photo1.jpg"
        },
        {
          "type": "video",
          "fileName": "media_1_video1.mp4",
          "name": "video1.mp4",
          "size": 5242880,
          "muted": false,
          "playToEnd": false
        }
      ],
      "backgroundMedia": [],
      "audio": [
        {
          "fileName": "audio_0_song1.mp3",
          "name": "song1.mp3",
          "muted": false,
          "playToEnd": false
        }
      ]
    }
  ]
}
```

**Benefits:**
- project.json typically < 10 KB (no embedded data)
- Media files in native format (no encoding overhead)
- Easy to replace individual files
- No size limits
- Version control friendly

---

## Browser APIs Used

### Required APIs

1. **FileReader API**
   - Reading uploaded files
   - Converting to Data URLs (base64)
   - All browsers

2. **Drag and Drop API**
   - Reordering media items
   - `dragstart`, `dragover`, `drop`, `dragend` events
   - All browsers

3. **Canvas API** (indirect)
   - Browser's image rendering
   - All browsers

### Optional APIs

1. **File System Access API**
   - Folder save/load
   - Chrome 86+, Edge 86+
   - Fallback: Download/Upload

2. **Web Audio API** (via Csound)
   - Music playback
   - All modern browsers

### Polyfills & Fallbacks

```javascript
// File System Access API check
if (window.showDirectoryPicker) {
  // Use modern API
} else {
  // Fallback to file input
}

// Optional chaining replacement (for older browsers)
// Was: currentSection?.musicTimer
// Now: currentSection && currentSection.musicTimer
```

---

## Performance Considerations

### Memory Management

**Issue:** Large base64 strings consume significant memory

**Solutions:**
1. Use folder format for large projects
2. Lazy load media (don't render all at once)
3. Clear unused data URLs after slideshow

### File Size Optimization

**Base64 Overhead:**
```
Original File: 100 MB
Base64 Encoded: 133 MB (+33%)
Pretty JSON: 136 MB (+2-3% more)
```

**Mitigation:**
- Recommend video compression
- Warn users at 100 MB, 150 MB
- Suggest folder format > 200 MB

### Rendering Performance

**CSS Transitions:**
```css
.bg-photo {
  transition: opacity 1s ease-in-out;
}
```
- GPU-accelerated
- Smooth at 60fps
- No JavaScript animation needed

**Video Playback:**
- Browser's native video decoder
- Hardware acceleration when available
- Use H.264 codec for best compatibility

### Slideshow Timing

**Auto-Advance Implementation:**
```javascript
// Good: Single interval, checks state
setInterval(() => {
  if (slideshowPlaying) showNextImage();
}, transitionSpeed * 1000);

// Bad: Multiple intervals, no checks
setInterval(() => showNextImage(), transitionSpeed * 1000);
```

**Timer Management:**
- Clear intervals when pausing
- Reset on section change
- Separate foreground/background/music timers

---

## Extension Guide

### Adding New Media Types

1. **Update Section Structure:**
```javascript
section.media.push({
  type: "pdf",  // New type
  src: dataUrl,
  name: fileName,
  pageCount: 10  // Type-specific property
});
```

2. **Add Upload Handler:**
```javascript
function handlePdfUpload(event, sectionId) {
  const files = event.target.files;
  // Process PDF files
}
```

3. **Add Display Logic:**
```javascript
if (currentMedia.type === "pdf") {
  // Render PDF using pdf.js or iframe
}
```

4. **Update Save/Load:**
```javascript
// Already handles new types via generic structure
```

### Adding Export Formats

**Export to Video:**
```javascript
async function exportToVideo() {
  // Use MediaRecorder API
  const stream = slideshowCanvas.captureStream(30); // 30 fps
  const recorder = new MediaRecorder(stream);
  
  recorder.ondataavailable = (e) => {
    chunks.push(e.data);
  };
  
  recorder.start();
  // Play slideshow...
  recorder.stop();
  
  const blob = new Blob(chunks, {type: 'video/webm'});
  // Download blob
}
```

**Export to PDF:**
```javascript
// Use jsPDF library
const pdf = new jsPDF();
sections.forEach(section => {
  section.media.forEach(media => {
    pdf.addImage(media.src, 'JPEG', 0, 0);
  });
});
pdf.save('slideshow.pdf');
```

### Adding Themes

1. **Define Theme Structure:**
```javascript
const themes = {
  modern: {
    fonts: {
      heading: 'Helvetica',
      body: 'Arial'
    },
    colors: {
      primary: '#667eea',
      secondary: '#764ba2'
    },
    transitions: {
      type: 'fade',
      duration: 1000
    }
  }
};
```

2. **Apply Theme:**
```javascript
function applyTheme(themeName) {
  const theme = themes[themeName];
  document.body.style.fontFamily = theme.fonts.body;
  // Apply other theme properties
}
```

### Adding Plugins

**Plugin Architecture:**
```javascript
// Plugin interface
class MemoryMakerPlugin {
  constructor(app) {
    this.app = app;
  }
  
  onInit() {}
  onSectionAdd(section) {}
  onSlideshowStart() {}
  onSlideshowEnd() {}
}

// Plugin registration
const plugins = [];
function registerPlugin(plugin) {
  plugins.push(new plugin(app));
}

// Plugin execution
function triggerPlugins(event, data) {
  plugins.forEach(p => {
    if (p[event]) p[event](data);
  });
}
```

---

## Debugging Tips

### Console Logging

The app includes extensive debug logging:

```javascript
console.log("=== SLIDESHOW STARTING ===");
console.log("Total sections with media:", slideshowSections.length);
console.log(`Video "${name}" using transition speed: ${speed}s`);
```

**Key Debug Points:**
- Load operations: File count, missing files
- Slideshow start: Section count, media inventory
- Section changes: Index, media count, audio state
- Video playback: Timer mode, duration
- Music: Timer setting, song transitions

### Browser DevTools

**Network Tab:**
- Check Csound CDN load
- Monitor data URL creation (large base64 strings)

**Performance Tab:**
- Profile slideshow rendering
- Identify memory leaks
- Check timer accuracy

**Application Tab:**
- Verify no localStorage usage
- Check File System Access API permissions

### Common Issues

**Issue: "Next Section" disabled**
```javascript
// Check this
console.log("Sections with media:", slideshowSections.length);
// Should be > 1
```

**Issue: Videos play full length**
```javascript
// Check this
console.log("Video playToEnd:", currentMedia.playToEnd);
// Should be false if you want timer control
```

**Issue: Audio not playing**
```javascript
// Check Csound initialization
console.log("Csound loaded:", !!csound);
console.log("Audio context state:", audioContext?.state);
```

---

## Security Considerations

### XSS Prevention

- No `eval()` or `new Function()` with user input
- Data URLs are base64-encoded (no code execution)
- No innerHTML with user content (use textContent)

### Privacy

- No analytics
- No tracking
- No external requests (except Csound CDN)
- All data stays local

### File Access

- Only reads files user explicitly selects
- Folder save requires explicit permission
- No automatic file system access

---

## Future Enhancements

### Planned Features

1. **Crossfade Audio**
   - Fade out current song while fading in next
   - Requires Web Audio API mixing

2. **Section Reordering**
   - Drag-and-drop sections
   - Update section indices

3. **Templates**
   - Pre-built section configurations
   - Theme presets

4. **Collaboration**
   - Export shareable format
   - Import from others

5. **Advanced Transitions**
   - Wipe, slide, zoom effects
   - Requires CSS animations or Canvas

---

## Performance Benchmarks

**Tested On:** MacBook Pro 2021, Chrome 119

| Operation | Small Project (10 images) | Large Project (100 images, 10 videos) |
|-----------|---------------------------|---------------------------------------|
| JSON Save | < 1 second | 5-10 seconds |
| JSON Load | < 1 second | 10-15 seconds |
| Folder Save | 2-3 seconds | 30-60 seconds |
| Folder Load | 3-5 seconds | 60-120 seconds |
| Slideshow Start | Instant | 1-2 seconds |
| Section Change | Instant | Instant |

**Memory Usage:**
- Idle: ~50 MB
- Small project: ~100 MB
- Large project: ~500 MB
- Slideshow active: +100 MB

---

## Code Statistics

```
Total Lines: 5,797
├── HTML/DOM: 455 lines (8%)
├── CSS: 1,248 lines (22%)
└── JavaScript: 4,094 lines (70%)

JavaScript Breakdown:
├── Csound Setup: 110 lines (3%)
├── State Management: 150 lines (4%)
├── Section Management: 393 lines (10%)
├── Media Handling: 1,434 lines (35%)
├── Slideshow Engine: 950 lines (23%)
├── Save/Load (JSON): 369 lines (9%)
└── Folder Operations: 466 lines (11%)

Functions: 87
Event Listeners: 52
Global Variables: 38
```

---

**Memory Maker v3.0** • Created by Dr.C • March 2026
