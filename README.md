# TradeOS — Sistema de Trading Crypto

5 herramientas integradas para operar crypto en Binance: análisis IA multi-timeframe, setup planner con sizing automático, live dashboard, backtester y strategy lab.

## Herramientas

| Herramienta | Archivo | Descripción |
|-------------|---------|-------------|
| AI Analyst | `tradeos-analyst.html` | MTF top-down + Claude analiza en tiempo real |
| Setup Planner | `tradeos-planner.html` | Setups con entrada exacta, SL, TP y sizing |
| Live Dashboard | `tradeos-live.html` | Velas + indicadores en tiempo real (30s) |
| Backtester | `tradeos.html` | EMA Cross + RSI Filter + Optimizer |
| Strategy Lab | `strategy-lab.html` | 6 estrategias rankeadas sobre datos reales |

## Instalación local

```bash
# 1. Clonar / descargar el repo
cd tradeos

# 2. Instalar dependencias
npm install

# 3. Configurar variables de entorno
cp .env.example .env
# Editar .env y poner tu ANTHROPIC_API_KEY

# 4. Iniciar el servidor
npm start
# → http://localhost:3000
```

## Variables de entorno

| Variable | Descripción |
|----------|-------------|
| `ANTHROPIC_API_KEY` | API key de Anthropic (obligatoria para IA) |
| `PORT` | Puerto del servidor (default: 3000) |

La API key **nunca sale al frontend** — todas las llamadas a Claude pasan por `/api/analyze` en el backend.

## Despliegue en Railway

1. Crear cuenta en [railway.app](https://railway.app)
2. Nuevo proyecto → Deploy from GitHub repo
3. En la sección **Variables**, agregar:
   - `ANTHROPIC_API_KEY` = tu key de Anthropic
4. Railway detecta el `Procfile` y despliega automáticamente con `node server.js`
5. El dominio público queda en `https://tu-app.railway.app`

## Endpoint de la API

```
POST /api/analyze
Content-Type: application/json

{
  "model": "claude-sonnet-4-20250514",
  "max_tokens": 700,
  "messages": [{ "role": "user", "content": "..." }]
}
```

Responde en streaming SSE. El frontend lee el stream con `ReadableStream`.

## Datos en tiempo real

- **Precios y velas**: Binance API pública — sin API key, sin límite práctico
- **IA**: Anthropic API via backend — requiere `ANTHROPIC_API_KEY`
- **Auto-refresh**: Analyst cada 2 min, Live cada 30 seg

## Perfil de trading configurado

- Capital: $2.000–$10.000
- Riesgo por trade: 1–2%
- Apalancamiento máximo: 2x–5x
- Estilo: intraday · timeframe principal 15m
- Validación: multi-timeframe + S/R multi-confluencia
