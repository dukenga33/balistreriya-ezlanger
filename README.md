# Balistreri.car — Demo Simulador + Catálogo

Stack: **Vite + React + Tailwind**. Incluye:
- Simulador de pie/cuota/plazo con cálculo de precio máximo.
- Catálogo filtrado según el simulador.
- Galería con lightbox + pinch-zoom + watermark.
- Vista **Móvil/Desktop** con switch.
- CTA WhatsApp sticky en móvil.

## ⚙️ Desarrollo local
```bash
npm install
npm run dev
```
Abrir `http://localhost:5173`.

## 🚀 Deploy en Vercel
1. Crea proyecto nuevo en Vercel y sube esta carpeta.
2. **Nombre del proyecto**: `balistreriyañezlanger`
3. Ajustes por defecto (Build: `vite build`, Output: `dist/`).
4. Hecho: `https://balistreriyañezlanger.vercel.app`

> Si quieres dominio propio (ej. `.cl`), conéctalo desde **Settings → Domains**.

## 🧩 Dependencias clave
- `react`, `react-dom`
- `lucide-react`
- `framer-motion`
- `tailwindcss` (+ `postcss`, `autoprefixer`)