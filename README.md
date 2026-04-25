# TokenAsset

Plataforma de inversion en activos reales tokenizados.

## Deploy en Vercel (3 pasos)

### 1. Subir a GitHub
- Descarga este ZIP y descomprimelo
- Ve a github.com → New repository → nombre: `tokenasset`
- Descarga GitHub Desktop → Add repository → selecciona esta carpeta → Commit → Push

### 2. Deploy en Vercel
- Ve a vercel.com → Add New Project
- Selecciona el repo `tokenasset`
- Framework: Next.js (detecta automatico)
- Click Deploy → listo en ~2 minutos
- URL: `tokenasset.vercel.app`

### 3. Dominio propio (opcional)
- Compra `tokenasset.io` en Namecheap (~$12/ano)
- Vercel → Settings → Domains → agrega tu dominio

## Desarrollo local
```bash
npm install
npm run dev
# Abre http://localhost:3000
```

## Stack
- Next.js 14 (App Router)
- React 18
- Tailwind-free (CSS-in-JS inline styles)
- Syne + Space Mono (Google Fonts)
