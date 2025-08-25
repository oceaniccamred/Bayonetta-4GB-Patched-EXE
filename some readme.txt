# Bayonetta 1 — 4GB Patched EXE

> Enables(4GB RAM usage) for Bayonetta 1 to improve stability with mods and reduce crashes.

**Works with:**
- **BayoHook** (mod loader) → hooks at launch
- **Bayonetta Essentials** pack → quality-of-life mods and fixes

---

## ✅ What This Does

- Removes the **2GB memory limit** so Bayonetta can use **up to 4GB**.
- Prevents crashes with high-memory mods (e.g., texture packs, Witch of Genesis).
- No game logic changes; only the executable’s memory flag is modified.

---

## 💾 Installation (Windows)

1. **Backup** your original `Bayonetta.exe`.  
2. **Replace** it with the **4GB-patched** `Bayonetta.exe` from this repo.  
   - Location (default):  
     ```
     ...\Steam\steamapps\common\Bayonetta\
     ```
3. **Drop BayoHook’s** `dinput8.dll` into the **same folder** (next to `Bayonetta.exe`).  
4. Extract the **Bayonetta Essentials** pack into the **same folder**.  
   - ⚠️ Do **not** put anything inside the `DATA` subfolder.  
5. Launch the game from Steam. **No launch options needed on Windows.** 🎉

---

## 🐧 Proton / Steam Deck (Desktop Mode)

If you’re using Proton/Wine, set a DLL override in Steam Launch Options:WINEDLLOVERRIDES=dinput8.dll,winmm.dll=n,b %command%


- Put `dinput8.dll` and any `winmm.dll` (if a mod provides one) next to the game EXE.  
- Use **Proton GE** if you hit hooking issues.  


