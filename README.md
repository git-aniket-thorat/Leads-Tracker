# Leads Tracker

A Chrome extension for saving and managing website links (leads) efficiently. Perfect for sales teams, researchers, and anyone who needs to organize URLs they come across.

## Overview

Leads Tracker is a lightweight Chrome extension that allows you to quickly save links from the current website or manually input URLs. All your saved leads are stored locally on your computer and persist across sessions.

![Leads Tracker Screenshot](screenshot.png)

## Features

- **Save Current Tab URL**: One-click button to save the URL of the website you're currently viewing
- **Manual URL Input**: Type or paste URLs directly into the input field and save them
- **Persistent Storage**: All leads are saved to your browser's local storage and automatically reloaded when you restart
- **View Saved Leads**: Display all saved links in a clickable list
- **Open in New Tab**: Click any saved link to open it in a new browser tab
- **Delete All Leads**: Double-click the "DELETE ALL" button to clear all saved leads at once
- **Clean Interface**: Minimal, user-friendly design optimized for quick access

## How to Use

### 1. Install the Extension

1. Save these files in a folder: `index.html`, `index.js`, `index.css`, `manifest.json`
2. Open Chrome and go to `chrome://extensions/`
3. Enable "Developer mode" (toggle in top right)
4. Click "Load unpacked" and select your extension folder
5. The Leads Tracker icon should now appear in your Chrome toolbar

### 2. Save Leads

**Option A: Save Current Website**
- Click the **"SAVE TAB"** button to capture the URL of the page you're currently viewing

**Option B: Manually Add a URL**
- Type or paste a URL in the input field
- Click **"SAVE INPUT"** to save it to your leads list

### 3. View & Open Saved Leads

- All saved links appear in a numbered list below the buttons
- Click any link to open it in a new browser tab

### 4. Delete Leads

- **Double-click** the **"DELETE ALL"** button to clear all saved leads
- Your local storage will be emptied and the list will be cleared

## Project Structure

```
Leads-Tracker/
├── index.html       # Extension popup interface
├── index.js         # Core functionality and event handlers
├── index.css        # Styling and layout
├── manifest.json    # Chrome extension configuration
└── README.md        # This file
```

## File Descriptions

### index.html
The popup interface with:
- Text input field for manual URL entry
- Three action buttons: Save Input, Save Tab, Delete All
- Unordered list to display saved leads

### index.js
Implements all extension functionality:
- `render()`: Displays saved leads as clickable links
- `inputBtn` event: Saves manually entered URLs
- `tabBtn` event: Captures and saves current tab URL (requires Chrome tabs permission)
- `deleteBtn` event: Clears all saved leads (double-click for safety)
- **Local Storage**: Uses browser storage to persist leads between sessions
- **JSON serialization**: Converts array to JSON for storage

### index.css
Provides clean styling with:
- Green color scheme (#5f9341)
- Responsive input field with full width
- Styled buttons with hover effects
- Minimal list styling for clarity
- Professional Arial font

### manifest.json
Chrome extension configuration file:
- **Manifest Version**: 3 (latest standard)
- **Permissions**: Access to `tabs` API for capturing URLs
- **Default Popup**: Points to `index.html`
- **Version**: 1.0

## Key Technologies

- **Chrome Extensions API**: For accessing current tab information
- **LocalStorage API**: For persistent data storage
- **DOM Manipulation**: For dynamic list rendering
- **ES6 JavaScript**: Modern syntax with arrow functions and template literals

## Data Storage

- All leads are stored in browser's **LocalStorage** under the key `"myLead"`
- Data persists even after closing the browser
- Data is specific to your user profile and browser
- Clearing browser data will remove all saved leads

## Color Scheme

- **Primary Color**: `#5f9341` (Forest Green)
- **Text**: White for buttons, green for links
- **Background**: White with subtle borders
- **Accent**: Green buttons for primary actions, white button for delete

## Browser Compatibility

- **Chrome**: Version 88+ (supports Manifest V3)
- **Edge**: Works with Chromium-based Edge browsers
- Requires Chrome/Edge developer mode enabled for installation

## Limitations & Notes

- Only works with Chrome and Chromium-based browsers
- Requires "tabs" permission to capture current page URL
- No cloud sync - data stored locally only
- Works on HTTP, HTTPS, and standard web pages
- May not work on restricted pages (Chrome Web Store, Settings, etc.)

## Future Enhancement Ideas

- Edit individual leads
- Organize leads into categories/folders
- Search and filter functionality
- Export/import leads
- Cloud synchronization
- Lead categorization with tags
- Duplicate detection
- Link preview on hover
- Dark mode theme

## Troubleshooting

**Issue**: "Save Tab" button not working
- **Solution**: Make sure the extension has tabs permission in manifest.json

**Issue**: Leads disappearing after closing browser
- **Solution**: Check if you've cleared browser data/cache recently

**Issue**: Extension not loading
- **Solution**: Ensure you're in Developer mode on `chrome://extensions/` and the folder path is correct

## License

This is a learning project. Feel free to modify and distribute as needed.

## Credits

Built with vanilla JavaScript and Chrome Extensions API for efficient lead management.
