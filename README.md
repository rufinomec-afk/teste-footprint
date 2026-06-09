# Footprint MT5

Footprint chart nativo para MetaTrader 5 — porta fiel do YuClusters React, implementado diretamente em MQL5 via CCanvas sem dependências externas.

## Funcionalidades

- **Clusters bid/ask** por nível de preço com label de volume
- **POC** destacado por cluster (borda dourada)
- **Modo Delta** (acumulado de ticks)
- **Painel inferior**: volume (barras) + delta (blocos bid/ask)
- **Eixo de preço** customizado com tag de preço atual
- **Zoom** vertical (altura do nível) e horizontal (largura do cluster)
- **Pan** vertical (arrastar o gráfico)

## Ferramentas de desenho

Acesso via **botão direito + arrastar** para criar:
- **Zona** (retângulo de suporte/resistência) — com raio esq/dir e "sobre os clusters"
- **Volume Profile de região** — histograma bid/ask com POC, Value Area (70%), VWAP

**Interação com ferramentas existentes:**
- `Right-click` em zona/VP → painel de configuração
- `Left-click` em zona/VP → selecionar

## Color Picker

Seleção de cor inline (grid 16×10, 160 cores) em todos os swatches dos painéis e menu de configurações.

## Instalação

1. Copiar `mql5/TesteFootprint.mq5` para a pasta `MQL5\Experts\` do MetaTrader 5
2. Compilar no MetaEditor (F7)
3. Aplicar em qualquer gráfico

## Configurações principais

| Parâmetro | Padrão | Descrição |
|-----------|--------|-----------|
| `InpStepMultiplier` | 75 | Agrupamento de níveis (75 para USTEC) |
| `InpDeltaMax` | 800 | Delta máximo por cluster |
| `InpHistoryBars` | 200 | Clusters no buffer |
| `InpClusterWidth` | 120 | Largura base do cluster (px) |
| `InpLevelHeight` | 16 | Altura por nível de preço (px) |

## Compatibilidade

- MetaTrader 5 (qualquer build recente)
- Testado em USTEC CFD (Exness)
- Funciona com qualquer símbolo e timeframe
