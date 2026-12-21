# PulseMetrónomo — Proyecto Windows (.EXE)

## Opción 1: Compilar localmente en Windows
1. Instala **Node.js 20+**.
2. Abre PowerShell o CMD en esta carpeta y ejecuta:
   ```bash
   npm install
   npm run build:win
   ```
3. En la carpeta `dist/` encontrarás dos archivos:
   - El **instalador** (`PulseMetrónomo Setup 1.0.0.exe`).
   - La versión **portable** (`PulseMetrónomo 1.0.0.exe`), que se ejecuta sin instalar.

## Opción 2: Compilar en la nube con GitHub Actions
1. Sube esta carpeta a un repositorio de GitHub.
2. Ve a la pestaña **Actions** y ejecuta **Build Windows EXE**.
3. Descarga el artefacto `PulseMetronomo-Windows-EXE` con los `.exe` listos para instalar.
