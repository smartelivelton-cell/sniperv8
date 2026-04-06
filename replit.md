# TradeSniper v7 — API Server

## Visão Geral
API server de trading para criptoativos com scanners em tempo real via OKX. Detecta sinais de entrada (SMC, Price Action, RSI, EMA) e envia alertas via Telegram com monitoramento tático de posições abertas.

## Stack
- **Runtime:** Node.js 24 (TypeScript compilado com esbuild)
- **Framework:** Express 5
- **Logging:** Pino
- **AI:** Anthropic Claude via Replit AI Integrations

## Estratégias Ativas

### Scanner Principal (`scanner.ts`)
- **Muralha 200** — Reversão na EMA200
- **Surfe 200** — Rompimento da EMA200
- **Onda SAR** — Flip do Parabolic SAR
- **Pré-Gatilho SAR** — Curvatura do SAR (gap encolhendo 80%)
- **GPS Full + SAR** — GPS 5/5 + SAR próximo de virar
- **Fibonacci 50%** — Retração na vela de força
- **🔱 Tríplice Confirmação** *(novo)* — Fibo 50/61.8% + RSI(6) exaustão + SAR flipou (todos em 2 candles). Se SAR contra EMA200 → leverage 50% reduzida
- **📊 GPS Bollinger** *(novo)* — RSI(6) < 25/> 75 + preço fora da Banda de Bollinger + GPS BULL/BEAR
- **Exaustão Sniper** — RSI(6) < 25 ou > 75 + toque em média
- **Fênix Reversão** — Reversão extrema (>2% abaixo da EMA200)
- **Confirmação 100%** — Volatilidade RSI/Volume M5

### Tanque de Guerra TSU (`tankScanner.ts`)
- **SUPER MURALHA TSU** — Reversão na EMA200 com pavio de rejeição + Book < 40%
- **SUPER SURFE TSU** — Rompimento da EMA200 com Book > 70% (prioridade)
- **Filtro GPS 5/5** — RSI em exaustão + Book confirma
- **Trava Direcional** — 5 min sem sinais opostos por ativo
- **Cooldown** — 30 min após disparo
- **🔊 Análise de Volume na EMA200** *(novo Sun Tzu Elite)* — Volume seco (decrescente) = Muralha confirmada; Volume em Clímax (>2× avg) = Muralha suprimida, aguarda Surfe

### Sun Tzu Scanner (`sunTzuScanner.ts`)
- **Vencer Sem Lutar** — 3 níveis de confluência multi-timeframe

## 🦅 Olho de Águia — Captain Mode
Monitoramento pesado de posições abertas após ATIRAR:
- **Narração de Combate**: alerta imediato quando SAR vira, volume explode 2×, EMA9 cruza
- **Status da Missão**: relatório completo a cada 15 minutos
- **SAR Trailing Stop**: a partir de 1.5% de lucro, stop segue o rastro do SAR
- **Alerta BTC Macro**: se BTC mover >0.5% em 1 min → aviso imediato em todas as operações
- **Botões de Ação em toda mensagem**:
  - `📦 Realizar Parcial` — registra realização de 50%
  - `🛡️ Break Even` — move stop para entrada imediatamente
  - `❌ Abortar Missão` — encerra escolta + notifica saída

## Sun Tzu Elite — Filtros de Qualidade
- **AXS removido** de todos os scanners (baixa liquidez)
- **Filtro de Volume 24h** — moedas com volume < $50M USD ignoradas automaticamente
- **GPS 15/15 com Bollinger** — sinal de elite com RSI + BB + GPS alinhados

## Estrutura de Arquivos
```
src/
  index.ts          — Ponto de entrada, inicializa serviços
  app.ts            — Express app, middlewares, CORS
  lib/
    scanner.ts      — Scanner principal (14+ estratégias)
    tankScanner.ts  — Tanque de Guerra TSU (Muralha + Surfe)
    sunTzuScanner.ts— Vencer Sem Lutar (confluência multi-TF)
    captainMode.ts  — Escolta + Olho de Águia (monitoramento pesado)
    indicators.ts   — EMA, RSI, ATR, SAR, BB, MACD, KDJ, OBV, VWAP
    heartbeat.ts    — Keep-alive periódico
    okxTime.ts      — Sincronização de relógio com OKX
    winsLog.ts      — Log de wins/resultados
    logger.ts       — Configuração do Pino
  routes/
    health.ts       — GET /api/health, GET /api/healthz
    analysis/       — POST /api/analysis
    anthropic/      — Conversas com IA Claude
    backtest/       — Backtesting de estratégias
    monitor/        — Monitor de mercado
    telegram/       — Envio manual via Telegram
    trades/         — Histórico de trades
    webhook/        — Webhook do bot Telegram (ATIRAR + ações de escolta)
    wins/           — Registro de acertos
dist/              — Build compilado (executado em produção)
```

## Variáveis de Ambiente Necessárias
| Variável | Descrição | Obrigatório |
|---|---|---|
| `PORT` | Porta do servidor (5000) | Sim |
| `TELEGRAM_TOKEN` | Token do bot Telegram | Para alertas |
| `TELEGRAM_BOT_TOKEN` | Alternativa ao TELEGRAM_TOKEN | Para alertas |
| `CHAT_ID` | Chat ID do Telegram | Para alertas |
| `TELEGRAM_CHAT_ID` | Alternativa ao CHAT_ID | Para alertas |
| `AI_INTEGRATIONS_ANTHROPIC_BASE_URL` | Auto-configurado pelo Replit | Para IA |
| `AI_INTEGRATIONS_ANTHROPIC_API_KEY` | Auto-configurado pelo Replit | Para IA |

## Executar
```bash
PORT=5000 NODE_ENV=production node --enable-source-maps dist/index.mjs
```

## Endpoints Principais
- `GET /api/healthz` — Health simples
- `GET /api/health` — Health detalhado (OKX + Telegram)
- `GET /api/monitor` — Dados do scanner em tempo real
- `POST /api/analysis` — Análise de setup
- `POST /api/webhook/telegram` — Webhook do bot (ATIRAR, parcial, breakeven, abortar)
- `GET /api/wins` — Histórico de acertos
- `POST /api/backtest` — Backtest de estratégia

## Configuração do Telegram
Para ativar alertas, configure as secrets:
- `TELEGRAM_TOKEN` — Token do bot (@BotFather)
- `CHAT_ID` — ID do chat/canal para receber alertas

## Moedas Monitoradas
`BTC, ETH, SOL, DOGE, AVAX, BNB, ADA, POL, XRP`
(AXS removido — Sun Tzu Elite: foco em moedas com liquidez institucional)
