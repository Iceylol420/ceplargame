# Game Project - Setup & Run Guide

## Quick Start (Windows PC)

### Prerequisites
You need **Node.js** installed on your PC. Download from: https://nodejs.org/ (Get the LTS version)

### Step 1: Extract the Project
1. Extract this ZIP to: `C:\Users\Administrator\Downloads\gamefilesmain3.0\`

### Step 2: Open Command Prompt/Terminal
1. **Click on the Windows Start menu**
2. **Type: `cmd`** and press Enter
3. **Type this command and press Enter:**
   ```
   cd C:\Users\Administrator\Downloads\gamefilesmain3.0
   ```

### Step 3: Install Dependencies
In the command prompt, type:
```
npm install
```
This will take a few minutes to download all the required libraries.

### Step 4: Run the Game
After installation completes, type:
```
npm run dev
```

### Step 5: Play!
- A browser window will automatically open at `http://localhost:5173`
- If it doesn't open automatically, copy/paste `http://localhost:5173` into your browser
- **The game will now run locally!**

---

## File Structure

```
gamefilesmain3.0/
├── src/
│   ├── Pages/
│   │   └── Game.jsx          (Main game component)
│   ├── components/
│   │   ├── game/            (Game UI components)
│   │   └── ui/              (Reusable UI elements)
│   ├── Lib/
│   │   └── game/            (Game logic, combat, dialogue, etc.)
│   ├── app.jsx              (Main app wrapper)
│   ├── main.jsx             (Entry point)
│   └── index.css            (Styles)
│
├── public/
│   ├── image2.png           (Game assets)
│   ├── image 6.png
│   ├── image 7.png
│   ├── iamge 4.png
│   ├── iamge 5.png
│   ├── image 8.png
│   └── imageome.png
│
├── index.html               (Main HTML file)
├── package.json             (Dependencies)
├── vite.config.js          (Build configuration)
├── tailwind.config.js      (Tailwind CSS config)
└── postcss.config.js       (PostCSS config)
```

---

## What Was Fixed

✅ Created `package.json` with all dependencies
✅ Created `vite.config.js` for proper build setup
✅ Created `index.html` entry point
✅ Fixed import path: `./pages/Game` → `./Pages/Game`
✅ Created `tailwind.config.js` and `postcss.config.js`
✅ All images are in the `public/` folder for local access

---

## Troubleshooting

### Error: "npm is not recognized"
- Node.js isn't installed. Download from https://nodejs.org/
- Restart your computer after installing Node.js

### Error: "Cannot find module"
- Make sure you ran `npm install` first
- Wait for it to complete fully

### Port 5173 is already in use
- Close other running applications
- Or change the port in `vite.config.js` (line 9)

### Images not loading
- Make sure you're running from the correct directory
- Images should be in the `public/` folder

---

## Development Commands

| Command | What it does |
|---------|-------------|
| `npm run dev` | **Runs the game (use this!)** |
| `npm run build` | Creates a production build in `dist/` folder |
| `npm run preview` | Preview the production build |

---

## Notes

- **All assets (images) have been linked to work locally**
- **All code imports use the `@/` alias (set to `src/` folder)**
- **The game loads at `http://localhost:5173`**
- **Press Ctrl+C in the terminal to stop the game**
- **Hot reload enabled - changes update automatically**

---

## Game Controls

Inside the game, check the in-game UI for controls and instructions.

Enjoy your game! 🎮
