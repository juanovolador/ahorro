# Ahorros 💰

Plataforma personal de seguimiento de ahorros.

## Stack

- React 18 + Vite
- Sin backend — todo persiste en `localStorage` del navegador

## Desarrollo local

```bash
npm install
npm run dev
```

## Deploy en Vercel

### Opción A — desde la UI de Vercel (más fácil)

1. Subí esta carpeta a un repositorio de GitHub
2. Entrá a [vercel.com](https://vercel.com) → **New Project** → importá el repo
3. Vercel detecta Vite automáticamente. Dejá la config por defecto y hacé click en **Deploy**

### Opción B — desde la terminal con Vercel CLI

```bash
npm install -g vercel
vercel login
vercel --prod
```

## Funcionalidades

- Total en USD y ARS con conversión automática via tipo MEP editable
- Agregar instrumentos nuevos (nombre, ícono, monto, moneda USD/ARS, categoría)
- Borrar instrumentos con modo borrado
- Editar montos tocando cada fila
- Distribución por categoría con barras animadas
- Meta personalizable (La Moto por default)
- Snapshots del patrimonio con historial
- Todos los datos en `localStorage` — sin cuenta, sin servidor
