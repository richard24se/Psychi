# Electron Desktop Apps 🖥️

> Desarrollo de aplicaciones de escritorio con web technologies.

---

## Setup

```javascript
// main.js
const { app, BrowserWindow } = require('electron');

function createWindow() {
  const win = new BrowserWindow({
    width: 1200,
    height: 800,
    webPreferences: { 
      nodeIntegration: false,
      contextIsolation: true,
      preload: path.join(__dirname, 'preload.js')
    },
  });
  win.loadFile('index.html');
}

app.whenReady().then(createWindow);
```

---

## IPC Communication

```javascript
// preload.js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('api', {
  readFile: (path) => ipcRenderer.invoke('read-file', path),
  saveFile: (path, data) => ipcRenderer.invoke('save-file', path, data),
});

// main.js
ipcMain.handle('read-file', async (event, path) => {
  return fs.readFileSync(path, 'utf-8');
});
```

---

## Alternativas

| Framework | Language | Size |
|-----------|---------|------|
| Electron | JS/TS | ~100MB |
| Tauri | Rust + Web | ~5MB |
| Flutter Desktop | Dart | ~20MB |
| .NET MAUI | C# | ~30MB |

---

## Conceptos Relacionados

- [[React Hooks Deep Dive]] - React
- [[TypeScript Best Practices]] - TypeScript
- [[Progressive Web Apps]] - PWA

---

*"Desktop apps with web technologies."*
